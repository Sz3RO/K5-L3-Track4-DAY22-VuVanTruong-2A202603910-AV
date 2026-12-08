# Báo cáo Day 22 · Nhánh AV · Vũ Văn Trường · 2A202603910

Môi trường: Python 3.13.18, numpy 2.5.5, máy AMD Ryzen 7 5800H (Linux, 1 luồng). Lệnh đã chạy: `python run_all.py all`, `python run_all.py select`. Thêm: `python run_all.py pipeline --seed 0 --setting easy` để kiểm tra mốc tham khảo.

Giữ tám tiêu đề đánh số từ 1 đến 8 khi điền mẫu báo cáo.

## 1. Giai đoạn gây nhiều lỗi nhất

Bảng FN theo giai đoạn và FP theo loại, seed 0–4 (từ `results.json["failures"]`):

| Mức | FN ground | FN cluster | FN size_filter | FN box_or_merge | FP near_object | FP clutter |
|---|---|---|---|---|---|---|
| easy | 0 | 2 | 0 | 40 | 105 | 2706 |
| hard | 0 | 4 | 20 | 126 | 211 | 4348 |

Nhận xét (vì sao precision thấp dù recall cao): Với FN, giai đoạn gây lỗi nhiều nhất là **box_or_merge**: easy 40/42 FN, hard 126/150 FN. Nghĩa là vật vẫn còn điểm và vẫn thành cụm, nhưng hộp L-shape lệch tâm quá ngưỡng 2 m, hoặc vật bị gộp với vật bên cạnh (hard có nhiều xe hơn: 10 xe chạy, 8 xe đỗ). RANSAC không làm mất vật nào (FN ground = 0) vì mặt đường tổng hợp phẳng. Ở mức hard, nhiễu 6 cm làm thêm 20 FN size_filter vì hộp bị phình hoặc méo ra ngoài giới hạn kích thước.

Precision thấp (khoảng 0,07 ở cấu hình mặc định, `faults` none: P = 0,0695, R = 0,8333) vì FP gần như toàn bộ là **clutter**: 2706/2811 ở easy, 4348/4559 ở hard. Pipeline cổ điển coi mọi cụm điểm cao hơn mặt đường và có kích thước hợp lệ là một vật, nên cột (120–200 cột mỗi cảnh), tường và cây đều sinh ra hộp, trong khi nhãn chỉ có ô tô. Recall vẫn cao vì xe có nhiều điểm và nổi rõ khỏi mặt đường. Pipeline không có bước phân loại nào để loại bỏ những hộp không phải xe.

## 2. Ngưỡng mặt đường và khoảng cách gom cụm

Dẫn từ `results.json["sweep"]["mean_over_seeds"]` (trung bình seed 0–4):

- easy, grid, cell 0,2 m, ground 0,15 m: P 0,0462, R 0,8748, mean IoU 0,4130
- easy, grid, cell 0,5 m, ground 0,15 m: P 0,0851, R 0,7604, mean IoU 0,8253
- easy, grid, cell 0,3 m, ground 0,08 / 0,15 / 0,30 m: R 0,8303 / 0,8303 / 0,8346, mean IoU 0,6284 / 0,6284 / 0,6256
- hard, grid, cell 0,2 → 0,5 m (ground 0,15): R 0,7943 → 0,5721, mean IoU 0,3320 → 0,6892
- hard, dbscan, eps 0,3 → 0,8 m (ground 0,15): R 0,7886 → 0,5833, mean IoU 0,3135 → 0,6787

Tham số nào quan trọng hơn, và khoảng cách gom cụm nhỏ / lớn gây lỗi gì: **Khoảng cách gom cụm quan trọng hơn nhiều.** Đổi ngưỡng mặt đường từ 0,08 lên 0,30 m chỉ làm recall và IoU thay đổi khoảng 0,005. Lý do: `ground_dist` chỉ là ngưỡng inlier của RANSAC khi khớp mặt phẳng, còn ngưỡng lọc điểm vật là `h_min = 0,25 m` cố định. Mặt đường tổng hợp phẳng nên ngưỡng nào cũng tìm ra cùng một mặt phẳng (d ≈ 1,8 m). Ngược lại, đổi khoảng cách gom cụm từ 0,2 lên 0,5 m làm mean IoU tăng gấp đôi và recall đổi 0,11–0,22.

