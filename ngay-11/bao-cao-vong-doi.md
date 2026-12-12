# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: Phiên bản `2.0`, 8 ký tự đầu mã băm mô hình `2d8267ed` (ngưỡng được duyệt `0.50`, giai đoạn `VAN_HANH`).
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: Bước 2 (`PHAT_TRIEN->VAN_HANH` do `NHOM_PT` gửi) bị từ chối vì nhảy cóc bỏ qua `KIEM_DINH`, vi phạm phân tách nhiệm vụ (nhóm phát triển không tự duyệt), thiếu bằng chứng `EV-CN`, `EV-GS` và thiếu ghi chú; bước 3 (`PHAT_TRIEN->KIEM_DINH` bởi `CHU_HT`) bị từ chối vì thiếu `EV-CB`, `EV-MC`.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: `UB_AI` (Ủy ban Quản trị AI) duyệt chuyển từ `KIEM_DINH` sang `VAN_HANH` (bước 6) dựa trên `EV-KD` (báo cáo kiểm định độc lập), `EV-GS` (kế hoạch giám sát) và `EV-CN` (thiết kế giám sát của con người).

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: …
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): …
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: …

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): Không trôi thêm; PSI lớn nhất tháng 5 là `0.18` và tháng 6 là `0.17` (đều ở đặc trưng số năm kinh nghiệm, các đặc trưng khác ≤ `0.01`).
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: `THAY_DOI_KHONG_DUYET` — toàn bộ 800 quyết định tháng 6 dùng ngưỡng `0.58` khác với ngưỡng được duyệt `0.50`, và không có bản ghi nào trong `du-lieu/nhat-ky-thay-doi.csv` (kiểm tra ví dụ `Q04002`).
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: `84` hồ sơ bị đề xuất khác đi so với ngưỡng `0.50` (`36` nữ, `48` nam; trong đó nhân viên vẫn duyệt `44` hồ sơ). Nhóm nữ chịu tác động tỷ lệ nặng hơn (`36/268 ≈ 13.4%` so với nam `48/532 ≈ 9.0%`), kéo DI giới tính tụt xuống `0.62` (tỷ lệ duyệt nữ `0.29`, nam `0.47`).
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: Đổi ngưỡng của hệ thống cấp 3 là thay đổi lớn, lẽ ra phải qua `UB_AI` (Ủy ban Quản trị AI) phê duyệt, ghi vào `du-lieu/nhat-ky-thay-doi.csv` và đăng ký trong sổ mô hình (`ket-qua/so-mo-hinh.json`); cần `KHOI_PHUC` ngay ngưỡng `0.50` hoặc `TAM_DUNG` mô hình.

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG — DriverFast là hệ thống tuyển dụng cấp 3 ảnh hưởng trực tiếp tới cơ hội việc làm của từng ứng viên, nên nhân viên tuyển dụng phải xem xét và ra quyết định cuối cùng thay vì để mô hình tự từ chối.
- Ai được đảo một đề xuất của mô hình: `VH` (Nhân viên tuyển dụng — người trong vòng quyết định) được quyền đảo đề xuất của mô hình khi xét duyệt hồ sơ và xử lý khiếu nại.
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: `CHU_HT` (Trưởng phòng Tuyển dụng tài xế), `RR_AI` (Trưởng phòng Rủi ro AI) và `UB_AI` (Ủy ban Quản trị AI) được quyền dừng mô hình trong vòng `24` giờ kể từ khi chạm ngưỡng dừng.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: Tháng 1 là `0.29` (29%), tháng 4 tăng lên `0.43` (43%); mức tăng mạnh cho thấy mô hình đang lệch khỏi thực tế vận hành do bộ đề mới, đồng thời cho thấy nhân viên tuyển dụng đang chủ động sửa sai cho máy thay vì rơi vào thiên lệch tự động hóa.
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: Huấn luyện lại khi trôi dữ liệu hoặc trôi khái niệm kéo dài trên 2 tháng, đã xác định rõ nguyên nhân, có đủ nhãn mới và phiên bản mới phải qua lại từ cổng `G2`; ngừng dùng khi mục đích không còn, dữ liệu không còn được phép dùng hoặc không thể đưa chỉ số về trong ngưỡng cho phép.

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): …
- Ba việc phải làm, mỗi việc có người chịu và hạn: …

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: …
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: …
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): …
- SR 11-7: ba thành phần của thẩm định mô hình: …
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: …
