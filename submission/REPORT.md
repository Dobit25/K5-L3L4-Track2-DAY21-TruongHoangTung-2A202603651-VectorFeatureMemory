# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Trương Hoàng Tùng · MSSV: 2A202603651 · Mã học viên (`--team`): 2A202603651

Máy đo: CPU `13th Gen Intel(R) Core(TM) i5-13450HX`, số lõi `10 lõi vật lý / 16 luồng logic`, RAM `15,8 GB`, hệ điều hành `Windows 11 Home Single Language (10.0.26300)`, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): `compose.yaml` (`d21lab-pg` ghim `cpuset 0-3`, `d21lab-qdrant` ghim `cpuset 4-7`, mỗi container 3 GB RAM)

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng & gateway (POS/switch → API gateway, TLS, giải mã) | 15 | Chi phí TLS termination, xác thực chữ ký thông điệp và hành trình mạng nội bộ |
| Nạp trạng thái & tính 10 đặc trưng tiền phê duyệt | 15 | Đọc bộ đếm velocity 24h theo `customer_id`, chuẩn hoá z-score 10 đặc trưng |
| Tra vector | ≤ 25 (p99) | Bước tìm top-k ANN nặng CPU/I/O nhất ngoài core switch; giữ ≤ 25% ngân sách để đủ đệm tránh rơi sang giám sát bất đồng bộ |
| Rule engine & mô hình chấm điểm gian lận | 20 | Tính điểm hàng xóm trọng số $1/(d + 0,001)$, chạy luật nghiệp vụ và mô hình phân loại |
| Kiểm tra số dư, giữ hạn mức & quyết định core banking | 15 | Khoá hạn mức (hold) trên core ledger và phản hồi mã phê duyệt |
| Ghi audit log & dự phòng đuôi cộng dồn (headroom) | 10 | Đẩy bản ghi kiểm toán bất đồng bộ và đệm cho dao động p99 nối tiếp |