- **Khoảng cách nhỏ** (cell 0,2 m, eps 0,3 m) làm một xe bị **tách thành nhiều mảnh**, nhất là ở xa, nơi điểm LiDAR thưa. Mỗi mảnh cho một hộp nhỏ lệch tâm, nên IoU thấp (khoảng 0,41) và sinh nhiều hộp thừa (precision khoảng 0,046, có FP near_object). Recall vẫn cao vì luôn có một mảnh nằm trong bán kính 2 m quanh tâm xe.
- **Khoảng cách lớn** (cell 0,5 m, eps 0,8 m) **gộp các vật gần nhau**: xe đỗ sát nhau, hoặc xe với cột bên cạnh, thành một cụm. Hộp gộp bị loại vì kích thước hoặc lệch tâm, gây FN box_or_merge. Vì vậy recall giảm mạnh ở hard (cảnh đông xe): 0,79 xuống 0,57. Những xe còn được phát hiện thì có hộp gần đúng nên IoU cao (khoảng 0,69–0,83).

## 3. Grid và DBSCAN

So ở cùng khoảng cách 0,5 m, ground 0,15 m, easy, trung bình seed 0–4 (`sweep.mean_over_seeds`), cùng độ trễ p50 của cấu hình mặc định (`results.json["latency"]`, easy):

| Thuật toán | Khoảng cách (m) | P | R | mean IoU | ms/frame |
|---|---|---|---|---|---|
| grid | 0,5 | 0,0851 | 0,7604 | 0,8253 | 21,5 |
| dbscan | 0,5 | 0,0753 | 0,8229 | 0,6737 | 57,0 |

(ms/frame lấy từ sweep cho đúng cấu hình 0,5 m. Riêng độ trễ của cấu hình mặc định, `latency` easy p50: grid cell 0,3 là 30,8 ms, DBSCAN eps 0,5 là 60,4 ms.)

Nhận xét: **Grid nhanh hơn khoảng 2–2,7 lần** (21,5 so với 57,0 ms/frame). Grid chỉ băm điểm vào ô và union-find trên các ô bị chiếm, nên chi phí xấp xỉ O(n). DBSCAN phải truy vấn láng giềng bán kính eps cho từng điểm bằng KD-tree, rồi loang BFS. Với cùng giá trị 0,5 m thì hai thuật toán không tương đương: grid cell 0,5 kèm reach 1 nối được các điểm cách nhau tới khoảng 1 m, nên gộp mạnh hơn (IoU cao hơn, recall thấp hơn). DBSCAN eps 0,5 thì gần với grid cell 0,3 hơn (easy: R 0,8229 so với 0,8303, IoU 0,6737 so với 0,6284). Ở mức chất lượng gần nhau, DBSCAN chậm hơn khoảng 3 lần, ví dụ hard: DBSCAN eps 0,8 cho R 0,5833, IoU 0,6787, 94,7 ms, còn grid 0,5 cho R 0,5721, IoU 0,6892, 31,4 ms. DBSCAN có lợi thế loại được điểm nhiễu lẻ (noise, `min_pts`), nhưng trên dữ liệu này lợi thế đó không bù được chi phí thời gian. Trên CPU, grid là lựa chọn hợp lý hơn.

## 4. L-shape và hộp thẳng trục (AABB)

| Mức | mean IoU L-shape | mean IoU AABB |
|---|---|---|
| easy | 0,6298 | 0,6077 |
| hard | 0,4849 | 0,4859 |

Khi nào L-shape không giúp: L-shape chỉ có lợi khi cụm thể hiện rõ **hai cạnh vuông góc** của xe và xe quay lệch trục. Khi đó AABB phình to theo cả hai phương còn L-shape bám đúng hướng. Ở easy, lợi thế chỉ là +0,022 vì nhiều xe đi dọc đường (yaw ≈ 0, AABB đã đúng). Ở hard, L-shape không giúp gì (0,4849 so với 0,4859), vì: (1) nhiễu 6 cm làm tiêu chí closeness chọn sai góc; (2) xe xa hoặc bị che chỉ thấy một cạnh, hoặc cụm quá thưa, nên góc tìm được là ngẫu nhiên; (3) khi cụm bị gộp hoặc tách sai (lỗi chính ở Q1), hình dạng hộp nào cũng sai, nên cách khớp hộp không còn quan trọng. Bằng chứng: ở hard, L-shape có 360 TP và AABB có 361 TP, mIoU chênh 0,001, tức không khác biệt có ý nghĩa. Ở Q5, nhiễu 20 cm làm mean IoU giảm từ 0,630 xuống 0,361, cho thấy nhiễu điểm làm hỏng việc khớp hộp rất mạnh.

