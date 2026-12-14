# Phân tích và thiết kế: mẫu in Sapo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Xem các mẫu in) | Không có dữ liệu nhập | In từng mẫu đánh số từ 1: `<i>. <mẫu>` | Danh sách rỗng không in dòng nào, không lỗi |
| 2 (Thêm mẫu in) | Chuỗi mẫu in (`str`, bỏ khoảng trắng hai đầu, dài 1..200 ký tự) | Chỉ thêm khi cân bằng ngoặc & đóng đủ nháy kép; in `Đã thêm mẫu <n>.` | Rỗng hoặc > 200 ký tự: `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự`. Sai ngoặc/nháy kép: `Lỗi: <thông báo lỗi đầu tiên của check_template>`. Danh sách giữ nguyên |
| 3 (Kiểm tra một mẫu — 2 cách) | Chọn cách (`str`: `"1"` đúng/sai, `"2"` chi tiết lỗi), rồi nhập mẫu in (`str`) | Cách `1`: `Hợp lệ` hoặc `Không hợp lệ`. Cách `2`: `Hợp lệ` hoặc thông báo lỗi đầu tiên kèm vị trí (đếm từ 1) | Ngoặc trong `"..."` bỏ qua (`"{" "}"` -> `Hợp lệ`); `([)]` báo vị trí 3; `a)(` báo vị trí 2 (lỗi đầu tiên); `{[(` báo vị trí 3 (ngoặc mở gần cuối nhất); nháy kép chưa đóng báo vị trí mở nháy kép. Rỗng/>200 ký tự báo lỗi `clean`. Menu phụ sai: `Lựa chọn không hợp lệ.` |
| Menu chính, menu phụ | Lựa chọn menu chính (`str`: `"1"`..`"4"`), menu phụ (`str`) | Thực thi chức năng tương ứng; chọn `"4"` in `Đã lưu các mẫu in. Tạm biệt!` và thoát | Menu chính ngoài `"1"`..`"4"`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` Menu phụ sai: `Lựa chọn không hợp lệ.` Chương trình không dừng vì lỗi |

## 2. Luồng chương trình

```text
Khởi tạo templates = make_templates()

Lặp vô hạn:
    Hiển thị menu chính (1..4)
    Đọc choice = input("Chọn chức năng (1-4): ").strip()

    Nếu choice == "1":
        In từng mẫu trong templates đánh số từ 1

    Ngược lại nếu choice == "2":
        Đọc raw_text -> gọi add_template(templates, raw_text)
        (bên trong: clean -> check_template; lỗi báo ValueError)
        Nếu lỗi -> in "Lỗi: <thông báo>"
        Ngược lại -> in "Đã thêm mẫu <len(templates)>."

    Ngược lại nếu choice == "3":
        Hiển thị menu phụ (1: Chỉ báo đúng/sai, 2: Chi tiết lỗi)
        Đọc sub_choice; nếu không thuộc {"1", "2"} -> in "Lựa chọn không hợp lệ." và quay lại
        Đọc raw_text -> gọi clean(raw_text); nếu lỗi -> in "Lỗi: <thông báo>"
        Nếu sub_choice == "1" -> in "Hợp lệ" nếu is_balanced(cleaned) ngược lại "Không hợp lệ"
        Ngược lại -> gọi err = check_template(cleaned); in "Hợp lệ" nếu err là None ngược lại in err

    Ngược lại nếu choice == "4":
        In "Đã lưu các mẫu in. Tạm biệt!"
        Thoát vòng lặp

    Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4."
```

## 3. Chạy tay check_template

Chạy tay trên `Giảm (10%]` (vị trí `(` là 6, `]` là 10) và `([)]`:

| Mẫu | Ký tự (vị trí) | Ngăn xếp (đáy -> đỉnh) | Kết luận |
|---|---|---|---|
| `Giảm (10%]` | `(` (vị trí 6) | `[('(', 6)]` | Đẩy `('(', 6)` lên đỉnh |
| `Giảm (10%]` | `]` (vị trí 10) | `[]` (lấy `('(', 6)` ra so sánh) | `']'` cần `'['` nhưng đỉnh là `'('` ở vị trí 6 -> trả **`Vị trí 10: dấu ']' không khớp với '(' ở vị trí 6`** |
| `([)]` | `(` (vị trí 1) | `[('(', 1)]` | Đẩy `('(', 1)` lên đỉnh |
| `([)]` | `[` (vị trí 2) | `[('(', 1), ('[', 2)]` | Đẩy `('[', 2)` lên đỉnh |
| `([)]` | `)` (vị trí 3) | `[('(', 1)]` (lấy `('[', 2)` ra so sánh) | `')'` cần `'('` nhưng đỉnh là `'['` ở vị trí 2 -> trả **`Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2`** |

## 4. Big-O, bộ nhớ

- **Vì sao chỉ đếm số ngoặc mở/đóng là không đủ:**
  - Nếu chỉ đếm số lượng từng loại ngoặc, chuỗi `([)]` có 1 `(`, 1 `)`, 1 `[`, 1 `]` (bằng nhau về số lượng) nhưng **sai thứ tự lồng nhau** (`]` phải đóng trước `)`). Tương tự, `)(` có 1 `(` và 1 `)` nhưng đóng trước khi mở.
  - Cần ngăn xếp (LIFO) để đảm bảo ngoặc mở **gần nhất** phải được đóng **đầu tiên**.
- **Độ phức tạp thời gian theo độ dài mẫu `n = len(text)`:**
  - `check_template(text)` và `is_balanced(text)`: **`O(n)`** — duyệt chuỗi đúng 1 lượt từ trái sang phải; mỗi ký tự ngoặc tối đa được `push` 1 lần và `pop` 1 lần, cả `push`/`pop`/`peek`/`is_empty`/`size` của `LinkedStack` đều là **`O(1)`**.
- **Bộ nhớ ngăn xếp nhiều nhất khi nào:**
  - Bộ nhớ phụ của ngăn xếp là **`O(n)`**, đạt mức lớn nhất (đúng `n` nút trong `LinkedStack`) khi toàn bộ `n` ký tự trong chuỗi đều là dấu ngoặc mở chưa đóng (ví dụ `"((((...("` hoặc `"{[({[("` dài `n` ký tự).
