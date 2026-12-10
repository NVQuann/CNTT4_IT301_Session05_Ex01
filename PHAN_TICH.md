# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng              | Dữ liệu nhập (kiểu)           | Kết quả in ra khi hợp lệ                                          | Thông báo trong các bẫy                                                                                  |
| ---------------------- | ----------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| 1. Xem lịch sử và điểm | Không có                      | Mỗi hóa đơn một dòng có số thứ tự, rồi `Điểm: <p> - Hạng: <hạng>` | Lịch sử rỗng: `Chưa có hóa đơn nào`                                                                      |
| 2. Thêm hóa đơn        | Số tiền (chuỗi, đổi sang int) | `Đã thêm hóa đơn <tiền>. Điểm mới: <p>`                           | Ngoài 1.000–5.000.000 hoặc không phải số nguyên: `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000` |
| 3. Đếm hóa đơn lớn     | Ngưỡng (chuỗi, đổi sang int)  | `Có <k> hóa đơn từ <ngưỡng> trở lên`                              | Không phải số nguyên dương: `Lỗi: Ngưỡng phải là số nguyên dương`; lịch sử rỗng thì k = 0                |
| 4. Hóa đơn lớn nhất    | Không có                      | `Hóa đơn lớn nhất: <tiền>`                                        | Lịch sử rỗng: `Chưa có hóa đơn nào`                                                                      |
| 5. Thoát               | Không có                      | `Cảm ơn quý khách. Hẹn gặp lại!`                                  | Menu sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hỏi lại                              |

Hóa đơn dưới 10.000đ được 0 điểm, đúng 10.000đ được 1 điểm

## 2. Luồng chương trình

1. Tạo lịch sử bằng `make_bills()`
2. Lặp: in menu, đọc lựa chọn
3. Chọn 1: in lịch sử, điểm, hạng (rỗng thì báo chưa có hóa đơn)
4. Chọn 2: nhập số tiền, hợp lệ thì thêm vào cuối và in điểm mới, sai thì in lỗi và giữ nguyên lịch sử
5. Chọn 3: nhập ngưỡng, hợp lệ thì đếm bằng `count_big`, sai thì in lỗi
6. Chọn 4: in hóa đơn lớn nhất bằng `largest` (rỗng thì báo chưa có hóa đơn)
7. Chọn 5: in lời chào rồi thoát, chọn khác thì báo lỗi menu và hỏi lại

## 3. Ba hàm đệ quy

| Hàm          | Trường hợp cơ sở                               | Bước đệ quy                                                                                                  | Vì sao dừng                                                 |
| ------------ | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------- |
| total_points | List rỗng trả 0                                | `bills[0] // 10000 + total_points(bills[1:])`                                                                | Mỗi lần gọi list ngắn đi 1 phần tử, cuối cùng về rỗng       |
| count_big    | List rỗng trả 0                                | Phần tử đầu >= ngưỡng thì `1 + count_big(bills[1:], threshold)`, ngược lại `count_big(bills[1:], threshold)` | Mỗi lần gọi list ngắn đi 1 phần tử, cuối cùng về rỗng       |
| largest      | List rỗng trả None, còn 1 phần tử trả chính nó | So `bills[0]` với `largest(bills[1:])`, lấy số lớn hơn                                                       | Mỗi lần gọi list ngắn đi 1 phần tử, cuối cùng còn 1 phần tử |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):

```
total_points([45000, 120000, 59000])
= 4 + total_points([120000, 59000])
= 4 + (12 + total_points([59000]))
= 4 + (12 + (5 + total_points([])))
= 4 + (12 + (5 + 0))
= 21
```

## 4. Hội viên có 5.000 hóa đơn

Cả ba hàm sẽ báo `RecursionError` vì cần khoảng 5.000 lời gọi lồng nhau, trong khi Python giới hạn độ sâu đệ quy mặc định khoảng 1.000, ngoài ra mỗi lần cắt `bills[1:]` còn sao chép list nên tốn thêm bộ nhớ
