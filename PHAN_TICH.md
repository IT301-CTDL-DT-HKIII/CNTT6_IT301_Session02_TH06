# Phân tích và thiết kế: sổ quỹ Circle K

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | Cách xem 1 hoặc 2 (chuỗi); nếu chọn 2 nhập thêm k (chuỗi, đổi sang số nguyên dương) | Cách 1: toàn bộ giao dịch kèm số dư sau mỗi giao dịch; Cách 2: k giao dịch gần nhất (mới nhất trước) | k không phải số nguyên dương (0, -5, abc): Lỗi: Số giao dịch phải là số nguyên dương |
| 2 | Loại THU/CHI (chuỗi, không phân biệt hoa thường); Số tiền (chuỗi, đổi sang số nguyên dương) | Đã ghi <mã>. Số dư: <tiền> | Loại sai: Lỗi: Loại giao dịch phải là THU hoặc CHI; Số tiền <= 0 hoặc không phải số nguyên: Lỗi: Số tiền phải là số nguyên dương; Chi vượt số dư: Lỗi: Không đủ tiền trong quỹ: số dư <tiền> (sổ giữ nguyên; chi bằng số dư thì được) |
| 3 (2 báo cáo) | Chọn báo cáo 1 hoặc 2 (chuỗi) | Báo cáo 1: Tổng thu: <tiền> \| Tổng chi: <tiền> \| Số dư: <tiền>; Báo cáo 2: Top 3 khoản CHI lớn nhất (bằng nhau giữ thứ tự sổ, không đổi sổ) | Chưa có khoản chi nào (khi chọn báo cáo 2): Chưa có khoản chi nào. |
| 4 | Không cần nhập thêm (chạy với n = 20.000, 40.000, 80.000) | Bảng n \| tính số dư (ms) \| getsizeof list sổ (byte) | Không có |
| Menu chính, menu phụ | Lựa chọn menu (chuỗi: 1-5 ở menu chính, 1-2 ở menu phụ) | Chuyển vào chức năng tương ứng; chọn 5 in Chốt ca với số dư <tiền>. Tạm biệt! rồi thoát | Menu phụ sai: Lựa chọn không hợp lệ.; Menu chính sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo book = make_book() để lấy bản sao 6 giao dịch mẫu từ GD001 đến GD006, quỹ đầu ca OPENING = 2.000.000đ.
2. Chạy vòng lặp while True:
   - In menu chính bằng hàm show_menu().
   - Nhập lựa chọn choice từ bàn phím:
     - Nếu chọn 1: gọi view_menu(book), hỏi cách xem (1 hoặc 2) và in sổ theo lựa chọn, báo lỗi nếu k không hợp lệ.
     - Nếu chọn 2: gọi add_menu(book), nhập loại và số tiền, gọi add_tx để thêm giao dịch; nếu gặp ValueError thì in Lỗi: <thông báo> và quay lại menu.
     - Nếu chọn 3: gọi report_menu(book), hỏi loại báo cáo (1 hoặc 2), in tổng thu chi số dư hoặc top 3 khoản chi lớn nhất.
     - Nếu chọn 4: gọi benchmark_menu(), chạy benchmark với n = 20.000, 40.000, 80.000 và in bảng kết quả.
     - Nếu chọn 5: in Chốt ca với số dư <tiền>. Tạm biệt! rồi break để thoát.
     - Nếu nhập khác 1 đến 5: in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và lặp lại.

## 3. Hai cách tính số dư từng dòng

| Cách | Số phép cộng với n giao dịch | Big-O | Ước tính với 40.000 |
|---|---|---|---|
| Cộng lại từ đầu cho mỗi dòng | n(n + 1) / 2 | O(n^2) | Khoảng 800 triệu phép tính, mất khoảng 36 giây (gấp 20.000 lần cách một lượt duyệt) |
| Một lượt duyệt | n | O(n) | Khoảng 1.81 ms (đạt yêu cầu dưới 1 giây) |

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: Python 3.14.6 (64-bit), Windows.

| n | Tính số dư (ms) | getsizeof list sổ (byte) |
|---|---|---|
| 20.000 | 0.83 | 173016 |
| 40.000 | 1.81 (x2.2) | 351064 |
| 80.000 | 3.18 (x1.8) | 711960 |

Nhận xét:
- Khi n tăng gấp đôi (từ 20.000 lên 40.000 và từ 40.000 lên 80.000), thời gian tính số dư tăng khoảng 2 lần (x2.2 và x1.8), đúng với độ phức tạp O(n).
- Kích thước getsizeof của list sổ cũng tăng khoảng 2.03 lần mỗi khi n gấp đôi (173.016 -> 351.064 -> 711.960 byte).
- sys.getsizeof(book) không tính kích thước các list con bên trong, mà chỉ đo kích thước của chính list ngoài cùng (bao gồm phần đầu của list và mảng các con trỏ trỏ tới từng giao dịch, cộng thêm phần cấp phát dự phòng).