Vì sao SLO đặt trên p99 chứ không phải trung bình: Độ trễ trung bình che giấu phân phối đuôi dài; trên `results/ramp.csv` (dòng 8, `conc=64`), `mean_ms = 22,87` ms vẫn nhỏ hơn 25 ms nhưng `p99_ms = 64,09` ms đã vượt ngưỡng gần 2,6×. Ở lưu lượng 2 000 TPS, 1% đuôi tương ứng 20 giao dịch/giây bị trễ quá hạn sẽ rơi sang giám sát bất đồng bộ khiến gian lận lọt qua trước khi bị chặn, đồng thời khi nhiều bước chạy nối tiếp nhau, xác suất một giao dịch dính đuôi ở ít nhất một bước bị khuếch đại mạnh (tail amplification).

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): `p50_ms = 9,474` ms và `p99_ms = 11,975` ms (`results/fraud.csv` dòng 2, bộ nhớ `70 119` dòng × `10` chiều, `9 526` truy vấn, 1 client). Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc: Ở quy mô 70K × 10 chiều với 1 client, exact nằm gọn dưới p99 ≤ 25 ms nên chưa bắt buộc ANN về độ trễ đơn lẻ, nhưng chỉ phục vụ tối đa ~105 QPS/lõi (~420 QPS/4 lõi). Vì exact kNN quét tuyến tính $O(N \cdot d)$, nhân tỉ lệ `11,975 ms × (N / 70 119) ≤ 25 ms` suy ra p99 đơn lẻ bắt đầu vượt 25 ms từ khoảng **~146 000 dòng** (~150K–200K giao dịch × 10 chiều), và chạm ngưỡng sớm hơn nhiều khi có 16 client tranh CPU hoặc vector nhiều chiều (768 chiều). Ở quy mô ngân hàng thật (chục–100 triệu giao dịch), ANN là bắt buộc.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png`: Đầu gối nằm trong khoảng **`conc = 8` đến `conc = 16`** (`pg-hnsw`, `ef_search=40`, `results/ramp.csv` dòng 2–8). Từ `conc = 1 → 4`, QPS tăng gần tuyến tính (`465,6 → 1 006,7 → 2 062,9`, `p99 ≤ 5,18` ms); tại `conc = 8`, hệ thống dùng `3,64/4` lõi đạt `2 739,7` QPS (`p99 = 6,74` ms); tại `conc = 16`, CPU bão hoà `3,94/4` lõi, QPS đạt đỉnh `2 857,6` nhưng `p99` tăng vọt lên `14,00` ms; từ `conc = 32` và `64`, QPS phẳng/giảm nhẹ (`2 826,9 → 2 805,0`) trong khi `p99` nhảy lên `30,68 → 64,09` ms (vượt SLO 25 ms). Kiểm `L=X*R` so với `conc`: `1,00 / 1`, `2,00 / 2`, `4,00 / 4`, `8,00 / 8`, `16,00 / 16`, `32,03 / 32`, `64,15 / 64` (`results/ramp.csv` dòng 2–8), sai lệch tối đa 0,23%, khớp định luật Little cho hệ closed-loop. Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính: Tính trần thuần lý `⌈2 000 / 2 857,6⌉ = 1` replica nhưng khi chạy sát bão hoà chỉ cần burst open-loop hoặc ghi song song sẽ vỡ p99. Giữ điểm vận hành an toàn dưới đầu gối (50–60% thông lượng đỉnh ≈ `1 430–1 700` QPS/node để `p99 < 6` ms) cần `⌈2 000 / 1 430⌉ = 2` replica chịu tải + `1` replica dự phòng N+1 = **3 replica** (tối thiểu 2 replica active-active).

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (`results/sweep.csv`, kèm `results/pareto.png` và `results/state.json`):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | mặc định (`m=16,ef_construction=64`) | 57,2 | 371,1 | 891,0 | `ef_search=20` (`results/sweep.csv` dòng 3) | 0,9046 | 3 938,2 |
| `pg-vchordrq` | mặc định (`lists=300,build_threads=4`) | 8,9 | 394,3 | 880,6 | `probes=10` (`results/sweep.csv` dòng 14) | 0,9048 | 2 484,6 |
| `pg-halfvec` | mặc định (`m=16,ef_construction=64`) | 53,5 | 185,6 | 891,4 | `ef_search=20` (`results/sweep.csv` dòng 19) | 0,9025 | 3 847,6 |
| `qd-int8` | mặc định (`m=16,ef_construct=64`) | 7,0 | 2 077,0 | 660,3 | `ef=32` (`results/sweep.csv` dòng 25) | 0,9013 | 3 497,8 |
| `qd-binary` | mặc định (`m=16,ef_construct=64`) | 5,0 | 2 024,0 | 431,1 | Không đạt (`ef=256`, `results/sweep.csv` dòng 33) | 0,6527 | 2 684,5 |

*(Ghi chú: dung lượng Postgres là `index_mb`, dung lượng Qdrant trong `sweep.csv` là `disk_mb` toàn collection cả bảng vector gốc và WAL; trong `results/state.json`, `qd-int8` khi idle sau race/churn còn `1 795,0` MB).*

VectorChord so với HNSW (thời gian build và cái giá phải trả): `pg-vchordrq` build nhanh hơn **6,43×** (`8,9` s so với `57,2` s ở `pg-hnsw`, dòng 14 vs 3) nhờ phân cụm k-means và mã hoá RaBitQ chạy đa luồng. Cái giá phải trả tại ngưỡng recall ~0,905 là QPS thấp hơn **36,9%** (`2 484,6` vs `3 938,2` QPS, `p99 = 7,73` vs `4,47` ms), index lớn hơn nhẹ (`394,3` vs `371,1` MB) và phụ thuộc tâm cụm IVF khi phân phối dữ liệu trôi (tuy nhiên ở vùng recall cực cao `≥ 0,9948`, dòng 17 vs 7, `pg-vchordrq` đạt `835,5` QPS cao hơn `pg-hnsw` `601,5` QPS). `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: `pg-halfvec` giảm kích thước index đúng **50,0%** (`371,1 → 185,6` MB, dòng 3 vs 19) do lưu mỗi chiều 2 byte float16 thay vì 4 byte float32; ở tập lớn tràn RAM, QPS có thể tăng nhờ giảm một nửa lưu lượng đọc page I/O và nhồi được gấp đôi đỉnh đồ thị vào `shared_buffers` (ở 100K nằm gọn RAM, chi phí ép kiểu fp16 khiến `3 847,6` QPS tương đương/thấp hơn `2,3%` so với `3 938,2` QPS, nằm trong nhiễu đo).

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `pg-hnsw`, `ef_search=40`, `conc=8`, `results/sweep.csv` dòng 8–10): QPS lần lượt là **`2 325,5`**, **`2 622,0`**, **`2 566,9`** (trung bình `2 504,8`, độ lệch chuẩn `157,7` hay CV ≈ `6,3%`, biên độ max−min `296,5` QPS ≈ `11,8%`; nếu gộp cả lượt sweep dòng 4 `2 869,9` QPS thì dải dao động rộng ~21%), recall **`0,9540`** (dao động `0,0000` do duyệt đồ thị tất định). Khác biệt tối thiểu đáng tin giữa hai cấu hình: **≥ 15–20% QPS** (khoảng 2–3× độ lệch chuẩn đo trên máy thực nghiệm) mới đủ tin cậy là khác biệt thực chất.

