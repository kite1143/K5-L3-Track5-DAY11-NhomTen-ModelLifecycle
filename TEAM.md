# TEAM · Track 5 · Day 11

- **Tên nhóm** NhomTen
- **Lớp** Track5-L3
- **Nhóm đọc chéo ma trận kiểm soát của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 11 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | kite1143 | Nguyễn Tuấn Kiệt | 2A202603417 | Chu trình 1 & 3; Lab 11 Bước 1, 2, 4 & Mục 1, 3, 4 báo cáo; Capstone `ma-tran-kiem-soat.csv`; Phần B Mục 0, 1, 2; kiểm tra `labkit` |
| 2 | PhiHoangNamRaymond | Phí Hoàng Nam | 2A202603435 | Chép Charter Ngày 10; Chu trình 2; Lab 11 Bước 3 & Mục 2, 5, 6 báo cáo, `lab-11.md`; Capstone Charter Ngày 11; Phần B chạy script & Mục 3, 4, 5 |

## Vai trong ba chu trình và Lab 11

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-11/lab-11.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Cổng và bằng chứng | @kite1143 | @kite1143 | @kite1143 |
| Chu trình 2 · Tái hiện quyết định | @PhiHoangNamRaymond | @PhiHoangNamRaymond | @PhiHoangNamRaymond |
| Chu trình 3 · Ngưỡng | @kite1143 | @kite1143 | @kite1143 |
| Lab 11 | @kite1143 / @PhiHoangNamRaymond | @PhiHoangNamRaymond | @kite1143 |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @kite1143

- Việc đã làm: Chạy `check_setup.py` và điền `TEAM.md`; hoàn thiện Chu trình 1 (`cong-phe-duyet.csv`) và Chu trình 3 (`nguong.csv`); huấn luyện `DriverFast 2.0`, đăng ký sổ mô hình (`so-mo-hinh.json`), chạy giám sát & áp ngưỡng (`theo_doi.py`, `ap_nguong.py`), điều tra tháng 6 (`tai_hien.py`) và viết Mục 1, 3, 4 trong `bao-cao-vong-doi.md`; điền 8 kiểm soát trong `ma-tran-kiem-soat.csv`; đăng ký trước Mục 0 Phần B (commit riêng) và điền Mục 1, 2 (PSI dưới H0, đa kiểm định); chạy `nang_cao.py` và điền Mục 1, 2 Phần C (CBPE, Conformal); kiểm tra tổng `labkit`.
- Điều học được: Kiểm định trước triển khai có hạn dùng và chỉ mô tả thế giới lúc huấn luyện; một sự cố nghiêm trọng như tự ý đổi ngưỡng `0.50` sang `0.58` ở tháng 6 không hiện trên biểu đồ PSI đầu vào mà chỉ lộ ra khi đối chiếu vết kiểm toán (`tai_hien.py`) hoặc chặn từ đầu bằng ký số cấu hình; đồng thời quy tắc kinh nghiệm PSI `0.10` rất lỏng so với phân phối không ở `n = 800` (`p99 = 0.019`) và cần hiệu chỉnh đa kiểm định (Bonferroni/BH) để tránh báo động sai.

### @PhiHoangNamRaymond

- Việc đã làm: Với sự hỗ trợ của trợ lý AI (Claude): hoàn thiện Chu trình 2 (`tai-hien.csv`); nhật ký giám sát sáu tháng (Lab 11 Bước 3); Mục 2, 5, 6 của `bao-cao-vong-doi.md` và ba câu trong `lab-11.md`; mục “Vòng đời mô hình” trong Charter; chạy `kiem_dinh.py`, điền Mục 3, 4, 5 Phần B; thử sửa file chữ ký và điền Mục 3, 4 Phần C.
- Điều học được: Muốn tái hiện một quyết định cũ phải lấy đúng mô hình, đầu vào, code đặc trưng, ngưỡng và người quyết định tại thời điểm đó. Tháng 6 cho thấy biểu đồ trôi đầu vào không đủ: PSI gần như tháng 5 nhưng ngưỡng bị đổi từ `0.50` sang `0.58`, làm `84` hồ sơ đổi đề xuất; nên chặn bằng cấu hình có chữ ký trước khi chạy, thay vì chờ chỉ số giám sát báo.
