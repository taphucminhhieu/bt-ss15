# Phân tích lỗi: làm sạch mã khuyến mãi

## 1. Chạy tay kịch bản (mã hiện tại)

Mã hiện tại dùng `code.strip()` nhưng chưa đổi sang chữ in hoa và chưa bỏ mã rỗng. Sau đó dùng `set`, nên mất thứ tự xuất hiện.


| Mã đầu vào | Sau chuẩn hóa | Kết quả mã hiện tại                                     |
| -------------- | --------------- | ------------------------------------------------------------ |
| `XANH50`     | `XANH50`      | Giữ                                                         |
| `xanhtet`    | `xanhtet`     | Giữ, sai vì chưa in hoa                                   |
| `GIAM20`     | `GIAM20`      | Giữ                                                         |
| `""`         | `""`          | Giữ, sai vì mã rỗng                                      |
| `XANH50`     | `XANH50`      | Bị trùng nên set chỉ giữ một                           |
| `Giam20 `    | `Giam20`      | Giữ, sai vì trùng với`GIAM20`nhưng khác hoa thường |
| `SANBAY`     | `SANBAY`      | Giữ                                                         |
| `"   "`      | `""`          | Giữ, sai vì mã rỗng                                      |

## 2. Thứ tự của set giữa các lần chạy

Chạy ba lần có thể cho thứ tự khác nhau; set không đảm bảo thứ tự chèn. Python ngẫu nhiên hóa hash của chuỗi giữa các tiến trình. Vì vậy `hash("XANH50")` có thể có giá trị khác giữa các lần chạy chương trình, ảnh hưởng thứ tự duyệt set. Trong cùng một tiến trình, thứ tự có thể trông ổn định nhưng không nên dựa vào nó.

## 3. Thiết kế set đã gặp + list kết quả (chạy tay)



| Mã đầu vào | Sau chuẩn hóa | seen sau xử lý                              | result sau xử lý                            |
| -------------- | --------------- | --------------------------------------------- | --------------------------------------------- |
| `XANH50`     | `XANH50`      | `{"XANH50"}`                                | `["XANH50"]`                                |
| `xanhtet`    | `XANHTET`     | `{"XANH50", "XANHTET"}`                     | `["XANH50", "XANHTET"]`                     |
| `GIAM20`     | `GIAM20`      | `{"XANH50", "XANHTET", "GIAM20"}`           | `["XANH50", "XANHTET", "GIAM20"]`           |
| `""`         | `""`          | Không đổi                                  | Không đổi                                  |
| `XANH50`     | `XANH50`      | Không đổi                                  | Không đổi                                  |
| `Giam20 `    | `GIAM20`      | Không đổi                                  | Không đổi                                  |
| `SANBAY`     | `SANBAY`      | `{"XANH50", "XANHTET", "GIAM20", "SANBAY"}` | `["XANH50", "XANHTET", "GIAM20", "SANBAY"]` |
| `"   "`      | `""`          | Không đổi                                  | Không đổi                                  |

## 4. Chi phí của new_codes

Với `old` là list có `m` mã, phép `code not in old` cần duyệt tối đa `m` phần tử, nên có độ phức tạp O(m). Với `n` mã incoming, phần kiểm tra thành O(nm); thêm chi phí làm sạch hai danh sách, độ phức tạp tổng vẫn là O(nm) trong trường hợp tổng quát.

Sau khi sửa, làm sạch existing và chuyển sang set một lần. Kiểm tra một mã trong set có độ phức tạp trung bình O(1). Làm sạch existing tốn O(m), làm sạch incoming tốn O(n), và tra cứu incoming trung bình O(n). Tổng trung bình là O(n + m).

## 5. Số đo khi kích thước gấp đôi



| Kích thước m = n | Mã cũ (giây)                    | Mã mới (giây)                   | Mức tăng khi gấp đôi                       |
| ------------------- | ---------------------------------- | ---------------------------------- | ----------------------------------------------- |
| 5.000               | Chưa đo trên máy người dùng | Chưa đo trên máy người dùng | Mốc đầu                                      |
| 10.000              | Chưa đo trên máy người dùng | Chưa đo trên máy người dùng | Mã cũ khoảng 4 lần; mã mới khoảng 2 lần |
| 20.000              | Chưa đo trên máy người dùng | Chưa đo trên máy người dùng | Mã cũ khoảng 4 lần; mã mới khoảng 2 lần |

Lý thuyết: mã cũ O(n*m), khi cả hai kích thước cùng gấp đôi thì lượng công việc xấp xỉ gấp 4. Mã mới O(n+m), khi cả hai cùng gấp đôi thì lượng công việc xấp xỉ gấp 2.

## 6. Vì sao không sắp xếp

Sắp xếp set theo bảng chữ cái sẽ tạo thứ tự theo giá trị mã, không phải thứ tự xuất hiện lần đầu trong danh sách đầu vào. Đặc tả yêu cầu giữ thứ tự nhập để hiển thị đúng trên ứng dụng, nên phải dùng list kết quả kết hợp set đã gặp.

## 7. Bộ nhớ phụ

- clean_codes: set seen và list result chứa tối đa k mã duy nhất. Bộ nhớ phụ O(k), tối đa O(n).
- new_codes: set mã cũ có tối đa m mã, list kết quả có tối đa n mã; các list làm sạch cũng cần lưu mã. Tổng bộ nhớ phụ O(m+n).

## 8. Bộ dữ liệu thử



| Dữ liệu                                                                                            | Kết quả mong đợi | Sau khi sửa |
| ---------------------------------------------------------------------------------------------------- | -------------------- | ------------ |
| Đợt rỗng:`[]`                                                                                   | `[]`               | Đạt        |
| Chỉ mã rỗng/khoảng trắng:`["", "  ", ""]`                                                     | `[]`               | Đạt        |
| Cùng một mã viết ba kiểu:`["giam20", " GIAM20 ", "Giam20"]`                                   | `["GIAM20"]`       | Đạt        |
| Mã mới trùng mã cũ khác hoa thường: existing`["giam20"]`, incoming`["GIAM20", "DEMMUA"]` | `["DEMMUA"]`       | Đạt        |
| Đợt không có mã mới: existing`["A", "b"]`, incoming`[" a ", "B", "b"]`                     | `[]`               | Đạt        |
