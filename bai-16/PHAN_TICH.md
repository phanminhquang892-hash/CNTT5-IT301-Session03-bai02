# Phân tích và thiết kế: số cách chọn hộp quà

## 1. Input / Output

| Hàm | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| choose_count_v1 | n, k kiểu int | Số cách chọn kiểu int | k = 0 hoặc k = n trả 1 nếu hợp lệ, k ngoài khoảng trả 0 |
| choose_count_v2 | n, k kiểu int | Số cách chọn kiểu int | Giống v1, xử lý được số lớn bằng số nguyên |
| prize_message | n, k kiểu int | Chuỗi thông báo số cách chọn | n <= 0 hoặc k <= 0 báo dữ liệu sai, k > n báo không đủ ô, bản đồ lớn dùng v2 |

## 2. Giải pháp 1

Ý tưởng: Xét hộp cuối, chia thành hai trường hợp chọn và không chọn rồi cộng kết quả

Ví dụ: C(5,2) = C(4,1) + C(4,2) = 4 + 6 = 10

Mã giả:

Nếu k ngoài khoảng: trả 0
Nếu k = 0 hoặc k = n: trả 1
Trả C(n-1,k-1) + C(n-1,k)

Điều kiện dừng là k ngoài khoảng, k = 0 hoặc k = n

Ghép bằng cách cộng hai kết quả nhỏ hơn

Mỗi lần gọi giảm n đi 1 nên tiến về điều kiện dừng

Độ sâu tối đa n với 0 < k < n, bộ nhớ O(n)

## 3. Giải pháp 2

Ý tưởng: Dùng quy hoạch động theo công thức Pascal, lưu một hàng bằng mảng dp và cập nhật từ phải sang trái để không ghi đè kết quả cũ

Ví dụ: Sau khi xét 5 hộp, dp = [1, 5, 10] nên có 10 cách chọn 2 hộp

Mã giả:
Nếu k ngoài khoảng: trả 0
k = min(k, n-k)
Tạo dp gồm k+1 số 0, dp[0] = 1
Với i từ 1 đến n:
    Với j từ min(i,k) giảm đến 1:
        dp[j] = dp[j] + dp[j-1]
Trả dp[k]


Không dùng đệ quy nên độ sâu ngăn xếp là O(1)

## 4. Đo thời gian và số lời gọi

| n | k | GP1 (giây) | GP2 (giây) | Số lời gọi GP1 | Số lời gọi GP2 | Số lần cập nhật dp |
|---|---|---|---|---|---|---|
| 16 | 8 | 0.001882 | 0.00000536 | 25739 | 1 | 100 |
| 18 | 9 | 0.007026 | 0.00000645 | 97239 | 1 | 126 |
| 20 | 10 | 0.026630 | 0.00000733 | 369511 | 1 | 155 |
| 22 | 11 | 0.100388 | 0.00000897 | 1410863 | 1 | 187 |

Python 3.13.5, Linux x86_64, đo bằng timeit lấy trung bình 3 lần cho GP1 và 100 lần cho GP2

Số lời gọi GP1 được kiểm tra bằng biến đếm trong hàm đệ quy tương đương, GP2 không gọi đệ quy

## 5. So sánh

| Tiêu chí | GP1 | GP2 |
|---|---|---|
| Thời gian | O(2^n) | O(n*k) |
| Bộ nhớ phụ | O(n) | O(k) |
| Kết quả đo | Chậm dần rất nhanh | Nhanh hơn nhiều |
| Dễ đọc, bảo trì | Ngắn, dễ hiểu | Cần hiểu thứ tự cập nhật dp |
| Phù hợp | Bản đồ nhỏ | Bản đồ lớn |

Big-O tính theo số phép toán số nguyên, k có thể giảm thành min(k,n-k)

Chọn GP2 cho prize_message vì không tính lặp bài toán con, không dùng đệ quy và xử lý bản đồ 300 hộp nhanh

## 6. Chạy tay 

GP1:

C(5,2)
    C(4,1)
     C(3,0) = 1
     C(3,1)
        C(2,0) = 1
        C(2,1)
        C(1,0) = 1
        C(1,1) = 1
 C(4,2)
     C(3,1) (lặp)
        C(2,0) = 1
        C(2,1) (lặp)
            C(1,0) = 1
            C(1,1) = 1
     C(3,2)
         C(2,1) (lặp)
         C(1,0) = 1
         C(1,1) = 1
         C(2,2) = 1

GP1 có 19 lời gọi, các bài toán con C(3,1), C(2,1) và một số trường hợp cơ sở bị tính lại

GP2:

| i | dp[0] | dp[1] | dp[2] |
|---|---|---|---|
| 0 | 1 | 0 | 0 |
| 1 | 1 | 1 | 0 |
| 2 | 1 | 2 | 1 |
| 3 | 1 | 3 | 3 |
| 4 | 1 | 4 | 6 |
| 5 | 1 | 5 | 10 |

GP2 cập nhật 9 ô, không tính lại bài toán con, kết quả cuối là 10
