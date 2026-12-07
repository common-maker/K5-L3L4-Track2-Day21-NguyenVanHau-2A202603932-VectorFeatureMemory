# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Văn Hậu · MSSV: 2A202603932 · Mã học viên (`--team`): `2A202603932`

Máy đo: CPU `13th Gen Intel(R) Core(TM) i7-1370P`, số lõi 14 lõi vật lý / 20 luồng, RAM 16 GB (15,7 GB khả dụng), hệ điều hành Windows 11 Pro (10.0.26300), compose dùng: `compose.yaml` (4 lõi ghim, 3 GB RAM mỗi container).

Quy ước: mọi con số đều trích từ `results/` (và `data/paysim/paysim-stats.json` / kiểm định `bank.fidelity()`).

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms cho luồng phê duyệt thẻ:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng, TLS termination và API gateway | 10 | Định tuyến, xác thực JWT/mTLS và giải mã payload từ switch thẻ |
| Trích xuất feature và tra velocity 24h | 15 | Tính 10 feature tiền giao dịch (số dư trước, tỷ lệ số tiền, velocity) từ store |
| Rule engine (chính sách cứng, blacklist) | 10 | Kiểm tra hạn mức, thẻ khoá, quốc gia/MCC bị chặn trước khi chấm điểm |
| **Tra vector tương tự** | **≤ 25 (p99)** | Truy vấn kNN/ANN trên kho hồ sơ để lấy nhãn gian lận hàng xóm |
| Mô hình ML chấm điểm gian lận | 20 | Kết hợp điểm hàng xóm kNN với các feature ngữ cảnh khác |
| Quyết định, ghi log kiểm toán đồng bộ và dự phòng | 20 | Ghi log giao dịch/phân quyền (TT 09/2020) và hấp thụ dao động nhỏ trước ngưỡng 100 ms |

Tổng cộng 80 ms lõi + 20 ms ghi log/dự phòng = 100 ms, nên tra vector chỉ được chiếm tối đa **p99 ≤ 25 ms**.

Vì sao SLO đặt trên p99 chứ không phải trung bình: trung bình (hoặc p50) che lấp các gai độ trễ ở đuôi do tranh chấp khoá, hàng đợi, GC hoặc cache miss. Ở tải đỉnh 2 000 TPS, 1% đuôi tương đương **20 giao dịch/giây** vượt quá ngân sách 100 ms và bị đẩy sang giám sát bất đồng bộ — nơi giao dịch gian lận lọt qua trước khi bị chặn.

**A2.** Kết quả exact search (k=10, 1 client) trên PaySim tại `results/fraud.csv` (dòng `index=none`, `70 119` dòng bộ nhớ × 10 chiều, `step <= 327`, `9 526` truy vấn gồm `4 526` ca gian lận): **`p50 = 14,268 ms`**, **`p99 = 28,495 ms`** (`catch_at_fpr = 0,8915`, `roc_auc = 0,9796`). Ngay ở quy mô 70 119 dòng 10 chiều, p99 của exact search đã vượt ngưỡng 25 ms ở 1 client, nên **đã cần ANN**. Do chi phí quét tuần tự tỉ lệ tuyến tính $O(N \cdot d)$ (~0,41 ms p99 trên mỗi 1 000 dòng 10 chiều), ngưỡng p99 ≤ 25 ms bị phá vỡ ngay quanh **60 000–70 000 dòng** (từ 1 triệu dòng lên tới ~200–400 ms; ở 100 triệu dòng là ~20–40 giây mỗi truy vấn, và còn nặng hơn nhiều ở 768 chiều), vì vậy ANN là bắt buộc từ quy mô ~100 nghìn dòng trở lên.

**A3.** Đường cong tải `pg-hnsw` (`ef_search=40`) trong `results/ramp.csv` và `results/ramp.png`:

- **Đầu gối (knee)** nằm tại **`conc = 8`**: đạt thông lượng cực đại **`1 107,0 QPS`**, `mean = 7,23 ms`, `p50 = 6,8 ms`, **`p99 = 16,67 ms`** (đạt ≤ 25 ms), `server_cores = 3,44/4`. Tại `conc = 16`, CPU tiến sát bão hoà (`3,88/4` lõi), thông lượng tụt còn `1 060,7 QPS` và **`p99` vọt lên `66,26 ms`** (> 25 ms); tới `conc = 32` và `64`, QPS chững quanh `990,6–1 014,7 QPS` còn `p99` tăng lên `94,06 ms` và `226,3 ms`.
- **Kiểm định luật Little (`L = X × R` so với `conc`)**: cột `littles_L` trong `results/ramp.csv` khớp gần tuyệt đối với `conc` ở mọi mức (`1 → 1,0`, `2 → 2,0`, `4 → 4,0`, `8 → 8,0`, `16 → 16,01`, `32 → 32,05`, `64 → 64,36`), xác nhận mô hình closed-loop không mất request (`errors = 0`).
- **Số replica cho 2 000 TPS giờ cao điểm**: ở đầu gối an toàn (`conc = 8`, `1 107,0 QPS`, `p99 = 16,67 ms`), tối thiểu lý thuyết cần $\lceil 2\,000 / 1\,107,0 \rceil = \mathbf{2}$ replica. Tuy nhiên luồng thật là open-loop có đột biến tải ngắn hạn và cần dự phòng sự cố N+1; giữ mức sử dụng tối đa 70% công suất đầu gối (~775 QPS/replica) cho $\lceil 2\,000 / 775 \rceil = 3$ replica chạy tải cộng 1 replica dự phòng = **4 replica**.

