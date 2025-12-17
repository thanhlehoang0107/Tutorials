# Hướng dẫn Git cơ bản

<u>Version:</u> 1.0.0  
<u>Author:</u> ThanhRòm  
<u>Release Date:</u> 2025-12-17

## 📋**GIỚI THIỆU**

Tài liệu này tổng hợp các thao tác Git thường gặp khi làm việc với dự án phần mềm.

**Áp dụng cho:** Python, Node.js, Java, C#, và các ngôn ngữ khác.

---

## 🔧**TÌNH HUỐNG 1: GỠ BỎ GIT KHỎI DỰ ÁN**

### Khi nào cần dùng?
- Khi muốn tách dự án ra khỏi repo cũ
- Khi muốn upload lên repo mới
- Khi clone dự án về và muốn xóa lịch sử git

### Các bước thực hiện

#### Windows (PowerShell):
```powershell
# Kiểm tra có git không
git status

# Xóa thư mục .git (xóa hoàn toàn lịch sử git)
Remove-Item -Recurse -Force ".git"

# Xác nhận đã xóa
git status
# Output: fatal: not a git repository
```

#### Linux/macOS:
```bash
# Xóa thư mục .git
rm -rf .git

# Xác nhận đã xóa
git status
```

> ⚠️ **Lưu ý:** Sau khi xóa `.git`, toàn bộ lịch sử commit sẽ mất vĩnh viễn!

---

## 🚀**TÌNH HUỐNG 2: TẠO MỚI GIT CHO DỰ ÁN**

### Khi nào cần dùng?
- Khi bắt đầu dự án mới
- Sau khi gỡ git cũ và muốn tạo mới
- Khi muốn upload dự án lên GitHub/GitLab

### Các bước thực hiện

#### Bước 1: Khởi tạo git
```bash
cd <thư-mục-dự-án>
git init
```

#### Bước 2: Thêm file vào staging
```bash
# Thêm tất cả file
git add .

# Hoặc thêm từng file
git add main.py README.md
```

#### Bước 3: Commit đầu tiên
```bash
git commit -m "v1.0.0 - Initial release"
```

#### Bước 4: Kết nối với remote repository
```bash
# Thêm remote (GitHub/GitLab)
git remote add origin https://github.com/username/repo-name.git

# Kiểm tra remote
git remote -v
```

#### Bước 5: Push lên remote
```bash
# Push lần đầu
git push -u origin main

# Hoặc nếu branch là master
git push -u origin master
```

---

## 📝**TÌNH HUỐNG 3: CLONE DỰ ÁN VỀ MÁY**

### Các bước thực hiện

```bash
# Clone repo
git clone https://github.com/username/repo-name.git

# Hoặc clone vào thư mục cụ thể
git clone https://github.com/username/repo-name.git my-folder
```

---

## 🔄**TÌNH HUỐNG 4: CẬP NHẬT CODE (WORKFLOW HÀNG NGÀY)**

### Quy trình làm việc

```bash
# 1. Kiểm tra trạng thái
git status

# 2. Pull code mới từ remote
git pull

# 3. Chỉnh sửa code...

# 4. Xem những gì đã thay đổi
git diff

# 5. Thêm file đã sửa
git add .

# 6. Commit với message mô tả
git commit -m "Thêm tính năng XYZ"

# 7. Push lên remote
git push
```

---

## 🌿**TÌNH HUỐNG 5: LÀM VIỆC VỚI BRANCH**

### Tạo và chuyển branch

```bash
# Xem danh sách branch
git branch

# Tạo branch mới
git branch feature-new

# Chuyển sang branch mới
git checkout feature-new

# Hoặc tạo + chuyển cùng lúc
git checkout -b feature-new
```

### Merge branch

```bash
# Chuyển về main
git checkout main

# Merge feature-new vào main
git merge feature-new

# Xóa branch sau khi merge
git branch -d feature-new
```

---

## ⏪**TÌNH HUỐNG 6: HOÀN TÁC (UNDO)**

### Hoàn tác file chưa commit

```bash
# Hoàn tác 1 file về trạng thái commit cuối
git checkout -- <filename>

# Hoàn tác tất cả file
git checkout -- .
```

### Hoàn tác commit

```bash
# Hoàn tác commit cuối, giữ lại changes
git reset --soft HEAD~1

# Hoàn tác commit cuối, xóa changes
git reset --hard HEAD~1
```

### Xem lịch sử commit

```bash
git log --oneline -10
```

---

## 🏷️**TÌNH HUỐNG 7: TẠO TAG (VERSION)**

### Tạo tag cho version release

```bash
# Tạo tag
git tag -a v1.0.0 -m "Version 1.0.0 - Initial release"

# Xem danh sách tag
git tag

# Push tag lên remote
git push origin v1.0.0

# Hoặc push tất cả tag
git push --tags
```

