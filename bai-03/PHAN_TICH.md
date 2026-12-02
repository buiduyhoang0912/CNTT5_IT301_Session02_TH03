# Phân tích và thiết kế: check-in Vietjet

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (3 cách xem) | Cách xem (1, 2 hoặc 3); nếu chọn 2 hoặc 3 thì nhập thêm k (str, số nguyên dương) | Chọn 1: in toàn bộ và Tổng: <n> hành khách. Chọn 2/3: in k người đầu hoặc cuối (nếu k > n thì in tất cả) | Bẫy 4: k không phải số nguyên dương -> Lỗi: Số hành khách phải là số nguyên dương |
| 2 | code_text (str), name (str), kg_text (str: 0..40) | Chèn đúng vị trí tăng dần, in Đã check-in <MÃ> ở vị trí <i>/<n>. | Bẫy 1: Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số<br>Bẫy 2: Lỗi: Mã đặt chỗ <MÃ> đã check-in / Lỗi: Họ tên không được để trống / Lỗi: Hành lý phải là số nguyên từ 0 đến 40 kg<br>Bẫy 3: mã nhỏ nhất vào vị trí 1, lớn nhất vào cuối |
| 3 (2 cách tìm) | Cách tìm (1 hoặc 2), mã đặt chỗ (str) | In <cách tìm>: <thông tin> (so sánh <s> mã). hoặc không có <MÃ> (so sánh <s> mã). | Không có bẫy nhập; danh sách giữ nguyên |
| 4 | Không có | Tổng hành lý: <tổng> kg. Vượt 20 kg: <số người> hành khách. | Danh sách rỗng vẫn trả về 0 kg và 0 hành khách |
| Menu chính, menu phụ | choice (str: 1-5 ở menu chính; 1-3 hoặc 1-2 ở menu phụ) | Vào chức năng tương ứng; chọn 5 in Đóng quầy check-in. Chúc chuyến bay tốt đẹp! rồi thoát | Bẫy 4: menu phụ sai in Lựa chọn không hợp lệ.; menu chính sai in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo passengers = make_passengers().
2. Lặp vô hạn: gọi show_menu(), đọc lựa chọn 1-5.
3. Gọi view_menu, checkin_menu, find_menu, baggage_stats tương ứng (bắt ValueError ở chức năng 1 và 2 để không dừng chương trình); nhập sai menu thì báo lỗi và quay lại vòng lặp; chọn 5 thì thoát.

## 3. Số lần so sánh của hai cách tìm

| Mã | Tìm tuần tự | Tìm có dừng sớm |
|---|---|---|
| DN452 | 4 | 4 |
| CA000 | 6 | 3 |
| AA000 | 6 | 1 |
| ZZ999 | 6 | 6 |

Nhận xét và Big-O:
- Dừng sớm có lợi khi mã cần tìm không có trong danh sách và nhỏ hơn một mã nào đó ở gần đầu/giữa danh sách (ví dụ AA000 chỉ mất 1 lần thay vì 6, CA000 mất 3 thay vì 6).
- Dừng sớm không tiết kiệm được bước nào khi mã có trong danh sách (cả hai đều dừng ngay khi thấy) hoặc mã lớn hơn mọi mã trong danh sách (ví dụ ZZ999 đều phải duyệt hết 6 phần tử).
- Big-O trường hợp xấu nhất của cả hai cách đều là O(n) (khi mã nằm ở cuối hoặc lớn hơn toàn bộ danh sách).

## 4. Chi phí check-in giữ thứ tự; bộ nhớ phụ của thống kê

- Chi phí check-in giữ thứ tự: Cần tối đa n bước duyệt từ đầu để kiểm tra trùng và tìm vị trí chèn (O(n)), sau đó lệnh passengers.insert(pos, ...) phải dịch các phần tử phía sau sang phải tối đa n bước (O(n)). Tổng chi phí là O(n).
- Vì sao chức năng 4 chỉ cần bộ nhớ phụ O(1): Hàm baggage_stats chỉ dùng hai biến đếm đơn lẻ là total_kg và over_count để cộng dồn trong một vòng lặp for, không tạo bất kỳ danh sách phụ nào nên bộ nhớ phụ luôn cố định O(1).