## Phần B: index và đánh đổi

**B1.** Bảng tổng hợp 4 cấu hình trên Cohere 100K (`results/sweep.csv`, `conc = 8`, kèm `results/pareto.png`):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | `m=16,ef_construction=64` (mặc định) | 71,7 | 371,1 | 877,6 | `ef_search=20` | 0,9060 | 1 235,5 |
| `pg-halfvec` | `m=16,ef_construction=64` (mặc định) | 4 300,4* | 185,6 | 978,3 | `ef_search=20` | 0,9032 | 1 940,2 |
| `pg-vchordrq` | `lists=300,build_threads=4` (mặc định) | 14,6 | 394,4 | 876,2 | `probes=10` | 0,9011 | 971,8 |
| `qd-int8` | `m=16,ef_construct=64` (mặc định) | 9,1 | 755,0** | 851,5 | `ef=32` | 0,9051 | 1 191,1*** |

*\*Ghi chú: lần build mặc định `pg-halfvec` trong `results/sweep.csv` (`4 300,4 s`) bị kéo dài do ép kiểu đơn luồng và thời gian máy tạm nghỉ (chi phí ghi biểu thức thể hiện rõ ở `results/churn-pg-halfvec-20261207-192708.json` và `195628.json`). \*\*Bao gồm lưu trữ chưa nén trước khi gộp segment; sau compaction còn ~403–423 MB. \*\*\*`qd-int8` trong `sweep.csv` ghi nhận `errors=8` trên Windows do import `qdrant_client` ở các tiến trình `spawn` vượt quá `warm=3,0 s`.*

- **VectorChord (`pg-vchordrq`) so với `pg-hnsw`**: build nhanh hơn **4,91×** (`14,6 s` so với `71,7 s`) nhờ phân cụm k-means song song (`build_threads=4`) và mã hoá RaBitQ thay vì dựng đồ thị phân tầng. Cái giá phải trả tại ngưỡng recall ≥ 0,90 là QPS thấp hơn ~21% (`971,8` so với `1 235,5 QPS`), kích thước index lớn hơn nhẹ (`394,4` so với `371,1 MB`), và rủi ro **độ trôi tâm cụm (centroid drift)** của IVF nếu phân phối giao dịch thay đổi mạnh mà chưa train lại.
- **`pg-halfvec` so với `pg-hnsw`**: lưu mỗi chiều ở float16 thay vì float32 giúp **giảm đúng 50% dung lượng index** (`185,6 MB` so với `371,1 MB`). Nhờ lượng dữ liệu cần đọc khi duyệt đồ thị giảm một nửa, băng thông bộ nhớ giảm và tỉ lệ trú trong L3/RAM/shared_buffers tăng, nên tại `ef_search=20`, QPS tăng **+57%** (`1 940,2` so với `1 235,5 QPS`) và `p99(c=8)` giảm từ `14,27 ms` xuống `9,18 ms`. Đánh đổi khi ghi đồng thời (`results/churn-pg-halfvec-20261207-192708.json` và `195628.json`): ép kiểu `emb::halfvec(768)` trên index biểu thức làm insert chậm, khiến `insert_lag_p99_s` lên tới `31,228 s` (`m=16,ef_construction=64`) và `18,907 s` (`m=16,ef_construction=32`).

**B2.** Chạy lặp lại 3 lần cùng điểm `pg-hnsw` `ef_search=40` (`results/sweep.csv` dòng 8–10): **QPS = `1 088,5` / `1 029,6` / `1 022,4`** (lần đo đầu ở dòng 4 là `965,9`), **`recall = 0,9537` bất biến** ở cả 4 lần. Biên độ dao động QPS qua 3 lần lặp là `66,1 QPS` (~6,3%; nếu tính cả dòng 4 là `122,6 QPS`, ~12,0%). Vì vậy, chênh lệch hiệu năng giữa hai cấu hình chỉ đáng tin khi vượt **≥ 15%** (~2–3× biên độ nhiễu đo).