## 5. Lỗi cảm biến

Recall theo loại lỗi trên dữ liệu tổng hợp (`results.json["faults"]`, seed 0–4, easy, cấu hình mặc định, cùng tập nhãn): không lỗi 0,8333; nhiễu 5 cm 0,8254, 10 cm 0,7897, 20 cm 0,6389; rơi 25% điểm 0,8294, 50% 0,7381, 75% 0,4246; mất cung 90° 0,6071.

Lỗi nào làm recall giảm mạnh nhất, vì sao: **Rơi 75% điểm** làm recall giảm mạnh nhất (giảm 0,4087, từ 0,8333 xuống 0,4246). Grid cố định cell 0,3 m và yêu cầu `min_pts = 8`. Khi mất 3/4 số điểm, xe ở xa còn quá ít điểm nên không đủ thành cụm, hoặc bị đứt thành mảnh nhỏ, và hộp từ các mảnh đó bị bộ lọc kích thước loại (`min_hgt` 0,8 m, `min_len` 0,3 m). Mean IoU cũng giảm từ 0,630 xuống 0,295. Mất cung 90° đứng thứ hai (giảm 0,2262) vì mọi xe trong cung đó biến mất hoàn toàn, nhưng IoU của các xe còn lại gần như giữ nguyên (0,604). Nhiễu 20 cm (giảm 0,1944) làm cụm loang và hộp méo. Rơi 25% điểm gần như vô hại (giảm 0,004) vì xe gần vẫn dư điểm.

Không làm bonus dữ liệu thật.

## 6. Đề xuất cấu hình và rủi ro còn lại

- Tiêu chí chọn (chỉ dùng seed 0–2): F1 cao nhất trên seed dev 0–2, F1 tính từ precision và recall trung bình, theo `python run_all.py select`. Không dùng số của seed 3–4 để chọn.
- Cấu hình chọn: easy: DBSCAN eps 0,8 m, ground_dist 0,3 m (dev F1 0,150, R 0,774); hard: grid cell 0,5 m, ground_dist 0,15 m (dev F1 0,147, R 0,620).
- Số đo held-out seed 3–4 (P / R / F1 / mean IoU): easy 0,0935 / 0,8154 / 0,1678 / 0,8195; hard 0,0713 / 0,5000 / 0,1249 / 0,6805.
- Một rủi ro còn lại khi đưa lên xe thật: F1 bị precision kéo xuống nên tiêu chí F1 ưu tiên khoảng cách gom cụm lớn. Kết quả là ở hard, recall held-out chỉ còn **0,50**, tức một nửa số xe bị bỏ sót, vì xe đứng sát nhau bị gộp. Với xe tự hành, bỏ sót một xe nguy hiểm hơn nhiều so với một hộp thừa trên cột. Trên xe thật nên chọn theo recall có ràng buộc (ví dụ R ≥ 0,8 rồi mới tối đa IoU), và giải quyết FP clutter bằng một bước khác (phân loại hoặc hợp nhất với camera như Q8). Ngoài ra, mặt đường thật có dốc và cong, không phẳng như dữ liệu tổng hợp, nên RANSAC một mặt phẳng có thể xoá phần thấp của xe (FN ground) hoặc để lại mặt đường thành cụm rác. Kết luận "ngưỡng mặt đường không quan trọng" ở Q2 chỉ đúng với dữ liệu phẳng.

## 7. Lệch ngoại tham số camera

Tính độ lệch khi yaw 2° ở khoảng cách 30 m. Đối chiếu hai cấu hình easy (0,1 m, 2°) và (0,2 m, 5°) trong `results/extrinsic.csv`. Với mỗi cấu hình, ghi lệch pixel trung vị, IoU 2D, recall và precision sau hợp nhất.

- Kết quả tính tay (m): 30 · tan 2° = 30 · 0,0349 ≈ 1,05 (với 5° thì 30 · tan 5° = 30 · 0,0875 ≈ 2,62 m)
- Số đo thực nghiệm: easy (0,1 m, 2°): lệch pixel trung vị 39,87 px, IoU 2D 0,4392, recall sau hợp nhất 0,5285, precision sau hợp nhất 0,7831; easy (0,2 m, 5°): lệch 97,08 px, IoU 2D 0,1650, recall 0,2683, precision 0,4177. Mốc không lệch: IoU 1,0, recall 0,7805, precision 0,9231.

