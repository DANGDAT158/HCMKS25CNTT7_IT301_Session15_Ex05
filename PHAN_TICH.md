# Phân tích lỗi: đếm chuyến tính thưởng

## 1. Chạy tay kịch bản (mã hiện tại)

| Dòng nhật ký | counts sau dòng |
|---|---|
| 1 – `'TX1001'` | `{'TX1001': 2}` |
| 2 – `'TX1002'` | `{'TX1001': 2, 'TX1002': 2}` |
| 3 – `'tx1001 '` | `{'TX1001': 2, 'TX1002': 2, 'tx1001 ': 2}` |
| 4 – `'TX1003'` | `{'TX1001': 2, 'TX1002': 2, 'tx1001 ': 2, 'TX1003': 2}` |
| 5 – `'TX1001'` | `{'TX1001': 3, 'TX1002': 2, 'tx1001 ': 2, 'TX1003': 2}` |
| 6 – `' TX1002'` | `{'TX1001': 3, 'TX1002': 2, 'tx1001 ': 2, 'TX1003': 2, ' TX1002': 2}` |
| 7 – `'TX1004'` | `{'TX1001': 3, 'TX1002': 2, 'tx1001 ': 2, 'TX1003': 2, ' TX1002': 2, 'TX1004': 2}` |
| 8 – `'TX1001'` | `{'TX1001': 4, 'TX1002': 2, 'tx1001 ': 2, 'TX1003': 2, ' TX1002': 2, 'TX1004': 2}` |

## 2. Lỗi đếm lần đầu
`counts.get(code, 1) + 1` lấy mặc định 1 khi chưa có khóa, cộng 1 thành 2. Sửa thành `counts.get(code, 0) + 1`.

## 3. Chi phí của in list(counts)
Tạo list mất O(k), tìm trong list tối đa k phép so sánh, tổng O(k) mỗi vòng. Cả hàm O(n*k) trong trường hợp xấu, với k tỉ lệ n là O(n²). Có thể dùng `if code in counts` với O(1) trung bình, nhưng không cần if vì get xử lý cả hai trường hợp. Sau sửa O(n) trung bình (mã có độ dài giới hạn).

## 4. Số đo khi n gấp đôi
Đo bằng time.perf_counter(), mỗi kích thước một lần, không tính thời gian tạo log, k=n/5.

| n | Mã cũ (giây) | Mã mới (giây) |
|---:|---:|---:|
| 10000 | 0.131870 | 0.001430 |
| 20000 | 0.705625 | 0.002224 |
| 40000 | 2.853052 | 0.005701 |
| 200000 | Không đo | 0.029440 |

Mã cũ tăng 5.35 và 4.04 lần; mã mới tăng 1.56 và 2.56 lần. Lý thuyết tương ứng khoảng 4 và 2 lần; số đo có thể dao động theo máy.

## 5. Chuẩn hóa ở đâu
Gọi normalize trước khi tra hoặc ghi dict. Nếu chỉ chuẩn hóa khi in, các khóa khác cách viết vẫn được đếm riêng, có thể trùng tên khi hiển thị hoặc ghi đè số chuyến nếu tạo dict mới.

## 6. Thứ tự khóa
TX1001, TX1002, TX1003, TX1004. Dict giữ thứ tự thêm khóa; cập nhật giá trị không đổi vị trí. drivers_reaching duyệt theo thứ tự đó và lọc bằng >= target nên không cần sắp xếp.

## 7. Bộ nhớ phụ
O(k) cho dict kết quả, O(1) bộ nhớ làm việc ngoài kết quả (mã có độ dài giới hạn). Lưu số đếm theo từng tài xế giúp tránh duyệt lại nhật ký hoặc tạo list khóa liên tục. Chi phí O(k) đáng đổi lấy tốc độ O(n) trung bình; bản cũ cũng cần dict và còn tạo list tạm.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| `[]`, target=2 | `{}`, `[]` | `{}`, `[]` |
| `['TX1001']`, target=2 | `{'TX1001': 1}`, `[]` | `{'TX1001': 1}`, `[]` |
| `['TX1001', 'tx1001 ', ' Tx1001']`, target=2 | `{'TX1001': 3}`, `['TX1001']` | `{'TX1001': 3}`, `['TX1001']` |
| `['TX1002', 'TX1002']`, target=2 | `{'TX1002': 2}`, `['TX1002']` | `{'TX1002': 2}`, `['TX1002']` |
| `['TX1001', 'TX1002']`, target=2 | `{'TX1001': 1, 'TX1002': 1}`, `[]` | `{'TX1001': 1, 'TX1002': 1}`, `[]` |
