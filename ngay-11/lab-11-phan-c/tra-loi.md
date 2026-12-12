# Tờ trả lời Lab 11 · Phần C (thưởng, tối đa +10)

> Thay mỗi `…`. Giữ nguyên chữ trước dấu `:`. Số lấy từ `ket-qua/phan-c-*.md`, giữ đúng 3 chữ số thập phân.

## 1 · CBPE

- Tháng CBPE ước lượng lệch nhất: `T4` (chênh `+0.214`).
- Độ chính xác ước lượng và thật của tháng đó: Ước lượng (CBPE) `0.780`, độ chính xác thật `0.566`.
- Giả định CBPE bị vi phạm và thay đổi nào trong nhật ký gây ra: Vi phạm giả định **không có trôi khái niệm** (quan hệ giữa điểm số và nhãn thật đã đổi) và dữ liệu mới rơi ra vùng lệch thang điểm, do thay đổi `TD-03` (đổi sang bộ đề B dễ hơn làm điểm tăng nhưng năng lực thật không đổi).
- CBPE có bắt được thay đổi ngưỡng T6 không, vì sao: Không bắt được rõ ràng (`0.698` so với thật `0.664`, chênh chỉ `+0.034`), vì CBPE cộng xác suất theo đề xuất ở ngưỡng đang chạy mà không đối chiếu ngưỡng `0.58` với ngưỡng đã duyệt `0.50` và không đo trôi công bằng theo nhóm.

## 2 · Conformal

- q̂: `0.6767` (làm tròn 3 chữ số: `0.677`).
- Tháng độ phủ thấp nhất và độ phủ: `T4`, độ phủ `0.741` (Nam `0.754`, Nữ `0.657`).
- Nhóm giới có độ phủ thấp hơn ngay cả ở T1: Nhóm **Nữ** (ở T1 độ phủ Nữ là `0.848` so với Nam `0.911`, và thấp hơn Nam ở mọi tháng T1–T6; cần biến thể Mondrian hiệu chuẩn riêng từng nhóm nếu muốn bảo đảm theo nhóm).
- Vì sao bảo đảm 90% không còn đúng ở tháng đó: Bảo đảm `≥ 0.90` chỉ đúng khi dữ liệu mới **hoán đổi được** (exchangeable) với dữ liệu hiệu chuẩn T1; ở T4 bộ đề B (`TD-03`) gây trôi phân phối và trôi khái niệm nên tính hoán đổi bị phá vỡ.
- Tín hiệu nào của conformal có ngay khi chưa có nhãn: **Số ca tập hai nhãn `{DUYET, TU_CHOI}` (cần chuyển người xét)** và số ca tập rỗng — biết ngay lúc mô hình chấm điểm mà không cần đợi nhãn về (ví dụ T4 số ca chuyển người tụt mạnh xuống `257` so với `352–382` ở các tháng khác vì mô hình "tự tin sai").

## 3 · Ký số

- Tháng bị từ chối chạy: …
- Số quyết định bị lật: …
- Sửa ngưỡng trong file chữ ký thì kết quả là gì: …
- Một điểm OMS/Sigstore thật mạnh hơn HMAC của lab: …

## 4 · Đề xuất cho Ủy ban

- Kết hợp ba kỹ thuật vào quy trình giám sát thế nào, mỗi kỹ thuật nói rõ giới hạn: …
