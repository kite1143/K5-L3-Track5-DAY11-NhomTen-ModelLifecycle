# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–10 từ fork Ngày 10. Ngày 11 điền mục "Vòng đời mô hình". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

Điền ở Ngày 7.

> Thay dòng "Điền ở Ngày 7." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: <link capstone/khung-ai/danh-muc-ai.csv>
> - Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: <link ngay-07/vong-doi.csv>
> - Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): <...>
> - Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: <link ngay-07/datasheet.md>
> - Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: <link ngay-07/quyet-dinh-thuoc-tinh.csv>
> - Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): <link ngay-07/yeu-cau-kiem-duoc.csv>

## Tuân thủ pháp luật về AI

Điền ở Ngày 8.

> Thay dòng "Điền ở Ngày 8." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Thị trường CaseCo hoạt động và luật về AI áp dụng ở mỗi nơi (Luật 134/2025; EU AI Act nếu có hệ thống dùng ở EU): <...>
> - Số hệ thống rủi ro cao theo từng luật, và hệ thống nào hai luật xếp khác nhau: <link capstone/khung-ai/xep-loai-rui-ro.csv>
> - Ai trong CaseCo tự phân loại hệ thống trước khi đưa vào sử dụng, và ai ký hồ sơ phân loại: <...>
> - Ba nghĩa vụ ưu tiên nhất và hạn hoàn thành (ví dụ trước 2/12/2027 cho hệ thống thuộc Phụ lục III): <...>
> - Khung quản lý dùng để tổ chức việc tuân thủ (NIST AI RMF, ISO/IEC 42001) và lý do chọn: <...>

## Bộ máy quản trị AI

- Ủy ban Quản trị AI: Do Giám đốc Rủi ro (CRO) làm Chủ tịch, thành viên gồm đại diện lãnh đạo nghiệp vụ (COO, CPO), công nghệ (CTO), Pháp chế/DPO và Phòng Rủi ro AI; họp định kỳ mỗi tháng 1 phiên (và họp đột xuất khi có sự cố nghiêm trọng); kết nối với Hội đồng quản trị dữ liệu (Ngày 2) qua cơ chế chia sẻ sổ đăng ký, DPIA và các chỉ số chất lượng dữ liệu huấn luyện.
- Ba tuyến cho AI: Tuyến 1 gồm các chủ hệ thống nghiệp vụ (sở hữu rủi ro) và Nhóm Khoa học dữ liệu (kỹ thuật, báo cáo CTO); Tuyến 2 gồm Phòng Rủi ro AI, Nhóm Kiểm định mô hình (báo cáo CRO, tách khỏi CTO) và DPO (báo cáo GC); Tuyến 3 là Kiểm toán nội bộ báo cáo trực tiếp Ủy ban Kiểm toán thuộc HĐQT ([ba-tuyen.csv](../../ngay-09/ba-tuyen.csv)).
- Chính sách AI (bản phác thảo) và ba sử dụng bị cấm quan trọng nhất: Cấm suy luận cảm xúc/thái độ tài xế qua giọng nói hoặc camera (CM1), cấm dùng dân tộc/tôn giáo/quốc tịch hoặc biến thay thế trong tuyển dụng và vận hành (CM2), và cấm chấm điểm hành vi ngoài nền tảng CaseCo để quyết định việc làm hoặc quyền dùng dịch vụ (CM3) ([chinh-sach-ai.md](../khung-ai/chinh-sach-ai.md)).
- Sổ đăng ký AI: Gồm 7 hệ thống đang chạy (4 `CAP_3`: A05, A08, A10, A11; 3 `CAP_2`: A01, A03, A06; 0 `CAP_1`), do Phòng Rủi ro AI quản lý và cập nhật tại mọi đợt tiếp nhận, thay đổi phiên bản hoặc thẩm định định kỳ ([so-dang-ky-ai.csv](../khung-ai/so-dang-ky-ai.csv)).
- Quy trình tiếp nhận: Mọi đề xuất đi qua sàng lọc cấm (`R0`, `RR_AI` từ chối); `CAP_1` do `CHU_HT` duyệt (`EV-HS`, `EV-TDG`); `CAP_2` do `RR_AI` (và `DPO` nếu có dữ liệu cá nhân) duyệt (`EV-HS`, `EV-TDG`, bổ sung `EV-DPIA`/`EV-MB`/`EV-NCC`); `CAP_3` do `UB_AI` (và `DPO` nếu có dữ liệu cá nhân) duyệt sau khi `KD` ký kiểm định độc lập với đủ bộ bằng chứng cốt lõi (`EV-HS`, `EV-AIIA`, `EV-DS`, `EV-KD`, `EV-MC`, `EV-GS`, `EV-CN`, `EV-PC`).
- Hệ thống sẽ làm đánh giá tác động trước Checkpoint 2, và phần nào dùng lại từ DPIA Ngày 6: Thực hiện cho hệ thống `A10 DriverFast` (CAP_3); dùng lại luồng dữ liệu, cơ sở pháp lý và biện pháp bảo mật từ DPIA Ngày 6, đồng thời mở rộng đánh giá tác hại thiên lệch tuyển dụng, từ chối tự động và quyền khiếu nại của ứng viên tại Việt Nam và Ba Lan ([danh-gia-tac-dong.md](../khung-ai/danh-gia-tac-dong.md)).

## Công bằng và minh bạch của mô hình

