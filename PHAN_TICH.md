# Phân tích lỗi: chia lô đơn hàng cho kho

## 1. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên

Kiểu dữ liệu của batch / 2: float
Biểu thức chia đôi làm tròn lên: (batch + 1) // 2

## 2. Chạy tay 1.000 đơn, sức chứa 500

| Lượt | batch trước | Điều kiện batch >= capacity | batch sau |
| ---- | ----------- | --------------------------- | --------- |
| 1    | 1000        | 1000 >= 500                 | 500       |
| 2    | 500         | 500 >= 500                  | 250       |

Cách sửa điều kiện: Sửa thành batch > câpcity

## 3. Vì sao capacity = 0 làm vòng lặp không dừng

| Lượt   | batch   |
| ------ | ------- |
| 1      | 50      |
| 2      | 25      |
| 3      | 13      |
| 4      | 7       |
| 5      | 4       |
| 6      | 2       |
| 7      | 1       |
| 8      | 1       |
| ...... | ....... |
| n      | 1       |

Kiểm tra cần thêm trước vòng lặp: capacity <= 0

## 4. Số lần chia đôi theo n

| n         | Số lần chia |
| --------- | ----------- |
| 1.000     | 1           |
| 10.000    | 5           |
| 100.000   | 8           |
| 1.000.000 | 11          |

## 5. Vì sao là O(log n)

Mỗi bước lặp chia đôi kích thước bài toán

## 6. Ước lượng với 8.000.000 đơn

Ước lượng với 8.000.000 đơn: 14 lần
