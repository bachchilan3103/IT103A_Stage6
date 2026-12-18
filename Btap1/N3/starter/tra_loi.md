## 1. Quy tắc định dạng tiêu đề
- Bộ chọn: `h1, h2`
- Số phần tử khớp: 3 phần tử.
- Giải thích: Sử dụng bộ chọn nhóm để áp dụng chung font chữ Tahoma và màu xanh cho các tiêu đề. Không dùng bộ chọn `*` vì sẽ ảnh hưởng đến những phần tử khác trên trang.

## 2. Quy tắc định dạng mốc giờ
- Bộ chọn: `.schedule > li`
- Số phần tử khớp: 4 phần tử.
- Giải thích: Sử dụng dấu `>` để chọn các thẻ `li` nằm trực tiếp trong danh sách lịch thi đấu. Không dùng `.schedule li` vì sẽ chọn luôn cả các trận đấu bên trong.

## 3. Quy tắc định dạng các trận đấu
- Bộ chọn: `.schedule li li`
- Số phần tử khớp: 4 phần tử.
- Giải thích: Sử dụng bộ chọn hậu duệ để chọn các thẻ `li` nằm bên trong các thẻ `li` của lịch thi đấu. Không dùng bộ chọn `li` vì sẽ làm thay đổi cả danh sách giải thưởng và lưu ý.

## 4. Kết quả kiểm tra
| Nội dung | font-weight | color |
| 7 giờ 30: Kéo co | 700 | rgb(27, 79, 114) |
| Tổ 1 gặp Tổ 2 | 400 | rgb(61, 61, 61) |
| Đội nhất kéo co... | 400 | rgb(0, 0, 0) |