**B3.** Bảng PaySim (`results/fraud.csv`, bộ nhớ `70 119` giao dịch bước `≤ 327`, `9 526` truy vấn gồm `4 526` gian lận, `k=10`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| `none` | `exact` (dòng 2) | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 11,975 |
| `hnsw` (`m=16,ef_construction=64`, lần 1) | `ef_search=5` (dòng 3) | 0,4697 | 0,5004 | 0,8654 | 0,9603 | 1,800 |
| `hnsw` (`m=16,ef_construction=64`, lần 1) | `ef_search=10` (dòng 4) | 0,9313 | 1,0000 | 0,8626 | 0,9730 | 1,849 |
| `hnsw` (`m=16,ef_construction=64`, lần 1) | `ef_search=40` (dòng 6) | 0,9445 | 1,0000 | 0,8767 | 0,9759 | 2,243 |
| `hnsw` (`m=16,ef_construction=64`, lần 1) | `ef_search=100` (dòng 7) | 0,9542 | 1,0000 | 0,8836 | 0,9783 | 2,016 |
| `hnsw` (`m=16,ef_construction=64`, lần 2) | `ef_search=5` (dòng 8) | 0,4860 | 0,5006 | 0,8851 | 0,9658 | 1,773 |
| `hnsw` (`m=16,ef_construction=64`, lần 2) | `ef_search=40` (dòng 11) | 0,9779 | 1,0000 | 0,8893 | 0,9784 | 1,919 |
| `hnsw` (`m=4,ef_construction=16`, lần 1) | `ef_search=5` (dòng 13) | 0,3888 | 0,5002 | 0,7925 | 0,9380 | 3,923 |
| `hnsw` (`m=4,ef_construction=16`, lần 1) | `ef_search=10` (dòng 14) | 0,6922 | 1,0000 | 0,8155 | 0,9624 | 1,694 |
| `hnsw` (`m=4,ef_construction=16`, lần 1) | `ef_search=40` (dòng 16) | 0,7357 | 1,0000 | 0,8619 | 0,9749 | 1,680 |
| `hnsw` (`m=4,ef_construction=16`, lần 2) | `ef_search=10` (dòng 18) | 0,8365 | 1,0000 | 0,8696 | 0,9772 | 1,644 |
| `hnsw` (`m=4,ef_construction=16`, lần 2) | `ef_search=40` (dòng 20) | 0,8585 | 1,0000 | 0,8825 | 0,9783 | 1,714 |
| `ivfflat` (`lists=265`) | `probes=1` (dòng 21) | 0,8740 | 0,9990 | 0,8973 | 0,9785 | 1,568 |
| `ivfflat` (`lists=265`) | `probes=4` (dòng 23) | 0,9990 | 1,0000 | 0,8917 | 0,9796 | 2,135 |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: Mọi lượt HNSW với `ef_search=5` (`fill = 0,5002–0,5007`, dòng 3, 8, 13, 17) trả về tối đa `5/10` dòng vì hàng đợi ứng viên của `ef_search` nhỏ hơn `k=10`; ngoài ra `ivfflat probes=1, 2` cũng thiếu nhẹ (`0,9990` và `0,9998`, dòng 21–22) khi một cụm Voronoi chứa ít hơn 10 vector. Postgres không ném exception mà âm thầm trả ít hơn `k` dòng. Trong production cần giám sát trực tuyến `underfill_rate = P(returned_rows < k)` và `mean_fill_ratio = avg(returned_rows / k)`, cảnh báo ngay khi `underfill_rate > 0,1%`.
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: So với exact (`recall=1,0`, `catch@1%=0,8915`, dòng 2): (i) ở `m=16, ef_search=5` (dòng 3 & 8), recall tụt rất mạnh xuống `0,4697–0,4860` (`-0,530` / `-0,514`) nhưng `catch@1%` chỉ giảm nhẹ còn `0,8654–0,8851` (`-0,0261` / `-0,0064`); (ii) ở `m=4, ef_construction=16` (`ef_search=10`, dòng 14 & 18), dù `fill=1,0`, lần build 1 tụt recall xuống `0,6922` (`-0,308`) kéo `catch@1%` rơi xuống `0,8155` (`-0,0760`), đồng thời dao động rất lớn giữa hai lần build ngẫu nhiên tầng nút (`recall` chênh `+0,144`, `catch@1%` chênh `+0,054` giữa dòng 14 và 18). Cơ chế: công thức chấm điểm `1/(d + 0,001)` dồn phần lớn trọng số vào 1–3 hàng xóm sát nhất và cụm gian lận PaySim tập trung dày quanh mẫu rút cạn tài khoản (`drains_account=1`); `m=16, ef=5` vẫn chạm đúng top 5 hàng xóm gần nhất (chỉ thiếu hàng xóm 6–10), còn đồ thị thưa `m=4` dễ mắc kẹt cực trị cục bộ làm mất chính top 1–3 hàng xóm quyết định. (Đáng chú ý `ivfflat probes=1` dòng 21 có `recall=0,8740` nhưng `catch@1%=0,8973` nhỉnh hơn exact vì bỏ bớt hàng xóm xa gây nhiễu.) Kết luận cho hội đồng: đặt SLO trên **cả hai** — `recall@k` + `fill` ở tầng hạ tầng trực tuyến để phát hiện lỗi chỉ mục/thiếu dòng, và `catch@1%` định kỳ trên nhãn hậu kiểm làm SLO nghiệp vụ.
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: Trên 70K dòng PaySim, exact đã đạt `p99 = 11,975` ms (`≤ 25` ms), nhưng ANN (`hnsw m=16, ef_search=40` dòng 6 & 11: `p99 = 1,919–2,243` ms; `ivfflat probes=4` dòng 23: `p99 = 2,135` ms) giảm độ trễ **5–6×** ở p99 (~11× ở p50), giúp tăng thông lượng mỗi lõi CPU. Ở quy mô **100 triệu giao dịch** (~`1 426×` 70K), chi phí exact tăng tuyến tính thành **`p99 ≈ 17 giây`** (phải quét > 4 GB vector mỗi truy vấn), hoàn toàn bất khả thi trong luồng 100 ms; trong khi HNSW chỉ tăng xấp xỉ $O(\log N)$ (~`1,65×` số bước duyệt), nên ANN là bắt buộc.
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: Trong `data/paysim/paysim-stats.json` (dòng 13–19), tỉ lệ gian lận trôi mạnh từ tuần 0 (`0,225%`), tuần 1 (`0,149%`), tuần 2 (`0,335%`) lên tuần 3 (`1,881%`) và tuần 4 (`2,815%`, gấp ~12,5× tuần đầu). Nếu bộ nhớ tra cứu bị "già" không nạp ca gian lận mới, truy vấn thủ đoạn mới sẽ chỉ gặp hàng xóm hợp lệ cũ làm tụt `catch@1%` âm thầm (và làm lệch tâm cụm IVF). Do đó Phần D đặt `insert_lag_p99_s ≤ 2 s` để chuỗi giao dịch chiếm đoạt tài khoản vừa xác nhận được nạp ngay vào bộ nhớ nhằm chặn các giao dịch kế tiếp trong cùng đợt tấn công.

## Phần C: lọc theo chi nhánh và RLS

Bộ sinh tầng B hiệu chỉnh từ PaySim (`200 000` giao dịch, `70 021` khách hàng, TB `2,86` dòng/khách, 100 chi nhánh Zipf từ `19,06%` đến `0,175%`, nạp `180 000` dòng vào `tx_branch`): tỉ lệ gian lận `0,297%` vs PaySim `0,296%`, tỉ lệ `TRANSFER` `19,00%` vs `19,24%`, thống kê KS `log(1+amount)` = `0,0053` (hợp lệ) và `0,0324` (gian lận).

Bảng Phần C (`results/branch.csv`, `k=10, ef_search=40`, 300 truy vấn):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | `post-filter` (dòng 2) | 0,390 | 0,3780 | 1,352 | 0 | `HNSW index scan` |
| 1 (9,78%) | `iterative-strict` (dòng 3) | 1,000 | 0,9547 | 1,968 | 0 | `HNSW index scan` |
| 1 (9,78%) | `iterative-relaxed` (dòng 4) | 1,000 | 0,9550 | 3,064 | 0 | `HNSW index scan` |
| 1 (9,78%) | `exact-btree` (dòng 5) | 1,000 | 1,0000 | 8,927 | 0 | `btree bitmap + sort` |
| 1 (9,78%) | `rls` (dòng 6) | 0,390 | 0,3780 | 6,201 | 0 | `HNSW index scan` |
| 1 (9,78%) | `rls-iterative` (dòng 7) | 1,000 | 0,9547 | 9,151 | 0 | `HNSW index scan` |
| 1 (9,78%) | `qdrant` (dòng 8) | 1,000 | 0,9967 | 4,903 | 0 | `filtered HNSW (17605 pts ≥ 2560)` |
| 18 (1,04%) | `post-filter` (dòng 9) | 0,046 | 0,0460 | 3,141 | 0 | `HNSW index scan` |
| 18 (1,04%) | `iterative-strict` (dòng 10) | 1,000 | 0,9360 | 7,075 | 0 | `HNSW index scan` |
| 18 (1,04%) | `iterative-relaxed` (dòng 11) | 1,000 | 0,9587 | 5,930 | 0 | `HNSW index scan` |
| 18 (1,04%) | `exact-btree` (dòng 12) | 1,000 | 1,0000 | 3,272 | 0 | `btree bitmap + sort` |
| 18 (1,04%) | `rls` (dòng 13) | 0,046 | 0,0460 | 6,750 | 0 | `HNSW index scan` |
| 18 (1,04%) | `rls-iterative` (dòng 14) | 1,000 | 0,9360 | 15,661 | 0 | `HNSW index scan` |
| 18 (1,04%) | `qdrant` (dòng 15) | 1,000 | 1,0000 | 3,745 | 0 | `payload-index scan (exact, 1864 < 2560)` |
| 95 (0,20%) | `post-filter` (dòng 16) | 1,000 | 1,0000 | 1,547 | 0 | `btree bitmap + sort` |
| 95 (0,20%) | `iterative-strict` (dòng 17) | 1,000 | 1,0000 | 1,852 | 0 | `btree bitmap + sort` |
| 95 (0,20%) | `iterative-relaxed` (dòng 18) | 1,000 | 1,0000 | 2,242 | 0 | `btree bitmap + sort` |
| 95 (0,20%) | `exact-btree` (dòng 19) | 1,000 | 1,0000 | 2,186 | 0 | `btree bitmap + sort` |
| 95 (0,20%) | `rls` (dòng 20) | 1,000 | 1,0000 | 6,364 | 0 | `btree bitmap + sort` |
| 95 (0,20%) | `rls-iterative` (dòng 21) | 1,000 | 1,0000 | 6,714 | 0 | `btree bitmap + sort` |
| 95 (0,20%) | `qdrant` (dòng 22) | 1,000 | 1,0000 | 3,424 | 0 | `payload-index scan (exact, 358 < 2560)` |

- **C1.** Fill kỳ vọng tính tay (`ef_search × tỉ lệ / k` với `ef_search=40, k=10`) so với số đo: chi nhánh 1 (`9,78%`) kỳ vọng `0,391` vs đo `0,390` (dòng 2, 6); chi nhánh 18 (`1,04%`) kỳ vọng `0,0416` vs đo `0,046` (dòng 9, 13); chi nhánh 95 (`0,20%`) kỳ vọng nếu post-filter HNSW là `0,008` nhưng thực đo `1,000` (dòng 16, 20) vì planner đã chuyển sang `btree bitmap + sort`. Giao dịch viên ở chi nhánh 1% hầu như chỉ nhận danh sách trống hoặc 0–1 kết quả (TB `0,46` dòng thay vì 10). Do đó kiểm thử chỉ đếm `foreign_rows == 0` sẽ báo đạt giả trên hệ thống đang hỏng (`fill = 0,046`, `recall = 0,046`); bộ kiểm thử bắt buộc phải kiểm đồng thời `foreign_rows == 0`, `fill == 1,0` và `recall`.
- **C2.** Ở chi nhánh nhỏ nhất (`95`, `0,20%`, `358` điểm, dòng 16–21), planner chọn `btree bitmap + sort` theo `branch_id` nên quét toàn bộ 358 dòng và sắp xếp khoảng cách chính xác, đạt `recall = 1,0` và `p99 = 1,547–6,714` ms. Ở chi nhánh 10% (`1`, `17 605` điểm, dòng 5), `exact-btree` tốn `p99 = 8,927` ms (`p50 = 6,922` ms), chậm gấp `4,5×` `iterative-strict` (`1,968` ms, dòng 3). Luật chọn đường theo kích thước chi nhánh: chi nhánh nhỏ (`≲ 2 500–3 000` bản ghi hay `≤ ~1,5%` bảng) đi **btree + exact sort** (cho `recall = 1,0`, ở chi nhánh 1% chỉ `3,272` ms dòng 12, nhanh hơn nhiều `rls-iterative` `15,661` ms dòng 14); chi nhánh lớn hơn đi **HNSW + `iterative_scan`**.
- **C3.** `iterative-strict` giữ thứ tự khoảng cách chặt khi mở rộng đồ thị nên tốn thêm CPU/bước duyệt; `iterative-relaxed` nới lỏng thứ tự duyệt nên ở chi nhánh 1% (dòng 10 vs 11) đạt `p99 = 5,930` ms và `recall = 0,9587` tốt hơn `strict` (`7,075` ms, `0,9360`), đổi lại kết quả bước trong có thể hơi lệch thứ tự. Vì vậy bản `relaxed` bắt buộc sắp xếp lại bên ngoài qua CTE `WITH c AS MATERIALIZED (...) SELECT ... ORDER BY d + 0` (`+ 0` ngăn Postgres 17+ bỏ qua bước sort); nếu quên, thứ tự gần-xa bị xáo trộn khiến trọng số $1/(d + 0,001)$ hoặc cắt top-m phía sau sai lệch.
- **C4.** Kết quả `leak` (`results/leak-20261207-201529.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| `analyst + SET LOCAL branch` | 1 864 | 0 | Đường chuẩn an toàn: chỉ thấy đúng chi nhánh được cấp |
| `analyst, quên đặt branch` | 0 | 0 | Fail-closed: thiếu ngữ cảnh trả 0 dòng, không lộ bảng |
| `pool: request trước SET (session), request sau quên` | 17 605 | 17 605 | Rò chéo chi nhánh qua connection pool do biến session còn bám |
| `view của superuser (security_invoker=false)` | 180 000 | 178 136 | View chạy bằng quyền owner (superuser) nên vượt qua RLS |
| `view security_invoker=true` | 1 864 | 0 | Sửa đúng: view kiểm tra RLS theo quyền người gọi `analyst` |
| `hàm SECURITY DEFINER (top-k)` | 10 | 8 | Hàm chạy bằng quyền owner nên trả top-k toàn ngân hàng |
| `hàm SECURITY INVOKER (top-k)` | 2 | 0 | Sửa đúng: mặc định INVOKER tuân thủ RLS |
| `role BYPASSRLS (etl_job)` | 180 000 | 178 136 | Đúng thiết kế cho ETL, rủi ro cao nếu lộ ra ứng dụng nên phải audit |

  Cách sửa và kiểm thử CI cho từng đường trong bốn đường ở `docs/GUIDE.md` mục 2.4:
  1. *Connection pool:* chỉ dùng `set_config('app.branch_id', b, true)` (`SET LOCAL`) trong transaction; bật `DISCARD ALL` khi trả kết nối ở pool. **CI test:** mở pool `max_size=1`, chạy query ở chi nhánh A rồi quên đặt `branch` ở query kế tiếp với `analyst` → assert `visible_rows == 0` và `foreign_rows == 0`; kèm lint cấm `SET app.branch_id` không có `LOCAL`.
  2. *View thường:* luôn khai báo `WITH (security_invoker = true)` và không cấp quyền bảng gốc trực tiếp nếu không cần. **CI test:** truy vấn `pg_class` tìm mọi view trên `tx_branch` không có `'security_invoker=true'` trong `reloptions` và chạy thử `SELECT count(*) FILTER (WHERE branch_id <> $b)` dưới role `analyst`.
  3. *Hàm `SECURITY DEFINER`:* đổi sang `SECURITY INVOKER` (mặc định); nếu bắt buộc `DEFINER` thì phải đặt `SET search_path = pg_catalog, public` và kiểm tra `branch_id` tường minh bên trong hàm. **CI test:** kiểm `pg_proc WHERE prosecdef = true` phải rỗng (hoặc nằm trong allowlist đã duyệt) và gọi hàm dưới `analyst` assert `foreign_rows == 0`.
  4. *Role `BYPASSRLS`:* tách riêng tài khoản ETL (`etl_job`) khỏi tài khoản ứng dụng (`analyst NOBYPASSRLS`), tuyệt đối không chạy app bằng superuser. **CI test:** truy vấn `pg_roles WHERE rolbypassrls OR rolsuper` đối chiếu danh sách cho phép, và kiểm tra DSN dịch vụ online không dùng superuser/bypass role.
- **C5.** Trên `results/branch.csv` (dòng 8, 15, 22) và `vlab/txstore.py` (`QD_FULL_SCAN_KB = 100`, tức ngưỡng `~2 560` vector 10 chiều): chi nhánh 1 (`17 605 ≥ 2 560`) dùng `filtered HNSW` (`recall = 0,9967`, `p99 = 4,903` ms), còn chi nhánh 18 (`1 864 < 2 560`) và 95 (`358 < 2 560`) tự chuyển sang `payload-index scan (exact)` (`recall = 1,0`, `p99 = 3,745` và `3,424` ms). Cơ chế `full_scan_threshold` này khớp chính xác luật chọn đường ở C2 (nhỏ thì exact scan, lớn thì filtered ANN). Cơ chế bắt buộc filter `branch_id` cho Qdrant: đặt API Gateway / Vector Proxy nội bộ xác thực JWT và dùng RBAC/JWT claim của Qdrant (hoặc proxy tự động tiêm `must: [branch_id == claim]` vào mọi truy vấn, chặn truy cập mạng trực tiếp tới cổng 6333/6334 bằng mTLS + NetworkPolicy). Cái giá: thêm 1 hop mạng (~1–3 ms p99), phải vận hành gateway HA và vòng đời khoá ký JWT, và thiếu lớp phòng thủ chiều sâu (defense-in-depth) trong nhân CSDL như RLS.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv` dòng 2) và `results/race-*.json` tương ứng: `team=2A202603651`, `engine=qd-int8`, `build=""` (mặc định `m=16,ef_construct=64`), `params=ef=48`, **`qps=3 086,1`**, `p99_ms=11,44`, `recall=0,9358`, `ghosts=0`, `write_ratio=0,996`, `mem_mb=859,7`, `size_mb=1 795,0`, `slo_met=True`, `score=3 086,1` (`1/3` lượt race trong `results/race-attempts.csv`; tệp chi tiết [results/race-2A202603651-qd-int8-20261207-205802.json](file:///d:/Coding/Project/K5-L3L4-Track2-Day21-TruongHoangTung-2A202603651-VectorFeatureMemory/results/race-2A202603651-qd-int8-20261207-205802.json), khớp [submission/race-config.json](file:///d:/Coding/Project/K5-L3L4-Track2-Day21-TruongHoangTung-2A202603651-VectorFeatureMemory/submission/race-config.json)).

`insert_lag_p99_s`: `0,1` (`0,100` s; `p50=0,05` s, `max=0,37` s) · `erasure_lag_p99_s`: `0,082` s (`p50=0,06` s, `max=0,157` s) · `write_ratio`: `0,996` (`2 995/3 000` insert, `239/240` khách / `656` dòng xoá)

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. **Dư địa CPU ở 16 client (Phần A3 & churn):** Ở 16 client chỉ đọc, `pg-hnsw` đã bão hoà `3,94/4` lõi (`2 857,6` QPS, `p99 = 14,00` ms, `results/ramp.csv` dòng 6) và `pg-halfvec` khi tập dượt churn (`ef_search=30`, `results/churn-pg-halfvec-20261207-203955.json`) chạm trần `3,96/4` lõi (`2 788,1` QPS, `p99 = 16,20` ms), trong khi `qd-int8` dưới race chỉ dùng `3,43/4` lõi nên đạt `3 086,1` QPS với `p99 = 11,44` ms (cách trần 25 ms hơn 2×).
2. **Chọn `ef=48` tạo biên đệm recall an toàn (Phần B1–B2):** Trên `results/sweep.csv` (dòng 25–26, `results/pareto.png`), `qd-int8` `ef=32` đạt `recall = 0,9013` (quá sát ngưỡng `0,90`, dễ trượt khi dữ liệu biến động) còn `ef=64` đạt `0,9506`; chọn `ef=48` giữ `recall_after_churn = 0,9358` (khớp lượt tập dượt `0,9368`, `results/churn-qd-int8-20261207-204145.json`), bỏ xa `qd-binary` bị trần `0,6527` (dòng 33) và vượt `pg-vchordrq` (`2 484,6` QPS tại `0,9048`, dòng 14).
3. **Nén INT8 trong RAM kết hợp rescore và build nhanh (Phần B1):** `qd-int8` ghim bảng lượng tử hoá 8-bit trong RAM (`mem_mb = 660,3` MB ở sweep dòng 25, `859,7` MB sau race) kèm `rescore=1, oversampling=2.0`, vừa build nhanh gấp ~8× `pg-hnsw` (`7,0` s vs `57,2` s, dòng 25 vs 3) vừa giữ đường cong recall–QPS phẳng ở vùng `0,93–0,98`.
4. **Độ tươi ghi/xoá tức thời chống độ trôi gian lận (Phần B3d & churn):** `qd-int8` đạt `insert_lag_p99_s = 0,100` s (20× dưới ngưỡng 2 s), `erasure_lag_p99_s = 0,082` s, `0` ghost và auto-optimizer chỉ mất `0,27` s (`results/churn-qd-int8-20261207-204145.json`), nhanh hơn hẳn `pg-halfvec` (`0,442` s / `0,411` s và `656` dead rows cần `VACUUM 37,12` s), giúp cập nhật ngay thủ đoạn mới khi tỉ lệ gian lận trôi mạnh theo tuần như PaySim (B3d).
5. **Hiệu năng lọc theo chi nhánh nhất quán (Phần C2 & C5):** Trên `results/branch.csv` (dòng 8, 15, 22), Qdrant đạt `fill = 1,0` và `0` dòng lạ trên cả ba chi nhánh, tự chuyển exact (`recall = 1,0, p99 = 3,745` ms) ở chi nhánh 1% nơi `rls-iterative` tốn `15,661` ms (dòng 14).

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn: **pgvector (`pg-halfvec`) trong PostgreSQL sẵn có** cho giai đoạn đầu (chỉ tách Qdrant khi vượt RAM một cụm Postgres, >50–100 triệu dòng).

1. **Số đo:** Dưới 16 client + ghi/xoá (`ef_search=30`, `results/churn-pg-halfvec-20261207-203955.json`), `pg-halfvec` đạt `p99 = 16,20` ms (≤ 25 ms), `2 788,1` QPS, `recall = 0,9343` (≥ 0,90; ở sweep `ef_search=20` đạt `3 847,6` QPS, `recall = 0,9025`, giảm 50% index còn `185,6` MB, `results/sweep.csv` dòng 19). Trên PaySim (`results/fraud.csv` dòng 6, 11), HNSW `m=16, ef_search=40` đạt `catch@1% = 0,8767–0,8893` (exact `0,8915`). Ở chi nhánh 1% (`results/branch.csv` dòng 14, 12), `rls-iterative` đạt `fill = 1,0, recall = 0,936, p99 = 15,661` ms (btree chi nhánh ≤ 1,5% đạt `recall = 1,0, p99 = 3,272` ms). So với `qd-int8` (`3 086,1` QPS, `p99 = 11,44` ms, `results/leaderboard.csv` dòng 2), chênh 10,7% QPS chưa bù chi phí vận hành hệ thống thứ hai.
2. **Cô lập chi nhánh:** Dùng RLS (`ENABLE` + `FORCE ROW LEVEL SECURITY`, fail-closed theo `app.branch_id`, `SET LOCAL ROLE analyst NOBYPASSRLS`) + `hnsw.iterative_scan` / định tuyến btree chi nhánh nhỏ; đã kiểm thử 8 kịch bản (`results/leak-20261207-201529.json`) phủ 4 đường lách (pool session, view owner, `SECURITY DEFINER`, `BYPASSRLS`) và khoá bằng CI (Mục C4). Rủi ro còn lại: gán sai `branch_id` từ tầng auth ứng dụng, kênh phụ thời gian/hàm không `LEAKPROOF`, và lạm dụng DBA/`etl_job`.
3. **Dữ liệu nhạy cảm và quyền xoá:** Áp dụng **Luật 91/2025/QH15** và **NĐ 356/2025/NĐ-CP** (hiệu lực 01/01/2026; **NĐ 13/2023/NĐ-CP đã hết hiệu lực** theo Điều 42 NĐ 356). Lịch sử giao dịch/thẻ là **dữ liệu nhạy cảm** (NĐ 356 Điều 4.1.k, 4.2); vector gắn `customer_id` chưa khử nhận dạng (Luật 91 Điều 2.1; mã hoá vẫn là dữ liệu cá nhân theo Điều 12.1), phải ghi log, quản trị AI/MFA và báo lộ trong **72 giờ** (Luật 91 Điều 23.1, 27.1, 30; NĐ 356 Điều 8, 9). Quyền xoá theo Luật 91 Điều 4.1.d, 14.1; thời hạn theo NĐ 356 Điều 5.4: phản hồi **02 ngày làm việc**, xoá trong **20 ngày** (30 ngày qua bên thứ ba; gia hạn 1 lần ≤ 20 ngày). Xoá theo `customer_id` qua lineage đạt `erasure_lag_p99_s = 0,411` s (`0` ghost; `qd-int8` `0,082` s) → nút thắt nằm ở **quy trình**, không ở DB. `DELETE` + `VACUUM` (`37,12` s) chưa ghi đè đĩa/WAL/backup theo chuẩn xoá an toàn (Luật 91 Điều 14.3) → cần mã hoá TDE/đĩa + huỷ khoá và hết hạn backup/WAL. Khi giữ hồ sơ theo ngoại lệ phòng chống tội phạm/luật chuyên ngành (Luật 91 Điều 14.2, 19.1.b), phải thông báo chủ thể (Điều 14.5), xoá vector khỏi bộ nhớ tra cứu và cách ly dữ liệu gốc.
4. **Vận hành theo TT 09/2020** *(hiệu lực từ 01/01/2021; Điều 25 đã bãi bỏ bởi TT 50/2024/TT-NHNN)*: Hệ thống 24/7 tối thiểu **Cấp độ 3** (Điều 5.4.c; **Cấp độ 4** nếu ≥ 10 triệu khách hàng theo 5.5.b; cấp cao nhất tại 5.7). Vector là "thông tin cá nhân" (Điều 4.3) xếp "thông tin bí mật" nội bộ (4.4) → mã hoá lưu/truyền (Điều 8.3) và DLP (8.4). Đáp ứng tách prod/dev-test, kiểm soát 2 người (Điều 20.3–4); backup tự động **24 giờ**, lưu ngoài trụ sở ngày làm việc kế tiếp, thử khôi phục **1 lần/năm** (Điều 22), DR **≤ 4 giờ** (Điều 49–52); log **3 tháng trực tuyến / 1 năm sao lưu**, đồng bộ giờ, admin không sửa/xoá log (Điều 26); tài khoản dịch vụ gắn cá nhân chịu trách nhiệm, admin/`BYPASSRLS` qua máy trung gian giới hạn giờ, phân quyền tối thiểu (Điều 28, 30); kiểm thử an toàn định kỳ (Điều 37, 41, 42). Thêm Qdrant phải nhân đôi backup, log, PAM, DR ≤ 4h, kiểm định và gateway ép filter.
5. **Rollback:** Tắt kNN qua feature flag (fallback rule engine) và đổi index bằng dual-index / `CONCURRENTLY` (Điều 41); quay lại **< 1–5 phút**.
6. **Giới hạn của bằng chứng:** PaySim mô phỏng; Cohere 100K là proxy Wikipedia 768 chiều; closed loop đánh giá thấp đuôi p99 (coordinated omission, chung host); 100K gọn trong RAM (khác quy mô trăm triệu dòng cần sharding/DiskANN) và Phần D chưa có concept drift.

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: Đã sử dụng trợ lý AI (**Antigravity / Gemini**) để giải thích cơ chế index (HNSW, RaBitQ, halfvec, INT8) và RLS, gỡ lỗi kết nối `psycopg` IPv6 trên Windows (`PGHOSTADDR=127.0.0.1`, `PYTHONUTF8=1`), rà soát điều khoản trong `docs/LEGAL_NOTES.md` và biên tập văn phong báo cáo. Toàn bộ lệnh thực nghiệm (`lab.py`) được tự chạy trực tiếp trên máy cá nhân; mọi con số, bảng biểu và tên tệp trong báo cáo được đối chiếu từng dòng với `results/*.csv`, `results/*.json`, `data/paysim/paysim-stats.json`, và kiểm tra tính toàn vẹn/hình thức qua `python -m labkit`.
