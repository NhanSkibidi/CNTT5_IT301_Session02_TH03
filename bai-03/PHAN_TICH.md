Phân tích và thiết kế: check-in Vietjet

1. Input / Output của từng chức năng

Chức năng 1 (Xem danh sách hành khách):
- Nhập cách xem (chuỗi 1, 2 hoặc 3). Nếu chọn 2 hoặc 3 thì nhập thêm số lượng k (chuỗi đổi sang số nguyên dương).
- Khi hợp lệ: chọn 1 thì in toàn bộ danh sách theo thứ tự tăng dần mã đặt chỗ, mỗi người một dòng dạng stt. mã | tên | kg, cuối cùng in Tổng: n hành khách. Chọn 2 thì in k người đầu, chọn 3 thì in k người cuối; nếu k lớn hơn số người hiện có thì in tất cả.
- Trong các bẫy: nhập k không phải số nguyên dương (như 0, số âm, chữ, số thập phân) thì in Lỗi: Số hành khách phải là số nguyên dương. Nhập menu phụ khác 1, 2, 3 thì in Lựa chọn không hợp lệ.

Chức năng 2 (Check-in hành khách):
- Nhập mã đặt chỗ (chuỗi, cho phép gõ chữ thường hoặc thừa khoảng trắng hai đầu), họ tên (chuỗi khác rỗng), cân nặng hành lý (chuỗi đổi sang số nguyên từ 0 đến 40).
- Khi hợp lệ: chèn hành khách mới vào đúng vị trí để danh sách vẫn tăng dần theo mã (mã nhỏ nhất vào vị trí 1, lớn nhất vào cuối), in Đã check-in mã ở vị trí i/n.
- Trong các bẫy: mã sai định dạng (không đúng 2 chữ cái rồi 3 chữ số) in Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số; mã đã tồn tại in Lỗi: Mã đặt chỗ MÃ đã check-in; họ tên bỏ trống in Lỗi: Họ tên không được để trống; hành lý ngoài khoảng 0-40 hoặc không phải số nguyên in Lỗi: Hành lý phải là số nguyên từ 0 đến 40 kg. Danh sách giữ nguyên khi có bất kỳ lỗi nào.

Chức năng 3 (Tra cứu mã đặt chỗ):
- Nhập cách tìm (1 là tìm tuần tự, 2 là tìm có dừng sớm) và mã đặt chỗ cần tìm (chuỗi 2 chữ cái + 3 chữ số).
- Khi hợp lệ: nếu thấy thì in tên cách tìm: mã | tên | kg (so sánh s mã). Nếu không thấy thì in tên cách tìm: không có mã (so sánh s mã).
- Trong các bẫy: menu phụ khác 1, 2 thì in Lựa chọn không hợp lệ. Mã nhập vào sai định dạng thì in Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số.

Chức năng 4 (Thống kê hành lý):
- Không cần nhập thêm dữ liệu đầu vào, dùng trực tiếp danh sách hành khách hiện tại.
- Kết quả in ra: Tổng hành lý: tổng kg. Vượt 20 kg: số người hành khách. Nếu danh sách rỗng thì tổng là 0 kg và vượt 20 kg là 0 hành khách.

Chức năng 5 và menu chính:
- Nhập lựa chọn menu chính (chuỗi 1 đến 5). Chọn 5 thì in Đóng quầy check-in. Chúc chuyến bay tốt đẹp! rồi dừng chương trình.
- Bẫy menu chính: gõ ngoài 1-5 thì in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và quay lại hỏi tiếp, không bao giờ bị văng lỗi.

2. Luồng chương trình