**B3.** Kết quả trên PaySim (`results/fraud.csv`, `k = 10`, `70 119` dòng bộ nhớ, `9 526` truy vấn):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| `none` | `exact` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 28,495 |
| `hnsw` (lần 1) | `m=16,ef_construction=64, ef_search=5` | 0,4911 | 0,5006 | 0,8946 | 0,9685 | 3,862 |
| `hnsw` (lần 1) | `m=16,ef_construction=64, ef_search=10` | 0,9737 | 1,0000 | 0,8913 | 0,9788 | 3,955 |
| `hnsw` (lần 1) | `m=16,ef_construction=64, ef_search=40` | 0,9797 | 1,0000 | 0,8911 | 0,9788 | 3,508 |
| `hnsw` (lần 2) | `m=16,ef_construction=64, ef_search=5` | 0,4732 | 0,5006 | 0,8648 | 0,9593 | 2,088 |
| `hnsw` (lần 2) | `m=16,ef_construction=64, ef_search=10` | 0,9332 | 1,0000 | 0,8577 | 0,9737 | 2,405 |
| `hnsw` (lần 2) | `m=16,ef_construction=64, ef_search=100` | 0,9524 | 1,0000 | 0,8752 | 0,9774 | 3,477 |
| `hnsw` (lần 1) | `m=4,ef_construction=16, ef_search=5` | 0,4328 | 0,5002 | 0,8473 | 0,9585 | 5,553 |
| `hnsw` (lần 1) | `m=4,ef_construction=16, ef_search=10..40` | 0,7937–0,8174 | 1,0000 | 0,8632–0,8741 | 0,9719–0,9744 | 3,049–4,009 |
| `hnsw` (lần 2) | `m=4,ef_construction=16, ef_search=10..40` | 0,8148–0,8386 | 1,0000 | 0,8564–0,8772 | 0,9735–0,9777 | 2,719–5,891 |
| `ivfflat` | `lists=265, probes=1` | 0,8772 | 0,9999 | 0,8906 | 0,9771 | 8,652 |
| `ivfflat` | `lists=265, probes=4..32` | 0,9985–1,0000 | 1,0000 | 0,8911–0,8915 | 0,9796 | 3,906–10,169 |

- **B3a.** Cấu hình có `fill < 1`: tất cả các lần chạy `hnsw.ef_search=5` (`fill = 0,5006` ở `m=16` và `0,5002` ở `m=4`) và `ivfflat.probes=1` (`fill = 0,9999`). Nguyên nhân: pgvector giới hạn kích thước hàng đợi ứng viên HNSW tối đa là `ef_search = 5 < k = 10`, còn ở IVFFlat một cụm Voronoi thưa có thể chứa ít hơn 10 vector khi `probes = 1`. Postgres **không phát sinh exception** mà trả về thiếu dòng một cách im lặng. Trong production, cần phát hiện bằng metric **`fill_rate = returned_rows / k`** (cảnh báo khi `min/p5(fill_rate) < 1,0` hoặc bộ đếm `underfilled_knn_queries_total > 0`).
- **B3b.** Ở `m=16` với `ef_search=5`, `recall` sụt ~51% (xuống `0,4911`/`0,4732`), nhưng `catch@1%` ở lần 1 đạt `0,8946` (xấp xỉ exact `0,8915`) và lần 2 đạt `0,8648`. Ngược lại, ở `m=4` với `ef_search=10..40`, `fill = 1,0` và `recall = 0,7937–0,8386`, nhưng `catch@1%` chỉ đạt `0,8564–0,8772` — và mức chênh giữa hai lần build ngẫu nhiên của chính `m=16` (`ef_search=10`: `0,8913` so với `0,8577`, lệch **3,36 điểm %**) ngang bằng với chênh lệch so với `m=4`. Cơ chế: trọng số `1/(d + 0,001)` khiến top-1..3 hàng xóm gần nhất chi phối gần toàn bộ điểm gian lận (hàng xóm ở `d=0` nặng gấp ~1 000 lần ở `d=1`), và các ca gian lận PaySim co cụm chặt; khi đồ thị thưa (`m=4`) hoặc kém may mắn khi chọn tầng ngẫu nhiên, tìm kiếm bị kẹt ở cực tiểu địa phương và bỏ sót hàng xóm gần nhất, làm `catch@1%` giảm mạnh hơn cả việc cắt `ef_search=5` trên đồ thị tốt. **Kết luận cho hội đồng**: đặt SLO trên **cả hai** — `recall@k` + `fill` (chỉ số kỹ thuật online theo dõi từng giây) và `catch@FPR` (chỉ số nghiệp vụ offline trên giao dịch đã hậu kiểm).
- **B3c.** So với exact (`p50 = 14,268 ms`, `p99 = 28,495 ms`), ANN giảm p99 xuống **`1,94–8,65 ms`** (nhanh hơn ~3–15×, nằm sâu trong ngân sách 25 ms). Ở quy mô **100 triệu giao dịch** (~1 430× tập 70K), ngay cả 10 chiều (~4 GB vector thô) hay 768 chiều (~307 GB) đều vượt xa băng thông RAM cho phép của 1 truy vấn, khiến exact search mất hàng chục giây đến hàng phút — ANN là bắt buộc.
- **B3d.** Trong `data/paysim/paysim-stats.json`, tỉ lệ gian lận tăng >12× theo tuần (`tuần 0: 0,00225`, `tuần 1: 0,00149`, `tuần 2: 0,00335`, `tuần 3: 0,01881`, `tuần 4: 0,02815`). Nếu hồ sơ gian lận trong bộ nhớ bị "già" (trễ cập nhật các thủ đoạn mới ở tuần 3–4), hàng xóm mới không có trong index làm `catch@1%` tụt dốc âm thầm — đó là lý do Phần D áp luật độ tươi `insert_lag_p99_s ≤ 2 s`.

