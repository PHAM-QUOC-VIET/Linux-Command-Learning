## Linux-Command-Learning
### 1. `ls` command
#### Group 1: Common options
**`-l` (long format):** Hiển thị danh sách dạng chi tiết gồm các thông tin: quyền truy cập, số lượng link, chủ sở hữu, nhóm, kích thước tệp và lần sửa đổi gần nhất.
**`-a` (all):** Hiển thị tất cả các tệp và thư mục bao gồm tệp ẩn
**`-h` (human-readable):** Hiển thị kích thước tệp dễ đọc

#### Group 2: Nhóm sắp xếp (sorting)
**`-t` (time):** Sắp xếp theo thời gian sửa đổi mới nhất lên đầu.
**`-r` (reverse):** Đảo ngược thứ tự sắp xếp.
**`-s` (size):** Sắp xếp theo kích thước giảm dần

#### Group 3: Nhóm hiển thị & cấu trúc
**`-R` (Recursive):** Hiển thị đệ quy - liệt kê cả nội dung của tất cả các thư mục bên trong.
**`-1`:** Hiển thị mỗi tệp/thư mục trên 1 dòng
**`-F` (Classify):** Thêm kí tự nhận diện vào cuối tên
**`-d` (Directory):** Chỉ hiển thị thông tin của chính thư mục đó thay vì liệt kê nội dung bên trong nó

### 2. `pwd` command
- Show current directory path

### 3. `cd` command
- Change directory

### 4. `locate` command
- Search files by name
- syntax: 
    ```bash
    locate [tham_số] [tên_file_hoặc_từ_khóa]
    ```
- Các tham số hay dùng:
    **`-i` (ignore-case: không phân biệt hoa/thường):** 
    ```bash
    locate -i README.md
    # Returns: readme.md, Readme.md, README.md
    ```
    **`-n` Giới hạn số lượng kết quả trả về**
    ```bash
    locate -n 5 ".log"
    ```
    **`-c` Chỉ đếm số lượng kết quả**
    ```bash
    locate -c ".txt"
    ```
    **`-e` Chỉ hiển thị các file còn tồn tại**
    ```bash
    locate -e my_old_file.txt
    ```
    **`Tự động áp dụng Regex`**
    ```bash
    # Tìm tất cả file kết thúc bằng .png nằm trong thư mục Images 
    locate "*/Images/*.png"
    ```


