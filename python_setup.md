# Hướng dẫn Cài đặt Python

<u>Version:</u> 1.0.0  
<u>Author:</u> ThanhRòm  
<u>Release Date:</u> 2025-12-17

## 📋**GIỚI THIỆU**

Tài liệu hướng dẫn cài đặt môi trường Python và quản lý dependencies.

---

## 🔧**CÀI ĐẶT PYTHON**

### Windows

1. Tải Python từ [python.org](https://www.python.org/downloads/)
2. Chạy installer, **QUAN TRỌNG**: ✅ Tick "Add Python to PATH"
3. Kiểm tra:
```powershell
python --version
pip --version
```

### macOS

```bash
# Dùng Homebrew
brew install python

# Kiểm tra
python3 --version
pip3 --version
```

### Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv

# Kiểm tra
python3 --version
pip3 --version
```

---

## 📦**QUẢN LÝ THƯ VIỆN VỚI PIP**

### Cài đặt thư viện

```bash
# Cài 1 thư viện
pip install requests

# Cài nhiều thư viện
pip install pandas numpy matplotlib

# Cài version cụ thể
pip install requests==2.28.0

# Cài từ file requirements.txt
pip install -r requirements.txt
```

### Xem thư viện đã cài

```bash
# Liệt kê tất cả
pip list

# Xem chi tiết 1 thư viện
pip show requests

# Kiểm tra thư viện lỗi thời
pip list --outdated
```

### Gỡ thư viện

```bash
pip uninstall requests

# Gỡ nhiều thư viện
pip uninstall requests pandas numpy
```

### Cập nhật thư viện

```bash
# Cập nhật 1 thư viện
pip install --upgrade requests

# Cập nhật pip
python -m pip install --upgrade pip
```

---

## 🌐**MÔI TRƯỜNG ẢO (VIRTUAL ENVIRONMENT)**

### Tại sao cần Virtual Environment?

| Vấn đề | Giải pháp |
|--------|-----------|
| Dự án A cần `requests 2.0`, dự án B cần `requests 3.0` | Mỗi dự án có môi trường riêng |
| Cài thư viện làm hỏng hệ thống | Thư viện chỉ nằm trong folder dự án |
| Khó chia sẻ dự án | Dùng `requirements.txt` để ai cũng cài được |

### Tạo Virtual Environment

```bash
# Windows
python -m venv venv

# macOS/Linux
python3 -m venv venv
```

### Kích hoạt Virtual Environment

```bash
# Windows (PowerShell)
.\venv\Scripts\Activate

# Windows (CMD)
venv\Scripts\activate.bat

# macOS/Linux
source venv/bin/activate
```

> 💡 Khi kích hoạt, bạn sẽ thấy `(venv)` ở đầu dòng lệnh

### Hủy kích hoạt

```bash
deactivate
```

### Cấu trúc thư mục sau khi tạo venv

```
my-project/
├── venv/                 # Thư mục môi trường ảo (KHÔNG commit lên git)
│   ├── Include/
│   ├── Lib/              # Thư viện cài đặt nằm ở đây
│   ├── Scripts/          # Chứa activate, python.exe
│   └── pyvenv.cfg
├── main.py
├── requirements.txt      # File này PHẢI commit lên git
└── .gitignore            # Thêm venv/ vào đây
```

---

## 📄**FILE REQUIREMENTS.TXT**

### Tạo file requirements.txt

```bash
# Tạo từ các thư viện đã cài
pip freeze > requirements.txt
```

### Cài đặt từ requirements.txt

```bash
pip install -r requirements.txt
```

### Ví dụ file requirements.txt

```txt
# ===== THƯ VIỆN CHÍNH =====
requests==2.31.0
pandas==2.1.0
numpy==1.25.0

# ===== THƯ VIỆN GUI =====
PySide6==6.5.0
# hoặc
# PyQt5==5.15.0
# hoặc
# tkinter (có sẵn, không cần cài)

# ===== THƯ VIỆN XỬ LÝ ẢNH =====
Pillow==10.0.0
opencv-python==4.8.0

# ===== THƯ VIỆN EXCEL =====
openpyxl==3.1.2
xlrd==2.0.1

# ===== THƯ VIỆN DEVELOPMENT =====
pytest==7.4.0
black==23.7.0
flake8==6.1.0
```

### Cú pháp trong requirements.txt

| Cú pháp | Ý nghĩa |
|---------|---------|
| `requests==2.31.0` | Chính xác version 2.31.0 |
| `requests>=2.31.0` | Version 2.31.0 trở lên |
| `requests>=2.0,<3.0` | Từ 2.0 đến dưới 3.0 |
| `requests` | Version mới nhất |
| `# comment` | Ghi chú |

---

## 🚀**QUY TRÌNH SETUP DỰ ÁN MỚI**

### Bước 1: Tạo thư mục dự án
```bash
mkdir my-project
cd my-project
```

### Bước 2: Tạo virtual environment
```bash
python -m venv venv
```

### Bước 3: Kích hoạt venv
```bash
# Windows
.\venv\Scripts\Activate

# macOS/Linux
source venv/bin/activate
```

### Bước 4: Cài thư viện cần thiết
```bash
pip install requests pandas pillow
```

### Bước 5: Tạo requirements.txt
```bash
pip freeze > requirements.txt
```

### Bước 6: Tạo .gitignore
```bash
echo "venv/" > .gitignore
echo "__pycache__/" >> .gitignore
```

### Bước 7: Khởi tạo git
```bash
git init
git add .
git commit -m "Initial commit"
```

---

## 🔄**QUY TRÌNH CLONE DỰ ÁN CÓ SẴN**

### Bước 1: Clone repo
```bash
git clone https://github.com/username/project.git
cd project
```

### Bước 2: Tạo virtual environment
```bash
python -m venv venv
```

### Bước 3: Kích hoạt venv
```bash
# Windows
.\venv\Scripts\Activate
```

### Bước 4: Cài thư viện từ requirements.txt
```bash
pip install -r requirements.txt
```

### Bước 5: Chạy ứng dụng
```bash
python main.py
```

---

## ⚠️**LỖI THƯỜNG GẶP**

### Lỗi: 'python' is not recognized

**Nguyên nhân:** Python chưa được thêm vào PATH

**Giải pháp:**
```powershell
# Thử dùng py thay vì python (Windows)
py --version

# Hoặc cài lại Python, tick "Add to PATH"
```

### Lỗi: Permission denied khi activate venv (PowerShell)

**Nguyên nhân:** Policy chặn chạy script

**Giải pháp:**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Lỗi: ModuleNotFoundError

**Nguyên nhân:** Chưa kích hoạt venv hoặc chưa cài thư viện

**Giải pháp:**
```bash
# Kiểm tra venv đã kích hoạt chưa (phải có (venv) ở đầu)
# Cài thư viện
pip install <tên-thư-viện>
```

---

## **LIÊN HỆ**

*Made with ❤️ by ThanhRòm*
