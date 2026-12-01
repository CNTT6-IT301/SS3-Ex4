# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | Chọn cách xem: chuỗi "1" hoặc "2" | "1": các dòng `số thứ tự. mã \| tên \| doanh số triệu` theo thứ tự bảng; "2": cùng dạng nhưng xếp doanh số giảm dần, bằng nhau giữ thứ tự bảng | Bảng rỗng: `Chưa có nhân viên nào.`; chọn sai: `Lựa chọn không hợp lệ.` |
| 2 (2 thao tác) | Thao tác "1" hoặc "2"; mã (chuỗi); doanh số đơn mới (chuỗi, đổi sang số nguyên dương) | Cộng: `Đã cập nhật: NV05 \| Đỗ Khoa \| 85 triệu`; xóa: `Đã xóa NV03 - Lê Phong. Còn 4 nhân viên.` | Mã không có: `Lỗi: Không có nhân viên <MÃ>`; doanh số sai: `Lỗi: Doanh số phải là số nguyên dương` (bảng giữ nguyên); chọn sai: `Lựa chọn không hợp lệ.` |
| 3 | Không nhập | `Cao nhất: ...` và `Thấp nhất: ...`; bằng nhau lấy người đứng trước | Bảng rỗng: `Chưa có nhân viên nào.` |
| 4 (2 thống kê) | Thống kê "1" hoặc "2"; ngưỡng KPI (chuỗi, đổi sang số nguyên dương) | "1": `Đạt KPI 100 triệu: 2/5 nhân viên.`; "2": `Doanh số trung bình: 104,0 triệu.` | Bảng rỗng: `Chưa có nhân viên nào.` (không chia cho 0); ngưỡng sai: `Lỗi: Ngưỡng KPI phải là số nguyên dương`; chọn sai: `Lựa chọn không hợp lệ.` |
| Menu chính, menu phụ | Chuỗi lựa chọn | Chạy chức năng 1-4; "5" in `Đã chốt bảng doanh số. Tạm biệt!` rồi thoát | Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`; menu phụ sai: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

```
staff = make_staff()
lặp mãi:
    in menu chính, đọc lựa chọn
    "1": nếu bảng rỗng in "Chưa có nhân viên nào."
         ngược lại hỏi cách xem: 1 in staff, 2 in ranking(staff), khác thì báo sai
    "2": hỏi thao tác:
         1: hỏi mã, hỏi doanh số, add_sales; bắt ValueError thì in "Lỗi: ..."
         2: hỏi mã, remove_staff; bắt ValueError thì in "Lỗi: ..."
         khác: báo sai
    "3": best, worst = best_and_worst(staff)
         nếu best là None in "Chưa có nhân viên nào.", ngược lại in 2 dòng
    "4": nếu bảng rỗng in "Chưa có nhân viên nào."
         ngược lại hỏi thống kê: 1 hỏi ngưỡng, count_kpi (bắt ValueError); 2 average_sales, đổi dấu chấm thành dấu phẩy
    "5": in lời tạm biệt, thoát vòng lặp
    khác: in thông báo menu chính sai
```

## 3. Xếp hạng: sort() hay sorted()

| | `staff.sort()` | `sorted(staff)` |
|---|---|---|
| Thứ tự bảng gốc | Bị thay đổi (sắp xếp tại chỗ) | Giữ nguyên, trả về list mới |
| Bộ nhớ phụ | O(1) thêm (không tính bộ nhớ của thuật toán sort) | O(n) cho list mới |

Chọn `sorted(staff, key=sales_of, reverse=True)`. Lý do: bảng gốc dùng để chấm công, thứ tự không được đổi, nên cần list mới; đổi lại tốn thêm O(n) bộ nhớ nhưng chỉ chứa tham chiếu. `sorted` ổn định (kể cả khi `reverse=True`) nên doanh số bằng nhau vẫn giữ thứ tự trong bảng.

## 4. Cao nhất và thấp nhất trong một lượt

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---|---|
| Một lượt duyệt | O(n) | O(1) (chỉ 2 biến `best`, `worst`) |
| Sắp xếp rồi lấy đầu, cuối | O(n log n) | O(n) nếu dùng `sorted`, O(1) nếu dùng `sort` (nhưng đổi thứ tự bảng) |

Một lượt duyệt nhanh hơn và không tốn bộ nhớ, phù hợp hàng trăm nghìn nhân viên. So sánh bằng dấu `>` và `<` (không dùng `>=`, `<=`) nên khi bằng nhau vẫn giữ người đứng trước.
