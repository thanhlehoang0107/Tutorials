# Hướng dẫn Terminal Commands

<u>Version:</u> 1.0.0  
<u>Author:</u> ThanhRòm  
<u>Release Date:</u> 2025-12-17

## 📋**GIỚI THIỆU**

Tổng hợp lệnh terminal thường dùng cho PowerShell (Windows) và Bash (Linux/macOS).

---

## 📁**THAO TÁC VỚI THƯ MỤC**

### Xem thư mục hiện tại

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `pwd` | `pwd` | In đường dẫn hiện tại |
| `Get-Location` | `pwd` | Tương tự pwd |

### Di chuyển thư mục

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `cd folder` | `cd folder` | Vào thư mục |
| `cd ..` | `cd ..` | Lên thư mục cha |
| `cd ~` | `cd ~` | Về thư mục home |
| `cd \` | `cd /` | Về thư mục gốc |
| `cd -` | `cd -` | Quay lại thư mục trước |

### Liệt kê nội dung

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `ls` | `ls` | Liệt kê file/folder |
| `dir` | `ls -la` | Chi tiết hơn |
| `ls -Force` | `ls -a` | Hiện file ẩn |
| `Get-ChildItem -Recurse` | `ls -R` | Liệt kê đệ quy |
| `tree` | `tree` | Hiện dạng cây |

### Tạo thư mục

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `mkdir folder` | `mkdir folder` | Tạo thư mục |
| `mkdir -p a/b/c` | `mkdir -p a/b/c` | Tạo nhiều cấp |
| `New-Item -ItemType Directory folder` | `mkdir folder` | Cách khác |

### Xóa thư mục

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `rmdir folder` | `rmdir folder` | Xóa thư mục rỗng |
| `Remove-Item -Recurse folder` | `rm -r folder` | Xóa thư mục có nội dung |
| `rm -r -Force folder` | `rm -rf folder` | Xóa bắt buộc |

---

## 📄**THAO TÁC VỚI FILE**

### Tạo file

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `New-Item file.txt` | `touch file.txt` | Tạo file rỗng |
| `echo "nội dung" > file.txt` | `echo "nội dung" > file.txt` | Tạo + ghi nội dung |
| `echo "thêm" >> file.txt` | `echo "thêm" >> file.txt` | Thêm nội dung |

### Xem nội dung file

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `cat file.txt` | `cat file.txt` | Xem toàn bộ file |
| `Get-Content file.txt` | `cat file.txt` | Tương tự |
| `head file.txt` | `head file.txt` | Xem 10 dòng đầu |
| `tail file.txt` | `tail file.txt` | Xem 10 dòng cuối |
| `tail -f file.txt` | `tail -f file.txt` | Theo dõi file realtime |
| `more file.txt` | `less file.txt` | Xem từng trang |

### Copy file

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `copy file1 file2` | `cp file1 file2` | Copy file |
| `Copy-Item -Recurse folder1 folder2` | `cp -r folder1 folder2` | Copy thư mục |

### Di chuyển/Đổi tên

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `move file1 file2` | `mv file1 file2` | Di chuyển hoặc đổi tên |
| `ren old.txt new.txt` | `mv old.txt new.txt` | Đổi tên |
| `Move-Item` | `mv` | Tương tự |

### Xóa file

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `del file.txt` | `rm file.txt` | Xóa file |
| `Remove-Item file.txt` | `rm file.txt` | Tương tự |
| `rm *.log` | `rm *.log` | Xóa theo pattern |

---

## 🔍**TÌM KIẾM**

### Tìm file

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `Get-ChildItem -Recurse -Filter "*.py"` | `find . -name "*.py"` | Tìm file theo tên |
| `dir -Recurse *.txt` | `find . -type f -name "*.txt"` | Tìm file .txt |
| `where python` | `which python` | Tìm vị trí command |

### Tìm nội dung trong file

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `Select-String "text" file.txt` | `grep "text" file.txt` | Tìm text trong file |
| `Select-String "text" *.py` | `grep "text" *.py` | Tìm trong nhiều file |
| `Select-String -Recurse "text"` | `grep -r "text" .` | Tìm đệ quy |

---

## 💻**HỆ THỐNG**

### Thông tin hệ thống

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `$env:USERNAME` | `whoami` | User hiện tại |
| `hostname` | `hostname` | Tên máy |
| `Get-ComputerInfo` | `uname -a` | Thông tin hệ thống |
| `$PSVersionTable` | `bash --version` | Version shell |

### Quản lý tiến trình

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `Get-Process` | `ps aux` | Liệt kê tiến trình |
| `Stop-Process -Name "name"` | `kill <PID>` | Dừng tiến trình |
| `taskkill /IM name.exe /F` | `killall name` | Dừng theo tên |
| `Start-Process notepad` | `open app` (Mac) | Mở ứng dụng |

### Dung lượng ổ đĩa

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `Get-PSDrive` | `df -h` | Xem dung lượng ổ đĩa |
| `(Get-Item file).Length` | `du -sh folder` | Dung lượng folder |

---

## 🌐**MẠNG**

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `ping google.com` | `ping google.com` | Kiểm tra kết nối |
| `ipconfig` | `ifconfig` hoặc `ip addr` | Xem IP |
| `netstat -an` | `netstat -an` | Xem ports đang mở |
| `curl url` | `curl url` | Gọi HTTP request |
| `Invoke-WebRequest url` | `wget url` | Tải file từ URL |

---

## 📦**NÉNZIP**

### Windows PowerShell

```powershell
# Nén
Compress-Archive -Path folder -DestinationPath archive.zip