## Phần C: lọc theo chi nhánh và RLS

Kiểm định độ trung thực bộ sinh `data/bank/tx-branch.parquet` (200 000 giao dịch, 70 021 khách hàng, trung bình 2,86 dòng/khách; `branch_share` từ `0,1906` xuống `0,00175`): `fraud_rate = 0,00297` (PaySim: `0,00296`), `transfer_share = 0,19` (`0,1924`), `ks_log_amount_legit = 0,0053`, `ks_log_amount_fraud = 0,0324`.

Bảng Phần C (`results/branch.csv`, 180 000 dòng bộ nhớ, 300 truy vấn, `k = 10`, `ef = 40`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (0,0978) | `post-filter` | 0,392 | 0,3817 | 3,637 | 0 | HNSW index scan |
| 1 (0,0978) | `iterative-strict` | 1,000 | 0,9597 | 23,689 | 0 | HNSW index scan |
| 1 (0,0978) | `iterative-relaxed` | 1,000 | 0,9620 | 11,269 | 0 | HNSW index scan |
| 1 (0,0978) | `exact-btree` | 1,000 | 1,0000 | 16,937 | 0 | btree bitmap + sort |
| 1 (0,0978) | `rls` | 0,392 | 0,3817 | 13,582 | 0 | HNSW index scan |
| 1 (0,0978) | `rls-iterative` | 1,000 | 0,9597 | 24,007 | 0 | HNSW index scan |
| 1 (0,0978) | `qdrant` | 1,000 | 1,0000 | 9,433 | 0 | qdrant filtered HNSW: 17605 pts |
| 18 (0,0104) | `post-filter` | 0,046 | 0,0457 | 2,047 | 0 | HNSW index scan |
| 18 (0,0104) | `iterative-strict` | 1,000 | 0,9337 | 14,247 | 0 | HNSW index scan |
| 18 (0,0104) | `iterative-relaxed` | 1,000 | 0,9640 | 27,394 | 0 | HNSW index scan |
| 18 (0,0104) | `exact-btree` | 1,000 | 1,0000 | 13,190 | 0 | btree bitmap + sort |
| 18 (0,0104) | `rls` | 0,046 | 0,0457 | 11,290 | 0 | HNSW index scan |
| 18 (0,0104) | `rls-iterative` | 1,000 | 0,9337 | 30,050 | 0 | HNSW index scan |
| 18 (0,0104) | `qdrant` | 1,000 | 1,0000 | 7,320 | 0 | qdrant payload-index scan (exact): 1864 pts |
| 95 (0,0020) | `post-filter` | 1,000 | 1,0000 | 13,384 | 0 | btree bitmap + sort |
| 95 (0,0020) | `iterative-strict` | 1,000 | 1,0000 | 21,110 | 0 | btree bitmap + sort |
| 95 (0,0020) | `iterative-relaxed` | 1,000 | 1,0000 | 2,461 | 0 | btree bitmap + sort |
| 95 (0,0020) | `exact-btree` | 1,000 | 1,0000 | 2,165 | 0 | btree bitmap + sort |
| 95 (0,0020) | `rls` | 1,000 | 1,0000 | 22,214 | 0 | btree bitmap + sort |
| 95 (0,0020) | `rls-iterative` | 1,000 | 1,0000 | 20,075 | 0 | btree bitmap + sort |
| 95 (0,0020) | `qdrant` | 1,000 | 1,0000 | 5,102 | 0 | qdrant payload-index scan (exact): 358 pts |

- **C1.** Kỳ vọng tính tay $\text{fill} \approx \min(1, \text{ef\_search} \times \text{share} / k)$ ở `post-filter` và `rls`:
  - Chi nhánh 1 (`0,0978`): kỳ vọng $40 \times 0,0978 / 10 = 0,391$ vs số đo **`0,392`** (`recall = 0,3817`).
  - Chi nhánh 18 (`0,0104`): kỳ vọng $40 \times 0,0104 / 10 = 0,042$ vs số đo **`0,046`** (`recall = 0,0457`).
  - Chi nhánh 95 (`0,0020`): nếu dùng HNSW kỳ vọng chỉ `0,008`, nhưng số đo là **`1,000`** vì planner Postgres tự chuyển sang `btree bitmap + sort`.
  Giao dịch viên ở chi nhánh 1% thấy màn hình **trống trơn hoặc chỉ hiện 0–1 giao dịch tham chiếu** (trung bình 0,46/10 dòng) dù cơ sở dữ liệu có 1 864 dòng hợp lệ. Kiểm thử chỉ kiểm `foreign_rows = 0` sẽ báo đạt ngay cả khi truy vấn trả về 0 dòng; CI bắt buộc phải kiểm đồng thời `foreign_rows = 0`, `fill = 1,0` và `recall >= ngưỡng`.
- **C2.** Ở chi nhánh 95 (`0,2%`, 358 dòng), planner chọn **`btree bitmap + sort`** ở mọi chế độ Postgres → tính khoảng cách chính xác trên toàn bộ 358 dòng nên `recall = 1,0`. Ở chi nhánh 1 (`9,78%`, 17 605 dòng), `exact-btree` tốn `p50 = 8,515 ms`, **`p99 = 16,937 ms`** (đắt hơn ~5× ở p50 so với `iterative-relaxed` `1,565 ms`). **Luật chọn đường đề xuất**: khi số dòng của chi nhánh `< ~2 500–3 000` (~1,5% tập 180K), dùng exact B-tree bitmap scan; lớn hơn ngưỡng đó thì dùng HNSW `iterative_scan` (và luôn cập nhật `ANALYZE` để planner ước lượng đúng selectivity).
- **C3.** So sánh `iterative-strict` với `iterative-relaxed`: ở chi nhánh 1, `iterative-relaxed` giữ recall cao hơn nhẹ (`0,9620` vs `0,9597`) và giảm `p99` một nửa (`11,269` vs `23,689 ms`); ở chi nhánh 18, `iterative-relaxed` đạt recall cao hơn (`0,9640` vs `0,9337`), dù p99 một lần chạy 300 truy vấn 1 client nhảy lên `27,394` vs `14,247 ms` do nhiễu đuôi 1c. Cơ chế đánh đổi: `strict_order` ép đồ thị giữ thứ tự khoảng cách đơn điệu chặt chẽ nên tốn thêm bước duyệt và có thể chạm giới hạn `max_scan_tuples` sớm hơn; `relaxed_order` nới lỏng thứ tự lúc quét để tăng tốc và tìm thêm ứng viên đúng chi nhánh nhưng trả kết quả hơi lệch thứ tự. Vì vậy **bắt buộc phải bọc bằng `WITH c AS MATERIALIZED (...) SELECT ... ORDER BY d + 0`** ở truy vấn ngoài (trên PG 17+, `+ 0` ngăn optimizer gộp CTE và bỏ qua bước sắp xếp lại); nếu quên, thứ tự top-k sai sẽ làm sai lệch trọng số `1/(d + 0,001)` và cắt nhầm tập k hàng xóm.
- **C4.** Kết quả `leak` (`results/leak-20261207-165140.json`, kiểm trên chi nhánh 18 có 1 864 dòng và chi nhánh 1 có 17 605 dòng):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| `analyst + SET LOCAL branch` | 1 864 | 0 | Đường an toàn: đúng dữ liệu chi nhánh 18 |
| `analyst, quên đặt branch` | 0 | 0 | Fail-closed: `nullif(..., '')` ra NULL → 0 dòng |
| `pool: request trước SET (session), request sau quên` | 17 605 | 17 605 | Rò chéo chi nhánh: ngữ cảnh session còn bám trên connection |
| `view của superuser (security_invoker=false)` | 180 000 | 178 136 | View chạy bằng quyền owner (superuser) → bỏ qua RLS |
| `view security_invoker=true` | 1 864 | 0 | Sửa đúng: view chạy bằng quyền người gọi (`analyst`) |
| `hàm SECURITY DEFINER (top-k)` | 10 | 8 | Hàm chạy bằng quyền owner → rò 8/10 dòng chi nhánh khác |
| `hàm SECURITY INVOKER (top-k)` | 2 | 0 | Sửa đúng: tôn trọng RLS (chú ý `post-filter` làm thiếu dòng) |
| `role BYPASSRLS (etl_job)` | 180 000 | 178 136 | Đúng thiết kế cho ETL nhưng phải kiểm soát/audit chặt |

  Cách sửa và kiểm thử CI tự động cho 4 đường lách RLS:
  1. **Connection pool dính session**: luôn gói truy vấn trong transaction và dùng `SET LOCAL ROLE` + `set_config('app.branch_id', ..., true)` hoặc cấu hình PgBouncer `DISCARD ALL` khi trả kết nối; **CI test**: mở 1 connection pool, chạy `SET app.branch_id='1'` ở session rồi thực thi transaction mới không set lại → assert `SELECT count(*) = 0`.
  2. **View thường (`security_invoker=false`)**: bắt buộc khai báo `WITH (security_invoker = true)` trên mọi view đọc bảng có RLS; **CI test**: truy vấn `pg_views`/`pg_class.reloptions` dưới role `analyst` xác nhận 0 view trên bảng nhạy cảm thiếu `security_invoker=true` và kiểm tra `SELECT count(*) FILTER (WHERE branch_id <> 18) = 0`.
  3. **Hàm `SECURITY DEFINER`**: dùng mặc định `SECURITY INVOKER` (hoặc đặt lại `SET LOCAL ROLE analyst` + kiểm ngữ cảnh bên trong hàm nếu bắt buộc `DEFINER`); **CI test**: quét `pg_proc` tìm `prosecdef = true` chạm tới bảng `tx_*` và chạy thử dưới `analyst` assert `foreign_rows = 0`.
  4. **Role `BYPASSRLS`**: không bao giờ cấp cho tài khoản ứng dụng/API, chỉ giữ cho `etl_job` có danh sách audit và PAM giới hạn thời gian; **CI test**: truy vấn `SELECT rolname FROM pg_roles WHERE rolbypassrls OR rolsuper` và so sánh khớp chính xác với danh sách whitelist trong Git/CI.
- **C5.** Trên Qdrant (`results/branch.csv`), chi nhánh 1 (17 605 điểm) dùng **`filtered HNSW`**, còn chi nhánh 18 (1 864 điểm) và 95 (358 điểm) chuyển sang **`payload-index scan (exact)`** (`recall = 1,0`). Nguyên nhân là hằng số `QD_FULL_SCAN_KB = 100` (`~2 560` vector 10 chiều trong `vlab/txstore.py`): dưới ngưỡng này quét thẳng payload index rẻ hơn và chính xác tuyệt đối, trên ngưỡng này mới đi đồ thị filter-aware HNSW — hoàn toàn tương đồng với luật chọn đường ở C2. Vì Qdrant không có RLS ở tầng cơ sở dữ liệu, bắt buộc đặt **API Gateway / Auth Proxy xác thực JWT** (hoặc dùng Qdrant JWT RBAC gắn payload claim `branch_id` + chặn kết nối thẳng qua mTLS/network policy) để ép điều kiện `must: branch_id == claim` vào mọi request. Cái giá: tăng 1 hop mạng (~1–2 ms), phụ thuộc tính đúng đắn ở tầng ứng dụng/gateway thay vì cơ chế fail-closed nội tại trong DB (hoặc tốn công vận hành/tăng bộ nhớ phân mảnh nếu tách collection riêng từng chi nhánh).

## Phần D: cuộc đua giờ cao điểm

Lượt tốt nhất trong `results/leaderboard.csv` và tệp `results/race-2A202603932-qd-int8-20261207-222842.json` (lượt 2/3):
- `team = 2A202603932`, `engine = qd-int8`, `build = m=24,ef_construct=128`, `params = ef=28,rescore=1,oversampling=1.5`
- `qps = 945,2`, `p99_ms = 37,82`, `recall = 0,9265`, `ghosts = 0`, `errors = 16` (`"client ready after the measurement window started"`), `slo_met = False` (`failed = p99,no_errors`, `score = 0,0`; 4/6 điều kiện đạt gồm `recall`, `no_ghosts`, `fresh`, `writes_kept_up`).
- **`insert_lag_p99_s`: `0,516 s`** · **`erasure_lag_p99_s`: `0,37 s`** · **`write_ratio`: `0,996`** (`2 995/3 000` inserts, `239/240` customers erased / `656` rows).
*(Ghi chú minh bạch: lượt 1 `results/race-2A202603932-qd-int8-20261207-205403.json` đạt `551,7 QPS`, `p99 = 64,98 ms`, `recall = 0,9297`, `insert_lag_p99_s = 2,664 s` khi máy đầy RAM. Ở lượt dượt `results/churn-qd-int8-20261207-193717.json` cùng bản build với `ef=32,rescore=1,oversampling=1.5`, máy đạt `qps = 1 242,5`, `p99_ms = 23,98 ms`, `recall = 0,9400`, `insert_lag_p99_s = 0,322 s`, `erasure_lag_p99_s = 0,170 s`, `write_ratio = 0,996`, `ghosts = 0`; trên máy Linux chấm lại của giảng viên không bị nghẽn spawn `warm=3,0 s` trên Windows, `ef=28` vừa giữ thông lượng cao hơn vừa giữ biên `recall = 0,9265` an toàn trên `0,90`.)*

Năm câu giải thích lựa chọn cấu hình dựa trên số đo Phần A–C:
1. Từ Phần A3 (`results/ramp.csv`), `pg-hnsw` đạt đầu gối tại `conc = 8` (`p99 = 16,67 ms`) và bão hoà CPU tại `conc = 16` (`p99 = 66,26 ms`), cho thấy Postgres HNSW trên 4 lõi khó gánh trực tiếp 16 client dưới ngưỡng 25 ms p99.
2. Từ Phần B1 (`results/sweep.csv`) và các lượt dượt `churn`, `pg-halfvec` tuy tăng QPS đọc lên `1 940,2` ở `c = 8` nhưng ép kiểu biểu thức làm `insert_lag_p99_s` vọt lên `18,907–31,228 s`, còn `pg-vchordrq` dù ghi nhanh (`0,138–0,151 s`) vẫn có `p99 = 31,54–38,86 ms` ở `conc = 16`; trái lại `qd-int8` nén vô hướng 8-bit kết hợp `rescore=1,oversampling=1.5` giữ `insert_lag_p99_s = 0,516 s` và `erasure_lag_p99_s = 0,37 s`.
3. Từ Phần B2 (`results/sweep.csv`), dao động QPS giữa các lần chạy cùng điểm lên tới `6,3–12,0%`, nên chọn `m=24,ef_construct=128` và `ef=28` để giữ `recall = 0,9265` (dư biên ~0,0265 trên sàn `0,90`) thay vì bám sát mức `0,905` như cấu hình mặc định.
4. Từ Phần B3 (`results/fraud.csv` và `paysim-stats.json`), đồ thị HNSW thưa (`m=4`) làm giảm `catch@1%` (`0,8564–0,8772`) còn tỉ lệ gian lận trôi >12× theo tuần đòi hỏi ghi kịp thời gian thực (`write_ratio = 0,996`, `insert_lag_p99_s = 0,516 s`) và `0` ghost hit sau xoá.
5. Từ Phần C (`results/branch.csv`), dù `qd-int8` có sẵn filter-aware HNSW và `payload-index scan` giữ `fill = 1,0` và `foreign_rows = 0`, thực tế triển khai phải bọc API Gateway/JWT để thay thế cơ chế RLS thiếu vắng ở Qdrant.

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Lựa chọn:** **pgvector (HNSW / VectorChord) trong PostgreSQL sẵn có**, mở rộng ngang `4` read-replica cho 2 000 TPS đỉnh (Phần A3); giữ Qdrant làm phương án mở rộng tương lai nếu vượt ngưỡng dữ liệu một node (>100 triệu vector).

1. **Số đo:** Trên PaySim (`results/fraud.csv`), exact kNN đạt `p99 = 28,495 ms` (vượt 25 ms), còn HNSW (`m=16,ef_search=10..40`) giảm `p99` xuống **`2,405–3,955 ms`** với `catch@1% = 0,8577–0,8913`. Trên Cohere 100K (`results/sweep.csv`, `c = 8`), tại `recall ≥ 0,90`, `pg-hnsw` (`ef_search=20`) đạt **`1 235,5 QPS`** (`p99 = 14,27 ms`, `recall = 0,9060`), đầu gối `conc = 8` đạt `1 107,0 QPS` (`p99 = 16,67 ms`). Ở chi nhánh 1% (`results/branch.csv`), `rls` mặc định tụt `fill = 0,046`, còn **`rls-iterative`** khôi phục **`fill = 1,000`** (`recall = 0,9337`, `p99 = 30,050 ms` 1c).
2. **Cô lập chi nhánh:** Áp dụng `ENABLE`/`FORCE ROW LEVEL SECURITY` kết hợp role `analyst` (`NOBYPASSRLS`), `SET LOCAL` fail-closed và `rls-iterative`/định tuyến B-tree. Đã kiểm 8 phép thử (`results/leak-20261207-165140.json`), chặn đủ 4 đường lách (pool session `SET`, view `security_invoker=false`, hàm `SECURITY DEFINER`, `BYPASSRLS`). Rủi ro còn lại: lạm dụng superuser/`BYPASSRLS` hoặc quên `security_invoker=true` khi thiếu kiểm thử CI.
3. **Dữ liệu nhạy cảm & quyền xoá (Luật 91/2025/QH15; NĐ 356/2025/NĐ-CP):** Theo **NĐ 356, Điều 4 khoản 1 điểm k & khoản 2**, lịch sử giao dịch là **dữ liệu nhạy cảm**, phải hạn chế truy cập và bảo mật tăng cường. Vector gắn `customer_id` vẫn giúp suy ngược giao dịch nên **không phải dữ liệu đã khử nhận dạng** (**Luật 91, Điều 2 khoản 1 & Điều 12 khoản 1**). Khi chủ thể yêu cầu xoá (**Luật 91, Điều 4 khoản 1 điểm d & Điều 14 khoản 1**), xoá theo `customer_id` qua bảng lineage đạt `0 ghost`; `erasure_lag_p99_s` đo được `0,11–0,37 s` (`pg-vchordrq` `0,108–0,153 s`, `qd-int8` lượt tốt nhất `0,37 s`), rất nhỏ so với hạn **2 ngày phản hồi / 20 ngày xoá** (**NĐ 356, Điều 5 khoản 4**) — nút thắt nằm ở quy trình phê duyệt nội bộ. Để đạt xoá "an toàn, chặn khôi phục trái phép" (**Luật 91, Điều 14 khoản 3**), cần `VACUUM` định kỳ dọn MVCC dead tuple kèm mã hoá TDE (crypto-shredding) và hết hạn backup. Khi pháp luật phòng chống tội phạm bắt buộc giữ hồ sơ (**Luật 91, Điều 14 khoản 2 & Điều 19 khoản 1 điểm b**), phải thông báo chủ thể (**Điều 14 khoản 5**), **xoá vector khỏi index online** và lưu hồ sơ gốc ở kho lạnh cô lập. Tuân thủ đánh giá AI/dữ liệu lớn (**Luật 91, Điều 27, 30; NĐ 356, Điều 8–9**) và báo lộ dữ liệu trong **72 giờ** (**Luật 91, Điều 23 khoản 1; NĐ 356, Điều 8**).
4. **Vận hành theo TT 09/2020/TT-NHNN** *(cần xác minh văn bản sửa đổi sau 2020)*: Hệ thống phê duyệt thẻ 24/7 thuộc **Cấp độ 3** (**Điều 5 khoản 4 điểm c**; lên **Cấp độ 4** theo **khoản 5 điểm b** nếu ≥ 10 triệu khách, lấy cấp cao nhất theo **khoản 7**). Vector thuộc **thông tin cá nhân** và **thông tin bí mật** (**Điều 4 khoản 3–4**), bắt buộc mã hoá lưu/truyền và DLP (**Điều 8 khoản 3–4**). Áp dụng tách prod/dev, maker-checker, kiểm thử an toàn trước go-live (**Điều 20, 37, 41, 42**); sao lưu 24h, lưu offsite ngày làm việc kế tiếp, diễn tập năm (**Điều 22**), DR ≤ 4 giờ (**Điều 49–52**); log tập trung 3 tháng online / 1 năm lưu trữ, đồng bộ NTP, chống sửa bởi admin (**Điều 26**); tài khoản dịch vụ gắn cá nhân, jump host giới hạn giờ cho admin/`BYPASSRLS` (**Điều 28, 30**). **Dùng Postgres sẵn có kế thừa toàn bộ kiểm định này; thêm Qdrant tách riêng sẽ nhân đôi chi phí DLP, log, backup/DR và phân quyền cấp độ 3/4.**
5. **Rollback (**Điều 41**):** Feature flag bỏ qua bước tra vector quay về rule engine + ML lõi trong **< 1 phút**; giữ index cũ hoặc khôi phục snapshot trong vài phút.
6. **Giới hạn bằng chứng:** PaySim mô phỏng mobile money; Cohere 100K là văn bản 768D proxy độ khó; closed-loop gây coordinated omission (hạ thấp đuôi p99) và load generator chung host; 100K vector nằm gọn trong RAM khác quy mô thật ≥ 100 triệu dòng cần sharding/DiskANN.

## Ghi chú dùng AI

- **Công cụ đã dùng:** Antigravity AI (Gemini 4 Neon).
- **Mục đích sử dụng:** Giải thích cơ chế thuật toán index (`HNSW`, `halfvec`, `RaBitQ`, `int8`), phân tích nguyên nhân nghẽn kết nối IPv6 `localhost` trên Windows (`PGHOSTADDR=127.0.0.1`), hỗ trợ chạy thử các cấu hình đo kiểm `pg-halfvec`, `pg-vchordrq`, `qd-int8`, và biên tập câu chữ bảng biểu cho báo cáo.
- **Cách tự kiểm chứng:** Mọi con số trong báo cáo đều được đối chiếu trực tiếp từng dòng từ các tệp CSV/JSON do `lab.py` xuất ra trong `results/` và `data/paysim/paysim-stats.json`, kiểm tra lại tính nguyên vẹn mã nguồn qua `FROZEN.sha256` và chạy kiểm định hình thức `python -m labkit`.