Vì sao tịnh tiến 0,1–0,2 m ít hại hơn quay 2–5°: Lệch pixel do **tịnh tiến** bằng khoảng f·dt/Z, tức giảm theo khoảng cách. Trong CSV, chỉ dt 0,1 m (yaw 0) lệch 4,84 px (6,83 px ở dưới 20 m, 3,14 px ở từ 20 m trở lên), IoU vẫn 0,91, recall giữ nguyên 0,7805. Lệch do **quay** bằng khoảng f·tan(Δyaw), **không phụ thuộc khoảng cách**. Với fx = 1000 px: 1000·tan 2° ≈ 34,92 px, khớp CSV khi chỉ có yaw 2° (34,99 px, gần 34,98 px, xa 34,99 px); 1000·tan 5° ≈ 87,49 px, khớp CSV 87,47 px. Tức là quay 2° tương đương với tịnh tiến hàng chục cm ở khoảng cách 10 m. Trên mặt đất, sai số do quay còn tăng tuyến tính theo khoảng cách (≈ 1,05 m ở 30 m như phép tính tay), đủ để hộp LiDAR chiếu lên ảnh không còn chồng với hộp camera. Vì vậy IoU 2D tụt xuống dưới ngưỡng 0,3, bước hợp nhất bỏ nhầm xe thật và recall giảm (0,78 xuống 0,53 rồi 0,27).

## 8. Hợp nhất camera và LiDAR

Từ `results/fusion.csv` (phạm vi trong tầm nhìn camera): easy: precision trước/sau 0,0874 → 0,9231, recall trước/sau 0,8455 → 0,7805 (TP 104 → 96, FP 1086 → 8); hard: precision 0,0959 → 0,9167, recall 0,7391 → 0,6087. Trên toàn bộ 360° (scope all), precision chỉ tăng 0,0695 → 0,1044 ở easy, vì phần lớn hộp nằm ngoài tầm nhìn camera nên không được kiểm. Camera ở đây là camera giả lập từ nhãn thật (lạc quan): hộp camera được sinh từ **chính nhãn thật**, cộng nhiễu 4 px và bỏ sót 10%, và **không có phát hiện sai nào**. Vì vậy mọi hộp LiDAR trên cột hay tường đều không tìm được hộp camera để khớp và bị loại, nên precision gần 0,92. Camera thật (YOLO...) cũng có FP và nhầm lớp, và sẽ "xác nhận" một số hộp clutter, nên precision thật sẽ thấp hơn. Recall giảm vì xe bị camera bỏ sót (10%) hoặc có IoU 2D dưới 0,3 thì bị xoá. Với camera thật, khi trời tối, chói hoặc bị che, recall sẽ giảm nhiều hơn. Hợp nhất muộn kiểu này chỉ là bộ lọc, chất lượng của nó phụ thuộc vào cảm biến yếu hơn, và còn phụ thuộc hiệu chuẩn ngoại tham số (Q7).

Độ trễ (`results.json["latency"]`, p50 / p95 ms, 30 khung, máy Ryzen 7 5800H): easy grid 30,77 / 36,05; easy DBSCAN 60,43 / 70,40; hard grid 43,02 / 48,27; hard DBSCAN 83,96 / 96,99. DBSCAN chậm khoảng gấp đôi grid. Với LiDAR 10 Hz (ngân sách 100 ms), grid còn dư nhiều, còn DBSCAN ở hard có p95 gần chạm ngân sách.

## Bonus (nếu làm)

Không làm bonus.

## Ghi nhận hỗ trợ

Dùng trợ lý AI (Claude Code) để: đọc hiểu đề và quy định, gợi ý cách cài đặt các TODO theo docstring, vector hoá `fit_lshape` và `ransac_ground` cho nhanh hơn (độ trễ ban đầu khoảng 210 ms/khung, sau còn khoảng 31 ms), và soạn khung câu trả lời từ số trong `results.json` và `results/*.csv`. Tôi đã đọc lại code, chạy test, chạy thí nghiệm và kiểm tra các số trong báo cáo khớp với tệp kết quả.