Bước 1: Khởi tạo danh sách hành khách từ make_passengers() gồm 6 khách mẫu đã xếp tăng dần theo mã.
Bước 2: Lặp vô hạn: in menu chính gồm 5 lựa chọn và đọc lựa chọn của người dùng.
Bước 3: Nếu chọn 1 thì vào menu phụ xem danh sách (toàn bộ, k đầu hoặc k cuối).
Bước 4: Nếu chọn 2 thì đọc mã, tên, hành lý, kiểm tra hợp lệ rồi chèn vào đúng chỗ để giữ thứ tự tăng dần; nếu sai thì báo lỗi và giữ nguyên danh sách.
Bước 5: Nếu chọn 3 thì vào menu phụ chọn tìm tuần tự hoặc tìm có dừng sớm, chuẩn hóa mã và in kết quả cùng số lần so sánh.
Bước 6: Nếu chọn 4 thì duyệt một lượt tính tổng kg và đếm khách vượt 20 kg rồi in ra.
Bước 7: Nếu chọn 5 thì in câu chào kết thúc và thoát vòng lặp.
Bước 8: Nếu gõ sai lựa chọn thì in thông báo lỗi rồi quay lại Bước 2.

3. Số lần so sánh của hai cách tìm trên 6 hành khách mẫu (AB123, BK207, CK310, DN452, HV518, QT609)

- Mã DN452: Tìm tuần tự so sánh 4 mã (AB123, BK207, CK310, DN452 thì gặp). Tìm có dừng sớm cũng so sánh 4 mã.
- Mã CA000: Tìm tuần tự so sánh 6 mã (duyệt hết cả danh sách mới kết luận không có). Tìm có dừng sớm so sánh 3 mã (xét AB123, BK207, đến CK310 thấy CK310 lớn hơn CA000 nên dừng ngay).
- Mã AA000: Tìm tuần tự so sánh 6 mã. Tìm có dừng sớm chỉ so sánh 1 mã (ngay phần tử đầu AB123 đã lớn hơn AA000 nên dừng luôn).
- Mã ZZ999: Tìm tuần tự so sánh 6 mã. Tìm có dừng sớm cũng phải so sánh 6 mã (vì mọi mã trong danh sách đều nhỏ hơn ZZ999 nên không dừng sớm được).

Nhận xét và Big-O:
- Tìm có dừng sớm có lợi khi mã cần tìm không có trong danh sách và nhỏ hơn nhiều mã đứng sau, đặc biệt là nhỏ hơn các mã ở đầu danh sách (như AA000 hay CA000).
- Tìm có dừng sớm không tiết kiệm được bước nào so với tìm tuần tự khi mã cần tìm thực sự có trong danh sách (cả hai đều dừng ngay lúc gặp), hoặc khi mã không có nhưng lớn hơn tất cả các mã hiện có (như ZZ999 phải đi tới cuối danh sách).
- Độ phức tạp Big-O trường hợp xấu nhất của cả hai cách đều là O(n), vì trong tình huống xấu nhất (tìm phần tử cuối hoặc tìm mã lớn hơn mọi phần tử trong danh sách) đều phải duyệt qua toàn bộ n hành khách.

4. Chi phí check-in giữ thứ tự và bộ nhớ phụ của thống kê

Chi phí check-in giữ thứ tự theo n:
- Đầu tiên hàm kiểm tra trùng mã và tìm vị trí chèn mất tối đa n bước duyệt (O(n)).
- Khi đã có vị trí cần chèn, thao tác chèn vào list của Python (passengers.insert) phải dời toàn bộ các phần tử từ vị trí đó về sau sang phải 1 ô; xấu nhất khi chèn vào đầu danh sách (vị trí 0) phải dời cả n phần tử, tốn O(n).
- Tổng chi phí thời gian cho một lượt check-in giữ thứ tự là O(n) + O(n) = O(n).

Bộ nhớ phụ của chức năng 4 (thống kê hành lý):
- Chỉ dùng 2 biến đếm số nguyên cố định (tổng kg và số người vượt 20 kg) rồi duyệt một vòng lặp qua danh sách hành khách, không tạo thêm list hay cấu trúc dữ liệu phụ nào có kích thước phụ thuộc vào n.
- Vì lượng bộ nhớ dùng thêm luôn không đổi dù danh sách có 6 người hay 600.000 người, bộ nhớ phụ là O(1).
