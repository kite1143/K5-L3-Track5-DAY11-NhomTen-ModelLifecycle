# Ghi chép Lab 11

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Tháng 3 và tháng 4 đều có PSI cao. Vì sao nhóm xử lý hai tháng khác nhau: T3 chỉ có PSI `0.17` (kinh nghiệm), khớp chiến dịch `TD-02`, còn khớp `0.69`, DI `0.99` trong ngưỡng, nên chỉ điều tra. T4 có PSI `1.29` ở điểm thi do `TD-03`, khớp tụt còn `0.57` và lệch tỷ lệ duyệt `0.32`, nên tạm dừng.
- Tháng 6 không có biểu đồ trôi nào giải thích được tỷ lệ duyệt giảm. Điều gì trong vết kiểm toán đã giải thích, và nếu không có sổ đăng ký thì sao: PSI tháng 6 là `0.17`, gần tháng 5 (`0.18`), nhưng tỷ lệ đề xuất duyệt giảm từ `0.53` xuống `0.41`. `tai_hien.py` cho thấy cả `800` quyết định dùng ngưỡng `0.58` thay vì `0.50`, làm `84` hồ sơ đổi đề xuất. Không có sổ đăng ký thì không có ngưỡng được duyệt và mã băm mô hình để đối chiếu, khó chứng minh `0.58` là sai.
- Một ngưỡng nhóm đặt ở chu trình 3 mà sau Lab nhóm muốn sửa, và vì sao: Cảnh báo `TY_LE_KHOP` từ `0.65` lên `0.67`: lúc kiểm định và T1–T3 khớp `0.69`–`0.72`, còn T6 `0.66` vẫn được coi là bình thường ở chỉ số này dù đang chạy sai ngưỡng. Đây là đề xuất rút ra sau khi đã thấy dữ liệu, nên phải được duyệt và kiểm trên các tháng sau; `nguong.csv` hiện chưa đổi.

## Nguồn đã kiểm lại

- SEC, File No. 3-15570 (34-70694), trang 6, đoạn 19: `97` email trước 9:30. https://www.sec.gov/litigation/admin/2013/34-70694.pdf
- NYDFS, Report on Apple Card Investigation (3/2021), trang 7: gần `400,000` người nộp đơn, không thấy vi phạm. https://www.dfs.ny.gov/system/files/documents/2021/03/rpt_202103_apple_card_investigation.pdf
- SR 11-7, phụ lục, từ trang 11: ba thành phần thẩm định, chỉ số cảnh báo sớm khi chân trời dự báo dài. Link trong `ca-that.md` trả 404 lúc kiểm; dùng https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107a1.pdf (SR 11-7 đã được thay bằng SR 26-2 theo bản tóm tắt của lab).
- Trợ lý AI (Claude) đã hỗ trợ soạn `tai-hien.csv`, `nhat-ky-giam-sat.csv`, mục 2, 5, 6 và ba câu trên; số liệu lấy từ `ket-qua/` và các nguồn ở trên.
