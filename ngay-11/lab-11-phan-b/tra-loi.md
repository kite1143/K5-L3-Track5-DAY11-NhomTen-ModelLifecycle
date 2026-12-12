# Tờ trả lời Lab 11 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/phan-b-*.md`, giữ đúng số chữ số thập phân trong file.

## 0 · Đăng ký trước (điền và commit TRƯỚC khi chạy `scripts/kiem_dinh.py`)

| Câu | H0 | H1 | α | Một phía hay hai phía |
|---|---|---|---|---|
| PSI tháng t | Phân phối đặc trưng đầu vào tháng t giống tập huấn luyện (không trôi, PSI chỉ do nhiễu lấy mẫu) | Ít nhất một đặc trưng tháng t trôi khỏi tập huấn luyện (PSI lớn hơn phân phối không) | 0.05 | Một phía (phía phải) |
| Đặc trưng × tháng | Phân phối đặc trưng ở ô (đặc trưng, tháng) giống tập tham chiếu (không trôi) | Phân phối đặc trưng ở ô đó khác tập tham chiếu (thống kê χ² lớn) | 0.05 | Một phía (phía phải) |
| Tỷ lệ duyệt theo thời gian | Tỷ lệ đề xuất duyệt ổn định quanh mức nền kiểm định, không có điểm dịch chuyển | Tỷ lệ đề xuất duyệt dịch chuyển tăng hoặc giảm so với mức nền | 0.05 | Hai phía |
| DI giới tính tháng t | Tỷ lệ đề xuất duyệt của nữ không thấp hơn nam (DI ≥ 0.80, không có tác động bất lợi) | Tỷ lệ đề xuất duyệt của nữ thấp hơn mức ngưỡng công bằng (DI < 0.80) | 0.05 | Hai phía (KTC 95%) |

## 1 · PSI dưới H0

- Phân vị 99 của PSI lớn nhất dưới H0: `0.019` (trung vị `0.007`, phân vị 95 `0.014`, lớn nhất `0.029`).
- Các tháng bác bỏ H0 ở α đã đăng ký: `T3`, `T4`, `T5`, `T6` (cả 4 tháng đều có `p = 0.0005 < 0.05`; T1 `p = 0.1059` và T2 `p = 0.3018` không bác bỏ H0).
- Ở n = 800, ngưỡng 0,10 khắt khe hay lỏng so với phân phối không, vì sao: Ngưỡng `0.10` rất **lỏng** so với phân phối không ở `n = 800`, vì nó gấp hơn 5 lần phân vị 99 (`0.019`) và gấp hơn 3 lần giá trị lớn nhất trong 2.000 mẫu bootstrap (`0.029`); quy tắc kinh nghiệm 0,10 không gắn với cỡ mẫu hay mức ý nghĩa thống kê, nên có thể bỏ lọt trôi thật ở mức vừa.
- (Không chấm điểm) Ngưỡng χ² hệ số 1/N có khớp p99 bootstrap không? Vì sao hệ số là 1/N chứ không phải 1/M + 1/N: Khớp hoàn toàn ở cả 4 đặc trưng (`0.017`, `0.014`, `0.017`, `0.012`). Hệ số là `1/N` vì bootstrap giữ cố định tập gốc (M = 977) và chỉ lấy mẫu lại tập tháng (N = 800); công thức `1/M + 1/N` chỉ dùng khi cả hai tập đều là mẫu ngẫu nhiên độc lập.
- T4 và T6 đều có p bootstrap nhỏ nhất có thể, vậy hai tháng nghiêm trọng như nhau không, vì sao: Không nghiêm trọng như nhau. `p = 0.0005` chỉ là giới hạn dưới của 2.000 lần bootstrap (`1 / 2001`), chỉ nói cả hai đều rất khó là nhiễu, không đo độ lớn. Về độ lớn PSI đầu vào, T4 là `1.286` (trôi cực mạnh ở điểm bài kiểm tra), gấp hơn 7 lần T6 (`0.173`, trôi vừa ở số năm kinh nghiệm); còn sự cố nghiêm trọng thực sự của T6 là đổi ngưỡng không duyệt chứ không phải PSI đầu vào.

## 2 · Đa kiểm định

