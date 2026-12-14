# Keeply · Ngưỡng vận hành

[Khối 1](../docs/02-bon-de.md) và deck Day 27, trang 27, 31 và 34. Bản đầu fe43391 có trước Khối 2. Sau khi nhận slide, bổ sung chỉ số đúng bộ B2C trước khi tô lại bảng. Giữ nguyên mốc O2 và G2. Đơn vị đpt là điểm phần trăm.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| R1 | Giữ chân sau D30 | ≥0 đpt | <0 đpt một đợt | <0 đpt ≥2 đợt liên tiếp | TỰ ĐO: slide 27, 31 · so W5 và W6 của hai đợt đủ tuổi từ 14/12/2026 đến 08/02/2027 | Hai tuần trọn sau D30 cho tín hiệu sớm, hai đợt giảm liên tiếp mới dừng chi theo slide 34. |
| D1 | Kích hoạt ngày đầu | >30% | =30% | <30% | TỰ ĐO: slide 31 · đo từ 14/12/2026 đến 28/12/2026 | Dùng mốc bài học để thử luồng đầu tiên rồi đo lại qua hai đợt tuần, đây không phải chuẩn ngành. |
| H1 | AI nhóm nặng / giá gói | <30% | 30–60% | >60% | TỰ TÍNH: xem phép tính H1 | Mốc slide 31 cảnh báo khi nhóm nặng chỉ còn dưới 40% doanh thu để trang trải phần còn lại. |
| T1 | Thử sang trả phí | >8,5% | 5–8,5% | <5% | NGÀNH: RevenueCat 03/2026 · slide 31 · kiểm tra 14/12/2026 | Dưới dải giữa thì cần kiểm tra giá trị gói trước khi mua thêm lượt cài. |
| M1 | Giữ gói tháng 12 | >30% | 21–30% | <21% | NGÀNH: RevenueCat 03/2026 · slide 31 · kiểm tra 14/12/2026 | Theo dõi khả năng duy trì doanh thu đủ lâu để thu hồi CAC. |
| O2 | AI mỗi khách trả phí | ≤28.000đ | >28.000đ đến ≤29.000đ | >29.000đ | TỰ TÍNH: xem phép tính O2 | Vượt trần sẽ kéo hoàn vốn quá sáu tháng ở CAC gốc. |
| V1 | LTV/CAC | ≥3 lần | ≥1 đến <3 lần | <1 lần | TỰ TÍNH: xem phép tính V1 | Dưới một lần thì đóng góp vòng đời chưa bù nổi tiền mua khách. |
| G2 | Hoàn vốn đơn giản | ≤5,92 tháng | >5,92 đến ≤6 tháng | >6 tháng | TỰ TÍNH: xem phép tính G2 | Mức cơ sở gần sát giới hạn công ty nên phần dư là vùng cảnh báo. |

R1 so đúng hai tuần W5 và W6 của từng đợt, tránh so W7 khi đợt mới chưa có số. D1 và R1 dùng mốc thực hành tạm thời của deck. Kiểm định trên hai đợt tuần từ 14/12/2026, chốt D1 ngày 28/12/2026 và R1 ngày 08/02/2027. Nguồn NGÀNH được đối chiếu trong slide, chưa xác minh báo cáo gốc.

## Phép tính TỰ TÍNH

### H1

Theo tỷ lệ ở trang 31, hai biên chi phí = 99.000 × 0,30 = 29.700đ và 99.000 × 0,60 = 59.400đ/người/tháng. Mốc này bảo vệ biên của riêng nhóm nặng. Trần 95.000đ trong bản cũ là giới hạn hoàn vốn toàn danh mục khi 90% còn lại giữ nguyên chi phí.

### O2

Đóng góp tối thiểu = 420.000 ÷ 6 = 70.000đ. Trần AI = 99.000 − 70.000 = 29.000đ. Mốc xanh bằng định mức 28.000đ. Phí AI miễn phí được kiểm tra riêng trên dashboard.

### V1

Đóng góp = 99.000 − 28.000 = 71.000đ. LTV tối thiểu theo mục tiêu = 3 × 420.000 = 1.260.000đ. Với xác suất rời không đổi, tỷ lệ rời tối đa = 71.000 ÷ 1.260.000 ≈ 5,63%/tháng. Hòa vốn khi LTV/CAC = 420.000 ÷ 420.000 = 1.

### G2

Hoàn vốn cơ sở = 420.000 ÷ 71.000 ≈ 5,92 tháng. Dùng mục tiêu Keeply ≤6 tháng thay cho mốc chung dưới 12 tháng của slide.

V1 và G2 dùng CAC = chi quảng cáo tháng ÷ khách mới trả tiền qua quảng cáo tháng đó theo nhấp cuối. Tỷ lệ rời = khách trả phí đầu tháng mất gói cuối tháng ÷ khách trả phí đầu tháng. Thiếu mẫu hoặc tỷ lệ rời bằng 0 thì chưa ngoại suy V1.