# Giải nén
Expand-Archive -Path archive.zip -DestinationPath folder
```

### Bash

```bash
# Nén
zip -r archive.zip folder
tar -czvf archive.tar.gz folder

# Giải nén
unzip archive.zip
tar -xzvf archive.tar.gz
```

---

## 🔧**BIẾN MÔI TRƯỜNG**

### Xem biến

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `$env:PATH` | `echo $PATH` | Xem PATH |
| `Get-ChildItem Env:` | `env` | Xem tất cả biến |
| `$env:VARIABLE` | `echo $VARIABLE` | Xem 1 biến |

### Đặt biến (tạm thời)

```powershell
# PowerShell
$env:MY_VAR = "value"
```

```bash
# Bash
export MY_VAR="value"
```

---

## 🔗**PIPE & REDIRECT**

### Pipe (|) - Chuyển output sang lệnh khác

```bash
# Đếm số file .py
ls *.py | wc -l

# Tìm và lọc
cat file.txt | grep "error"

# Sắp xếp
ls | sort
```

### Redirect - Chuyển output ra file

```bash
# Ghi đè (>)
echo "hello" > file.txt

# Thêm vào (>>)
echo "world" >> file.txt

# Redirect stderr (2>)
command 2> error.log

# Redirect cả stdout và stderr
command > output.log 2>&1
```

---

## 📜**HISTORY & ALIAS**

### Xem lịch sử lệnh

| PowerShell | Bash | Mô tả |
|------------|------|-------|
| `history` | `history` | Xem lịch sử |
| `h` | `!123` | Chạy lệnh số 123 |
| `r` | `!!` | Chạy lại lệnh cuối |
| `Ctrl + R` | `Ctrl + R` | Tìm trong history |

### Tạo Alias

```powershell
# PowerShell (tạm thời)
Set-Alias ll Get-ChildItem

# PowerShell (vĩnh viễn) - thêm vào $PROFILE
notepad $PROFILE
# Thêm: Set-Alias ll Get-ChildItem
```

```bash
# Bash (tạm thời)
alias ll='ls -la'

# Bash (vĩnh viễn) - thêm vào ~/.bashrc
echo "alias ll='ls -la'" >> ~/.bashrc
source ~/.bashrc
```

---

## ⌨️**PHÍM TẮT TERMINAL**

| Phím tắt | Chức năng |
|----------|-----------|
| `Ctrl + C` | Dừng lệnh đang chạy |
| `Ctrl + Z` | Tạm dừng lệnh (background) |
| `Ctrl + D` | Đóng terminal |
| `Ctrl + L` | Xóa màn hình (clear) |
| `Ctrl + R` | Tìm trong history |
| `Tab` | Auto-complete |
| `↑ / ↓` | Duyệt history |

---

## **LIÊN HỆ**

*Made with ❤️ by ThanhRòm*