- Hệ thống và chủ hệ thống: A10 DriverFast, chủ hệ thống là Trưởng phòng Tuyển dụng tài xế (chủ nghiệp vụ, không phải IT hay nhóm xây mô hình).
- Chỉ số công bằng chính và ngưỡng: tỷ số tỷ lệ duyệt DI với ngưỡng 0.80 cho giới tính, nhóm tuổi và khu vực; theo dõi thêm EO và PP. Chọn DI vì nhãn lịch sử là quyết định cũ của nhân viên, có thể đã thiên lệch.
- Kết quả kiểm định v2: DI giới tính 0.91, nhóm tuổi 0.95, khu vực 0.99 (v1 là 0.85, 0.78, 0.47); độ chính xác giảm từ 0.708 xuống 0.692. Biện pháp là bỏ các đặc trưng gioi_tinh, tuoi, hon_nhan, khu_vuc, thiet_bi.
- Chỉ số còn chênh, không giấu: EO theo giới tính 0.12 và theo nhóm tuổi 0.16 (nhóm từ 50 tuổi chỉ có 40 người), PP theo khu vực tăng từ 0.01 lên 0.21, và ô Nữ × NOI_THANH có impact ratio 0.72 với khoảng tin cậy rộng.
- Giải thích và khiếu nại: mỗi ứng viên bị từ chối nhận thư bằng lời thường nêu hai yếu tố chính và việc có thể làm để đổi kết quả, có kênh khiếu nại để nhân viên tuyển dụng xem xét lại trong 3 ngày làm việc; mô hình chỉ hỗ trợ, nhân viên tuyển dụng quyết định cuối.
- Model card và nhịp rà lại: model card đủ 10 mục, có bản tóm tắt cho ứng viên; kiểm định công bằng độc lập lại hằng năm (hạn thẩm định lại 2027-10) và ngay khi đổi dữ liệu, nhãn hoặc đặc trưng.

## Vòng đời mô hình

- Các cổng phê duyệt của hệ thống cấp 3, ai ký từng cổng: G1 Duyệt thiết kế do Trưởng phòng Rủi ro AI ký; G2 Duyệt dữ liệu do Giám đốc Vận hành (Chủ dữ liệu) ký, DPO đồng duyệt khi có dữ liệu cá nhân; G3 Kiểm định độc lập do Trưởng Nhóm Kiểm định mô hình ký; G4 Duyệt triển khai do Ủy ban Quản trị AI ký; G5 Rà soát sau triển khai do Trưởng phòng Rủi ro AI ký, ít nhất 12 tháng một lần và khi chạm ngưỡng dừng. Người xây không tự duyệt. Bằng chứng từng cổng: [ma trận kiểm soát](../khung-ai/ma-tran-kiem-soat.csv).
- Sổ đăng ký mô hình, nhật ký quyết định, nhật ký thay đổi: ai giữ, giữ bao lâu, ai được xem: Chủ hệ thống (Trưởng phòng Tuyển dụng tài xế) chịu trách nhiệm cả ba, không ghi đè bản đã ghi. Sổ đăng ký và nhật ký thay đổi giữ suốt thời gian mô hình còn dùng và thêm 24 tháng sau khi ngừng; nhật ký quyết định giữ 24 tháng kể từ ngày quyết định, hoặc đến khi khiếu nại đóng nếu lâu hơn. Được xem: Chủ hệ thống, Trưởng phòng Rủi ro AI, Nhóm Kiểm định, Kiểm toán nội bộ; DPO được xem phần có dữ liệu cá nhân; nhân viên tuyển dụng chỉ xem hồ sơ mình xử lý.
- Bốn chỉ số giám sát, ngưỡng cảnh báo và ngưỡng dừng, ai nhận cảnh báo: PSI đầu vào: cảnh báo 0.10, dừng 0.25 (Chủ hệ thống, Trưởng phòng Rủi ro AI). Tỷ lệ khớp với quyết định của nhân viên: cảnh báo 0.65, dừng 0.60 (Chủ hệ thống, Trưởng phòng Rủi ro AI). DI giới tính: cảnh báo 0.85, dừng 0.80 (Trưởng phòng Rủi ro AI, Ủy ban Quản trị AI). Lệch tỷ lệ duyệt so với lúc kiểm định: cảnh báo 0.08, dừng 0.12 (Chủ hệ thống, Trưởng phòng Rủi ro AI). Đo hằng tháng; thêm kiểm tra mỗi ngày rằng ngưỡng duyệt đang chạy đúng bằng ngưỡng trong sổ đăng ký.
- Ai được đảo một quyết định, ai được dừng mô hình, trong bao lâu: Nhân viên tuyển dụng quyết định cuối và được đảo đề xuất của mô hình, có ghi lý do. Chủ hệ thống, Trưởng phòng Rủi ro AI hoặc Ủy ban Quản trị AI được dừng mô hình; phải dừng hoặc khôi phục trong vòng 24 giờ kể từ khi chạm ngưỡng dừng, trong thời gian đó xét hồ sơ thủ công.
- Thay đổi nào phải qua lại cổng (mô hình, ngưỡng, dữ liệu nguồn), và tiêu chí huấn luyện lại, ngừng dùng: Đổi trọng số, đặc trưng hoặc code tính đặc trưng đi lại từ G2. Đổi ngưỡng duyệt cần Ủy ban Quản trị AI duyệt trước khi áp dụng (G4). Đổi dữ liệu nguồn (bộ đề, mẫu đơn, cách tính một trường) phải báo Chủ hệ thống và ghi nhật ký thay đổi trước khi áp dụng, Trưởng phòng Rủi ro AI quyết định có đi lại G2 hay G3. Huấn luyện lại khi trôi kéo dài quá 2 tháng, đã rõ nguyên nhân và có đủ nhãn mới. Ngừng dùng khi mục đích không còn, dữ liệu không còn được phép dùng, hoặc không đưa được chỉ số về trong ngưỡng.
