# Danh sách lớp v0 — Hoàng Mạnh Hùng · G11

## DMS

| # | Lớp / thuộc tính | Giá trị | Để làm gì (chức năng DMS) | Nhìn thấy được trên IR? |
|---|---|---|---|---|
| 1 | eye_left / eye_right | open / closed / unknown | Phát hiện buồn ngủ (mắt nhắm lâu) | Có, trừ khi kính phản xạ |
| 2 | gaze_zone | road, mirror_l/r/c, cluster, center, lap, other | Phát hiện mất tập trung (không nhìn đường) | Có, qua hướng đầu và mắt; kém khi kính phản xạ |
| 3 | glasses | none / clear / sun / unknown | Biết khi nào không đọc được mắt, chọn cách xử lý phù hợp | Một phần; kính râm có thể trông trong suốt trên NIR |
| 4 | hand (whose, side, on_wheel) | yes / no / unknown | Kiểm tra tay có ở vô lăng, hỗ trợ cảnh báo tiếp quản | Có (hình dạng) |
| 5 | phone (state) | held / mounted / lap | Phát hiện dùng điện thoại khi lái | Một phần, cần thấy hình dạng máy |
| 6 | face13 | 13 điểm, cờ occluded/outside | Ước lượng tư thế đầu, độ mở mắt chính xác hơn | Có nếu mặt đủ lớn (≥ 60 px) |

## OMS

| # | Lớp / thuộc tính | Giá trị | Để làm gì (chức năng OMS) | Nhìn thấy được trên IR? |
|---|---|---|---|---|
| 1 | person (seat) | theo ghế trong xe | Đếm người, biết ghế nào có người | Có (hình dạng) |
| 2 | seatbelt | worn_correct / worn_incorrect / not_worn / unknown | Nhắc thắt dây an toàn | Khó khi tối hoặc bị che |
| 3 | child_seat (occupied) | no / unknown | Phát hiện ghế trẻ em, hỗ trợ cảnh báo bỏ quên trẻ | Có (hình dạng) |
| 4 | infant_seat (facing) | rear / front | Tắt túi khí ghế trước khi có ghế em bé quay lưng | Có (hình dạng) |
| 5 | object (type) | bag / box / cup / other | Phát hiện đồ bỏ quên trong xe | Một phần, tùy độ sáng |
| 6 | face (box, OMS) | có / không | Xác nhận có người thật, phân biệt với vật | Có nếu đủ sáng |

## 2 câu hỏi leo thang

1. Câu hỏi: Khi tóc che nửa khuôn mặt nhưng vẫn thấy một phần mặt, guideline cần ngưỡng cụ thể nào để vẽ hay không vẽ `face`?
   Khung ví dụ: G11 S05_ir
   Bạn tạm gán thế nào và vì sao: Không vẽ `face`, vì không chắc thấy cả mắt lẫn mũi (4.5).
2. Câu hỏi: Vật quá tối chỉ thấy một phần nhỏ (như quai túi) thì nên gán `object` với `type = bag` hay `other`?
   Khung ví dụ: G11 S03_rgb
   Bạn tạm gán thế nào và vì sao: Vẫn gán `object`, vì thấy một phần quai; type cần xem lại theo 4.8.
