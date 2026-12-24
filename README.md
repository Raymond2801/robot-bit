# Robot Bit

Game giải đố lập trình cho trẻ 8–15 tuổi, có tiếng Việt và tiếng Anh.

Một chiếc máy tính bị hỏng. Bé xếp thẻ lệnh để robot Bit đi trên bo mạch, lấy hết pin và sửa từng bộ phận.

Chơi tại: https://raymond2801.github.io/robot-bit/

## Các màn chơi

Có 24 màn cho 6 bộ phận. Mỗi bộ phận gồm 3 màn và 1 thử thách. Xong 3 màn thì bộ phận đó chạy lại.

| Bộ phận | Bé tập điều gì |
| --- | --- |
| Nguồn điện | Làm theo thứ tự |
| Loa | Tìm và sửa lỗi sai |
| Quạt | Lặp lại |
| Màn hình | Nếu… thì… |
| CPU | Chia nhỏ việc bằng gói lệnh |
| Bộ nhớ | Gói lệnh tự gọi mình |

Mỗi màn có 3 đèn. Chương trình càng ít thẻ thì càng nhiều đèn sáng.

## Chạy trên máy

Cả game nằm trong `index.html`, không cần cài đặt gì. Mở file bằng trình duyệt là chơi được.

Game mở bằng tiếng Việt. Thêm `?lang=en` vào cuối địa chỉ thì mở bằng tiếng Anh. Nếu người chơi đã tự chọn ngôn ngữ trong game thì lựa chọn đó được giữ.

Phần chơi lưu trong trình duyệt đang dùng, riêng cho từng robot, nên đổi máy hoặc đổi trình duyệt thì bắt đầu lại từ đầu.

## Thêm hoặc sửa màn

Bản đồ các màn nằm trong `LEVELS` của `index.html`. Ý nghĩa từng ký hiệu ghi ngay phía trên danh sách. Lời hướng dẫn và gợi ý nằm trong `WORDS`, bằng cả hai thứ tiếng.

`best` là số thẻ ít nhất để qua màn, dùng để chấm đèn. Sửa bản đồ thì phải tìm lại số này. Đừng đổi `id` của màn đã có, vì phần chơi đã lưu dựa vào đó.
