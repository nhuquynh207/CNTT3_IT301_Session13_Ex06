# Phân tích lỗi: làm sạch mã khuyến mãi

## 1. Chạy tay kịch bản (mã hiện tại)


| Mã đầu vào     | Sau chuẩn hóa | Kết quả mã hiện tại |
| ------------------ | --------------- | ------------------------ |
| XANH50<br | XANH50          | giữ                     |
|xanhtet|xanh tet|sai đặc tả:chưa đổi in hoa|
|GIAM20|GIAM20|Giữ|
|""|""|Chuỗi rỗng|
|"XANH50"|"XANH50"|Bị loại vì trùng với phần tử 1|
|Giam20|Giam20|Chưa đổi in hoa nên ko gộp với "GIAM20"|
|SANBAY|SANBAY|Giữ|
|""|""|Gộp với "" ở bước 4,vẫn còn chuỗi rỗng trong set|

## 2. Thứ tự của set giữa các lần chạy
- Thứ tự không giống nhau giữa các lần chạy.
- Lý do: Python dùng hash randomization (PYTHONHASHSEED) cho hash() của chuỗi (str), nên vị trí bucket trong set thay đổi theo từng tiến trình.
## 3. Thiết kế set đã gặp + list kết quả (chạy tay)
Dùng seen = set() để kiểm tra trùng ((1)) và cleaned = [] để giữ thứ tự. Chuẩn hóa bằng norm = code.strip().upper(), bỏ qua nếu rỗng hoặc đã có trong seen.
| Bước | Mã gốc | norm | seen | cleaned |
| --- | --- | --- | --- | --- |
| 1 | "XANH50" | "XANH50" | {"XANH50"} | ["XANH50"] |
| 2 | " xanhtet " | "XANHTET" | {"XANH50", "XANHTET"} | ["XANH50", "XANHTET"] |
| 3 | "GIAM20" | "GIAM20" | {"XANH50", "XANHTET", "GIAM20"} | ["XANH50", "XANHTET", "GIAM20"] |
| 4 | "" | "" | *(không đổi)* | *(không đổi)* |
| 5 | "XANH50" | "XANH50" | *(không đổi)* | *(không đổi)* |
| 6 | "Giam20 " | "GIAM20" | *(không đổi)* | *(không đổi)* |
| 7 | "SANBAY" | "SANBAY" | {"XANH50", "XANHTET", "GIAM20", "SANBAY"} | ["XANH50", "XANHTET", "GIAM20", "SANBAY"] |
| 8 | "   " | "" | *(không đổi)* | *(không đổi)* |
## 4. Chi phí của new_codes
- Mã cũ: code not in old trên list tốn O(m) mỗi lần → cả hàm tốn trung bình O(n*m).
- Sửa lại: đổi clean_codes(existing) sang set một lần trước vòng lặp (O(m)), sau đó tra code not in existing_set (O(1) trung bình) → cả hàm còn O(n + m).

## 5. Số đo khi kích thước gấp đôi
- *(Điền số giây đo thực tế trên máy của bạn cho m = n = 5.000, 10.000, 20.000)*
- Nhận xét: Khi kích thước gấp đôi, bản cũ (O(n*m)) tăng khoảng 4 lần, bản mới (O(n + m)) tăng khoảng 2 lần.

## 6. Vì sao không sắp xếp
sorted(set(...)) sắp xếp theo bảng chữ cái (ASCII), làm mất thứ tự xuất hiện lần đầu trong dữ liệu gốc (sai yêu cầu hiển thị trên ứng dụng).

## 7. Bộ nhớ phụ
- clean_codes: O(k) với k là số mã duy nhất hợp lệ.
- new_codes: O(m + n) trung bình.

## 8. Bộ dữ liệu thử


| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| --------- | -------------------- | ------------ |
| clean_codes([]) | [] | [] |
| clean_codes(["", " ", "  \t  "]) | [] | [] |
| clean_codes(["giam20", "GIAM20", " Giam20 "]) | ["GIAM20"] | ["GIAM20"] |
| new_codes(["giam20", "sanbay"], ["GIAM20", "SanBay", "DEMMUA"]) | ["DEMMUA"] | ["DEMMUA"] |
| new_codes(["XANH50", "GIAM20"], ["xanh50", " GIAM20 "]) | [] | [] |