- Số báo động chưa hiệu chỉnh / Bonferroni / BH: `6` / `5` / `5` (trên tổng số `24` ô).
- Ô bị loại sau hiệu chỉnh: `T5 · Loại xe` (`χ² = 7.0`, `p = 3.06e-02`).
- Vì sao ô đó nhiều khả năng là báo động sai: Khi thực hiện `m = 24` phép kiểm độc lập ở `α = 0.05`, ngay cả khi tất cả H0 đều đúng thì kỳ vọng vẫn có `α · m = 1.2` báo động sai và xác suất có ít nhất một báo động sai lên tới `0.71`. Ô `T5 · Loại xe` có `p = 0.0306` chỉ vừa thấp hơn `0.05`, lớn hơn rất nhiều ngưỡng Bonferroni (`0.00208`), không qua cả BH, có PSI rất nhỏ (`0.02`) và không nối được với thay đổi nào trong `nhat-ky-thay-doi.csv`.

## 3 · CUSUM

- Điểm bắt đầu ước lượng của thay đổi ở T4 (mã quyết định): `Q02406` (báo động phía tăng tại `Q02421`), nối với `TD-03` đổi bộ đề.
- Điểm bắt đầu ước lượng của thay đổi ở T6 (mã quyết định): `Q04107` (báo động phía giảm tại `Q04116`). Cột `nguong` cho thấy ngưỡng `0.58` áp dụng cho cả tháng 6, nên đây là ước lượng muộn hơn đầu tháng.
- Báo động không nối được với thay đổi nào trong nhật ký: Báo động phía giảm tại `Q01503` (T2, điểm bắt đầu ước lượng `Q01494`): nhật ký không có thay đổi nào ở T2 và ngưỡng vẫn `0.50`.
- Giải thích bằng ARL0: Với `k = 0.5`, `h = 5`, khi quá trình ổn định trung bình khoảng `465` quan sát có một báo động sai ở mỗi phía. Chuỗi `4800` quyết định vì thế có thể có khoảng 10 báo động sai mỗi phía, nên một báo động đơn lẻ không nối được với thay đổi nào nhiều khả năng là nhiễu (công thức này giả định quan sát độc lập và mốc nền đúng).

## 4 · Lực kiểm định của DI

- Các tháng có KTC 95% không chứa 0,80: `T4` (`0.99`, KTC `[0.91, 1.00]`, nằm trên `0.80`) và `T6` (`0.62`, KTC `[0.50, 0.75]`, nằm dưới `0.80`).
- Số ứng viên nữ cần để phát hiện DI = 0,80: `362` (một phía, `α = 0.05`, lực `0.80`), tương đương khoảng `4` tháng gộp với khoảng 100 nữ mỗi tháng.
- Nhóm đề xuất giám sát DI thế nào cho Ủy ban: Mỗi tháng báo DI kèm số nữ và KTC 95%, thêm DI gộp trượt `4` tháng; xử lý ngay khi cận trên KTC dưới `0.80`, điều tra khi DI điểm dưới ngưỡng cảnh báo `0.85`, và không coi KTC chứa `0.80` là đạt. Vẫn giữ ngưỡng đã đăng ký trong `nguong.csv`.

## 5 · Monitoring theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 1, 3, 5, 6, 8, 10
- Lý do, mỗi đoạn một câu: [1] Gộp sáu tháng làm loãng trôi theo tháng (T4 có PSI `1.286` nhưng gộp chỉ còn `0.08`). [3] 240 phép kiểm ở α = 0.05 kỳ vọng khoảng 12 báo động sai nếu không có trôi, nên 2 báo động không đủ để huấn luyện lại. [5] Chênh DI `0.91` và `0.99` nằm trong nhiễu (KTC hai tháng chồng nhau) và không có bằng chứng bản cập nhật gây ra, lại không đi qua cổng thay đổi. [6] Đặt ngưỡng sau khi xem số để chỉ một tháng vượt là HARKing. [8] Đầu vào không trôi không chứng minh độ chính xác giữ nguyên: trôi khái niệm hay đổi ngưỡng không hiện trên PSI. [10] `p = 0.03` trong nhiều phép kiểm không qua được Bonferroni hay BH, và p-value không đo độ lớn nên không đủ để dừng mô hình.

