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

- Tháng bị từ chối chạy: `T6` (nhật ký ghi ngưỡng `0.58`, chữ ký chỉ cho phép `0.50`).
- Số quyết định bị lật: `84` quyết định ở `T6`; `T1`–`T5` là `0`.
- Sửa ngưỡng trong file chữ ký thì kết quả là gì: Sửa `0.50` thành `0.58` mà không ký lại thì chữ ký báo `SAI`, cả sáu tháng `T1`–`T6` đều bị `TỪ CHỐI chạy`, không hợp thức hóa được ngưỡng mới. Khôi phục file xong, chữ ký lại `HỢP LỆ` và chỉ `T6` bị từ chối.
- Một điểm OMS/Sigstore thật mạnh hơn HMAC của lab: Ký bất đối xứng bằng chứng thư ngắn hạn gắn danh tính người ký và ghi vào nhật ký minh bạch Rekor: bên kiểm chữ ký không giữ khóa ký nên không tự giả được, còn HMAC dùng chung một khóa (lab lại để khóa minh họa trong mã nguồn) nên ai đọc được khóa đều ký lại được.

## 4 · Đề xuất cho Ủy ban

- Kết hợp ba kỹ thuật vào quy trình giám sát thế nào, mỗi kỹ thuật nói rõ giới hạn: (1) Ký số là chốt chặn trước khi nạp: cấu hình không có chữ ký hợp lệ thì không chạy (chặn được `T6`); giới hạn: chỉ chứng minh đúng thứ đã duyệt, không biết mô hình còn đúng không, và chỉ có tác dụng khi hệ thống bắt buộc kiểm. (2) Conformal chuyển ca tập hai nhãn cho người xét ngay lúc quyết định; giới hạn: bảo đảm 90% mất khi dữ liệu không còn hoán đổi được (`T4` phủ `0.741`, số ca chuyển người lại giảm còn `257`), không bảo đảm theo từng giới. (3) CBPE ước lượng độ chính xác khi nhãn chưa về; giới hạn: mù với trôi khái niệm (`T4` ước lượng `0.780`, thật `0.566`). Vì vậy vẫn giữ PSI, DI kèm KTC và nhật ký thay đổi, hiệu chuẩn lại sau mỗi thay đổi được duyệt; `CHU_HT` vận hành, `RR_AI` rà hằng tháng.
