# Phân tích lỗi: số dư tiết kiệm online

## 1. Chạy tay balance_after(10000000, 6, 3)

| Tầng (years) | Giá trị trả về | Lãi được tính trên                               |
|--------------|----------------|--------------------------------------------------|
| 1            |10.600.000      |10.000.000                                        |
| 2            |11.200.000      |10.000.000                                        |
| 3            |11.800.000      |10.000.000                                        |

Lãi mỗi năm được tính trên số tiền gốc ban đầu là 10.000.000 không phải là số dư năm trước
Vì sao năm 1 vẫn đúng:Ở năm đầu tiên thì số dư đầu năm thì bằng số tiền gốc ban đầu nên là cách tính lãi đơn và lãi kép cho kết quả giống nhau

## 2. Phần ghép đúng

prev = balance_after(principal, rate, years - 1)
return prev + prev * rate // 100
Kiểm tra lại với 3 năm:

| Năm | Số dư đầu năm | Tiền lãi | Số dư cuối năm |
|-----|---------------|----------|----------------|
| 1   | 10.000.000    | 600.000  | 10.600.000     |
| 2   | 10.600.000    | 636.000  | 11.236.000     |
| 3   | 11.236.000    | 674.160  | 11.910.160     |

## 3. years = 0 và cơ sở đúng

Khi truyền years = 0 thì lời gọi tiếp theo là balance_after(10000000, 6, -1)
Vì years cứ tiếp tục giảm mà không thể quay về years = 1 nên sẽ bị Recursion Error
Cách sửa trường hợp cơ sở sai thành đúng:
if years == 0:
    return principal

## 4. Chạy tay history(10000000, 6, 2)

| Tầng (years) | Quá trình xử lý                       | Giá trị trả về |
|--------------|---------------------------------------|----------------|
| 0            |Trả về danh sách ban đấu               |10.000.000      |
| 1            |Thêm 10.600.000 vào list bằng append() |None            |
| 2            |Gọi append() trên None                 |AttributeError  |

Tầng years = 1 trả về None vì append chỉ thêm phần tử vào danh sách nhưng chưa trả về
Tầng years = 2 nhận được None từ tầng years = 1 nên khi append() vào thì gây ra AttributeError

## 5. history sau khi sửa; số lời gọi

Cần lưu danh sách trả về từ lời gọi đệ quy vào 1 biến, sau đó thì dùng append() để thêm số dư trả và trả về danh sách đó
Nếu gọi lại hàm balance_after() tại mỗi tầng của history() thì sau khi sửa trường hợp cơ sở của balance_after thì số lời gọi là:

| Tầng history | Số lời gọi balance_after |
|--------------|--------------------------|
| 1            |2                         |
| 2            |3                         |
| 3            |4                         |
| ...          |...                       |
| n            |n + 1                     |

Tổng số lời gọi: T(n) = 2 + 3 + 4 + ... + (n-1) = n(n+3) / 2 --> Độ phức tạp là O(n^2)
Có thể tối ưu bằng cách lấy phần tử cuối cùng của danh sách lịch sử làm số dư đầu năm tiếp theo:
Cụ thể:
lst = history(principal, rate, years - 1)
balance = lst[-1]
lst.append(balance + balance * rate // 100)
return lst
Cách này không cần gọi lại balance_after()
Với years = n, chỉ cần n lời gọi đệ quy của history (n + 1 nếu tính cả lời gọi ban đầu).
Độ phức tạp sau khi tối ưu là O(n).

## 6. Làm tròn từng năm và làm tròn ở cuối

| Số tiền | Lãi suất | Số năm | Làm tròn từng năm | Làm tròn ở cuối |
|---------|----------|--------|-------------------|-----------------|
|999      |7%        |2       |1142               |1143             |

Làm tròn từng năm:

- Năm 1: 999 + 999 * 7 // 100 = 1068
- Năm 2: 1068 + 1068 * 7 // 100 = 1142
Làm tròn ở cuối:
- Năm 1: 999 × 1,07 = 1068,93
- Năm 2: 1068,93 × 1,07 = 1143,7551
- Làm tròn xuống: 1143 đồng.
