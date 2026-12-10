# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất Thử nghiệm nhỏ trong 3 tháng với 20 văn phòng, giá 1.990.000 đồng/tháng gồm 1.000 hoá đơn cộng 2.200 đồng/hoá đơn vượt hạn mức, vì kịch bản cơ sở tạo NPV 935,5 triệu đồng nhưng kịch bản xấu hết tiền tháng 7.


## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704 đồng | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,8% | Sheet 4, C7 |
| LTV ÷ CAC | 10,1 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,6 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,3 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,0 tháng | Sheet 4, D12 |
| NPV 24 tháng | 935,5 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -5.001,5 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 7 | Sheet 5, D47 |

## Slide 3 · Rủi ro

Biến nguy hiểm nhất là doanh thu bình quân / khách / tháng: làm xấu 20% làm NPV giảm 2.900,6 triệu đồng và hết tiền tháng 8. Theo dõi hằng tuần: Sales ghi doanh thu thực thu, số hoá đơn và rời bỏ.

NẾU doanh thu bình quân dưới 3.713.926 đồng/khách/tháng TRONG 2 tháng liên tiếp trên ít nhất 20 văn phòng, THÌ dừng mở rộng và thiết kế lại gói 1.990.000 đồng. KHÔNG THÌ giảm phí vượt hạn mức xuống dưới giá sàn 2.113 đồng/hoá đơn.


## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