---

## 📄**TÌNH HUỐNG 8: TẠO FILE .gitignore**

### .gitignore là gì?

**`.gitignore`** là một file đặc biệt mà Git sử dụng để biết những file/thư mục nào **KHÔNG CẦN** theo dõi (track) và commit lên repository.

### Tại sao cần .gitignore?

| Lý do | Ví dụ |
|-------|-------|
| **File tạm thời** | `__pycache__/`, `*.pyc` - Python tự tạo khi chạy |
| **Thư viện cài đặt** | `venv/`, `node_modules/` - Quá nặng, ai cũng tự cài được |
| **File cài đặt IDE** | `.vscode/`, `.idea/` - Mỗi người dùng IDE khác nhau |
| **File nhạy cảm** | `.env`, `config.local.json` - Chứa mật khẩu, API key |
| **File hệ thống** | `.DS_Store` (Mac), `Thumbs.db` (Windows) |
| **Log và cache** | `*.log`, `.cache/` - Không cần lưu |

### Cách tạo file .gitignore

#### Bước 1: Tạo file
```bash
# Windows (PowerShell)
New-Item .gitignore -ItemType File

# Linux/macOS
touch .gitignore
```

#### Bước 2: Thêm nội dung
Mở file `.gitignore` bằng text editor và thêm các pattern.

### Cú pháp .gitignore

| Pattern | Ý nghĩa | Ví dụ |
|---------|---------|-------|
| `filename` | Bỏ qua file cụ thể | `secret.txt` |
| `*.ext` | Bỏ qua tất cả file có đuôi `.ext` | `*.log`, `*.pyc` |
| `folder/` | Bỏ qua toàn bộ thư mục | `venv/`, `__pycache__/` |
| `!filename` | KHÔNG bỏ qua (ngoại lệ) | `!important.log` |
| `#` | Comment (ghi chú) | `# Đây là ghi chú` |
| `**/folder` | Bỏ qua folder ở bất kỳ đâu | `**/__pycache__` |
| `folder/**` | Bỏ qua mọi thứ trong folder | `logs/**` |

### File .gitignore mẫu cho Python 🐍

```gitignore
# =============================================
# .gitignore cho dự án Python
# =============================================

# ----- FILE TẠM THỜI CỦA PYTHON -----
# Khi Python chạy, nó tạo các file .pyc để tăng tốc
# Không cần commit vì Python sẽ tự tạo lại
__pycache__/
*.py[cod]
*$py.class
*.pyo

# ----- MÔI TRƯỜNG ẢO (VIRTUAL ENVIRONMENT) -----
# Thư mục chứa các thư viện đã cài đặt
# Không commit vì quá nặng và ai cũng tự cài được từ requirements.txt
venv/
env/
.venv/
ENV/

# ----- THƯ MỤC IDE/EDITOR -----
# Mỗi người dùng IDE khác nhau, không cần đồng bộ
.vscode/
.idea/
*.swp
*.swo
*~

# ----- FILE LOG -----
# Log được tạo khi chạy ứng dụng, không cần lưu
*.log
logs/
*.log.*

# ----- FILE CACHE -----
# Cache tạm thời, sẽ được tạo lại khi cần
.cache/
*.cache
*.json.cache
.pytest_cache/

# ----- FILE HỆ ĐIỀU HÀNH -----
# Windows tạo Thumbs.db, Mac tạo .DS_Store
.DS_Store
Thumbs.db
ehthumbs.db
Desktop.ini

# ----- FILE NHẠY CẢM -----
# QUAN TRỌNG: Không bao giờ commit file chứa mật khẩu!
.env
.env.local
*.env
config.local.json
secrets.json

# ----- FILE BUILD/DISTRIBUTION -----
# Được tạo khi đóng gói ứng dụng
build/
dist/
*.egg-info/
*.egg

# ----- FILE DATABASE -----
# Database local không cần commit
*.db
*.sqlite3

# ----- JUPYTER NOTEBOOK -----
.ipynb_checkpoints/
```

---

### File .gitignore mẫu cho Node.js/JavaScript 