## 6 · Bài đọc Epic (không chấm điểm)

- Bảng 2×2 (TP, FP, FN, TN): `TP = 843`, `FP = 6128`, `FN = 1709`, `TN = 29775` (tổng `38455` lượt nhập viện).
- Độ nhạy / PPV / độ đặc hiệu / số cảnh báo cho một ca thật: Độ nhạy `33.0%` (`0.330`) / PPV `12.1%` (`0.121`) / độ đặc hiệu `82.9%` (`0.829`) / `8.27` cảnh báo cho một ca thật.
- Vì sao nhãn khởi phát theo can thiệp làm AUC phát triển cao hơn: Rò rỉ nhãn (label leakage) qua hành động của bác sĩ — mô hình học dấu hiệu bác sĩ đã nghi ngờ và bắt đầu can thiệp/xét nghiệm chứ không dự báo sớm trước khi bác sĩ nhận ra.
- Một lý do AUC theo khung giờ bị lệch: Bệnh nhân nằm viện lâu tạo ra rất nhiều khung giờ âm tính dễ đoán, làm phồng tỷ lệ đúng âm tính và đẩy AUC theo khung giờ cao giả tạo so với đánh giá theo từng lượt nhập viện.
- Giai đoạn COVID hiện ra ở kiểm định nào: Hiện rõ ở kiểm định **CUSUM** trên tỷ lệ cảnh báo theo thời gian (và kiểm định tỷ lệ đầu ra), vì số cảnh báo tăng 43% trong khi số bệnh nhân giảm 35%.

## 7 · Epic và COVID (không chấm điểm)

- KTC 95% hiệu tỷ lệ tuần +21 so với −21: Tỷ lệ tuần −21 là `0.0938` (`953/10159`), tuần +21 là `0.2055` (`1363/6634`), hiệu `+0.1117`, KTC 95% `[0.1005, 0.1229]` (không chứa `0`).
- Tuần CUSUM báo động: Báo động tăng mạnh ngay sau tuần có ca COVID đầu tiên (`ngay_so_voi_ca_covid_dau > 0`), khớp với thời điểm Michigan Medicine tạm dừng cảnh báo vào tháng 4/2020.
- Bệnh-nhân-ngày không độc lập làm p-value thật lớn hơn hay nhỏ hơn: P-value thật **lớn hơn** con số tính theo giả định độc lập, vì các ngày của cùng một bệnh nhân tương quan dương làm cỡ mẫu hiệu dụng nhỏ hơn và sai số chuẩn thật lớn hơn.
- Trôi đầu vào hay trôi khái niệm, kết luận được gì khi chưa có nhãn: Chủ yếu là trôi dân số/đầu vào (ca COVID nặng hơn, ít ca nhẹ nhập viện) kèm khả năng trôi khái niệm; khi chưa có nhãn sepsis chỉ kết luận được mô hình đang cảnh báo quá tải bất thường cần rà soát/tạm dừng, chưa khẳng định được độ chính xác thật giảm bao nhiêu.

## 8 · Suy luận ngược EEOC (không chấm điểm)

- Quy tắc 4/5 là sàng lọc hay kiểm định: Là phép **sàng lọc** (screening rule), không phải kiểm định thống kê; bài 4 cho thấy với cỡ mẫu nhỏ (~100 nữ/tháng), KTC 95% của DI rất rộng nên chỉ số điểm dưới 0.80 chưa đủ kết luận nếu không kèm KTC.
- Rủi ro còn lại nếu bỏ báo cáo DI: Trách nhiệm pháp lý về disparate impact theo Title VII và án lệ vẫn còn nguyên, cùng nghĩa vụ kiểm toán/giám sát của NYC Local Law 144 và EU AI Act (Phụ lục III).
- Câu gửi Ủy ban: Nhóm giữ DI = `0.80` làm ngưỡng sàng lọc nội bộ đi kèm KTC 95% bootstrap (gộp nhiều tháng khi cỡ mẫu nhỏ) để quản trị rủi ro pháp lý Title VII, EU AI Act và uy tín tuyển dụng, không phụ thuộc vào việc quy tắc 4/5 còn trong hướng dẫn liên bang hay không.