```gitignore
# =============================================
# .gitignore cho dự án Node.js/JavaScript
# =============================================

# ----- THƯ MỤC NODE_MODULES -----
# Chứa tất cả thư viện cài đặt từ npm/yarn
# Rất nặng (hàng trăm MB), ai cũng tự cài được từ package.json
node_modules/

# ----- FILE LOCK -----
# Chỉ giữ 1 trong 2: package-lock.json HOẶC yarn.lock
# Không ignore file này nếu muốn đồng bộ version
# yarn.lock
# package-lock.json

# ----- THƯ MỤC BUILD -----
# File được tạo khi build dự án
dist/
build/
.next/
out/

# ----- FILE MÔI TRƯỜNG -----
# Chứa biến môi trường, API key, mật khẩu
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

# ----- THƯ MỤC IDE/EDITOR -----
.vscode/
.idea/
*.swp

# ----- FILE LOG -----
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# ----- FILE HỆ ĐIỀU HÀNH -----
.DS_Store
Thumbs.db

# ----- FILE TEST/COVERAGE -----
coverage/
.nyc_output/

# ----- FILE CACHE -----
.cache/
.parcel-cache/
.eslintcache
```

---

### File .gitignore mẫu cho C#/.NET 

```gitignore
# =============================================
# .gitignore cho dự án C#/.NET
# =============================================

# ----- THƯ MỤC BUILD -----
# File được tạo khi compile
bin/
obj/

# ----- NUGET PACKAGES -----
# Thư viện cài đặt từ NuGet
packages/
*.nupkg

# ----- FILE VISUAL STUDIO -----
.vs/
*.user
*.suo
*.userosscache
*.sln.docstates

# ----- FILE RIDER/JETBRAINS -----
.idea/
*.DotSettings.user

# ----- FILE PUBLISH -----
publish/

# ----- FILE LOG -----
*.log
logs/

# ----- FILE HỆ ĐIỀU HÀNH -----
.DS_Store
Thumbs.db
```

---

### File .gitignore mẫu cho Java ☕

```gitignore
# =============================================
# .gitignore cho dự án Java
# =============================================

# ----- FILE COMPILED -----
# File .class được tạo khi compile
*.class

# ----- THƯ MỤC BUILD -----
target/
build/
out/

# ----- FILE MAVEN/GRADLE -----
.mvn/
!.mvn/wrapper/maven-wrapper.jar
.gradle/

# ----- FILE IDE -----
# Eclipse
.classpath
.project
.settings/

# IntelliJ IDEA
.idea/
*.iml
*.ipr
*.iws

# NetBeans
nbproject/private/
nbbuild/
nbdist/

# ----- FILE LOG -----
*.log
logs/

# ----- FILE HỆ ĐIỀU HÀNH -----
.DS_Store
Thumbs.db
```

---

### File .gitignore CHUNG (dùng cho mọi dự án) 📦

```gitignore
# =============================================
# .gitignore CHUNG - DÙNG CHO MỌI NGÔN NGỮ
# =============================================

# ----- FILE HỆ ĐIỀU HÀNH -----
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.Trashes
ehthumbs.db
Thumbs.db
Desktop.ini

# ----- THƯ MỤC IDE/EDITOR -----
.vscode/
.idea/
*.swp
*.swo
*~
*.bak

# ----- FILE LOG -----
*.log
logs/

# ----- FILE NHẠY CẢM -----
# QUAN TRỌNG: Không BAO GIờ commit!
.env
.env.*
*.env
config.local.*
secrets.*
*_secret.*
*.key
*.pem

# ----- FILE TẠM THỜI -----
*.tmp
*.temp
*.bak
*.backup
```


### Kiểm tra file nào bị ignore

```bash
# Xem file nào đang bị ignore
git status --ignored

# Kiểm tra 1 file cụ thể có bị ignore không
git check-ignore -v <filename>
```

### Lưu ý quan trọng

> ⚠️ **File đã commit trước khi thêm vào .gitignore sẽ KHÔNG tự động bị bỏ qua!**

Để bỏ theo dõi file đã commit:
```bash
# Bước 1: Thêm pattern vào .gitignore
echo "*.log" >> .gitignore

# Bước 2: Xóa file khỏi git (nhưng giữ file trên máy)
git rm --cached <filename>
# Hoặc xóa cả thư mục
git rm -r --cached <folder>/

# Bước 3: Commit thay đổi
git commit -m "Remove tracked files that should be ignored"
```

---

## 🔗**CÁC LỆNH GIT THƯỜNG DÙNG**

| Lệnh | Mô tả |
|------|-------|
| `git status` | Xem trạng thái hiện tại |
| `git add .` | Thêm tất cả file vào staging |
| `git commit -m "msg"` | Commit với message |
| `git push` | Push lên remote |
| `git pull` | Pull code mới từ remote |
| `git log --oneline` | Xem lịch sử commit |
| `git diff` | Xem thay đổi |
| `git branch` | Xem danh sách branch |
| `git checkout <branch>` | Chuyển branch |
| `git remote -v` | Xem remote URL |

---

## **LIÊN HỆ**

*Made with ❤️ by ThanhRòm*
- GitHub: [thanhlehoang0107](https://github.com/thanhlehoang0107)
- Email: thanh.lehoang0107@gmail.com
