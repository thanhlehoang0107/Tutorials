# Hướng dẫn Test API

<u>Version:</u> 1.0.0  
<u>Author:</u> ThanhRòm  
<u>Release Date:</u> 2025-12-17

## 📋**GIỚI THIỆU**

Tài liệu hướng dẫn test API sử dụng curl, Postman, và Python requests.

---

## 🔧**CURL CƠ BẢN**

### GET Request

```bash
# GET đơn giản
curl https://api.example.com/users

# GET với headers
curl -H "Authorization: Bearer TOKEN" https://api.example.com/users

# GET với query params
curl "https://api.example.com/users?page=1&limit=10"

# Hiển thị response headers
curl -i https://api.example.com/users

# Chỉ hiển thị headers
curl -I https://api.example.com/users

# Verbose mode (debug)
curl -v https://api.example.com/users
```

### POST Request

```bash
# POST với JSON data
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name": "John", "email": "john@example.com"}'

# POST với form data
curl -X POST https://api.example.com/login \
  -d "username=admin&password=123456"

# POST file
curl -X POST https://api.example.com/upload \
  -F "file=@/path/to/file.jpg"
```

### PUT Request

```bash
curl -X PUT https://api.example.com/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name": "John Updated"}'
```

### DELETE Request

```bash
curl -X DELETE https://api.example.com/users/1
```

### PATCH Request

```bash
curl -X PATCH https://api.example.com/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name": "New Name"}'
```

---

## 🔐**AUTHENTICATION**

### Basic Auth

```bash
curl -u username:password https://api.example.com/users

# Hoặc
curl -H "Authorization: Basic base64encoded" https://api.example.com/users
```

### Bearer Token

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" https://api.example.com/users
```

### API Key

```bash
# Trong header
curl -H "X-API-Key: YOUR_API_KEY" https://api.example.com/users

# Trong query param
curl "https://api.example.com/users?api_key=YOUR_API_KEY"
```

---

## 📤**CURL OPTIONS HỮU ÍCH**

| Option | Mô tả |
|--------|-------|
| `-X METHOD` | Chỉ định HTTP method |
| `-H "Header: Value"` | Thêm header |
| `-d "data"` | Gửi data (body) |
| `-F "file=@path"` | Upload file |
| `-o file.json` | Lưu output ra file |
| `-O` | Lưu với tên gốc |
| `-i` | Hiển thị response headers |
| `-v` | Verbose mode |
| `-s` | Silent mode (không hiện progress) |
| `-L` | Follow redirects |
| `-k` | Bỏ qua SSL certificate |
| `--connect-timeout 5` | Timeout 5 giây |

---

## 🐍**PYTHON REQUESTS**

### Cài đặt

```bash
pip install requests
```

### GET Request

```python
import requests

# GET đơn giản
response = requests.get('https://api.example.com/users')
print(response.status_code)  # 200
print(response.json())       # JSON response

# GET với params
params = {'page': 1, 'limit': 10}
response = requests.get('https://api.example.com/users', params=params)

# GET với headers
headers = {'Authorization': 'Bearer TOKEN'}
response = requests.get('https://api.example.com/users', headers=headers)
```

### POST Request

```python
import requests

# POST với JSON
data = {'name': 'John', 'email': 'john@example.com'}
response = requests.post('https://api.example.com/users', json=data)

# POST với form data
data = {'username': 'admin', 'password': '123456'}
response = requests.post('https://api.example.com/login', data=data)

# POST upload file
files = {'file': open('image.jpg', 'rb')}
response = requests.post('https://api.example.com/upload', files=files)
```

### PUT, DELETE, PATCH

```python
import requests

# PUT
response = requests.put(
    'https://api.example.com/users/1',
    json={'name': 'John Updated'}
)

# DELETE
response = requests.delete('https://api.example.com/users/1')

# PATCH
response = requests.patch(
    'https://api.example.com/users/1',
    json={'name': 'New Name'}
)
```

### Xử lý Response

```python
import requests

response = requests.get('https://api.example.com/users')

# Status code
print(response.status_code)      # 200
print(response.ok)               # True (nếu 2xx)

# Headers
print(response.headers)
print(response.headers['Content-Type'])

# Content
print(response.text)             # String
print(response.json())           # Dict (nếu JSON)
print(response.content)          # Bytes

# URL
print(response.url)
```

### Error Handling

```python
import requests
from requests.exceptions import HTTPError, Timeout, RequestException

try:
    response = requests.get(
        'https://api.example.com/users',
        timeout=5
    )
    response.raise_for_status()  # Raise exception nếu không phải 2xx
    
except HTTPError as e:
    print(f"HTTP Error: {e}")
except Timeout:
    print("Request timed out")
except RequestException as e:
    print(f"Error: {e}")
```

### Session (giữ cookies, headers)

```python
import requests

session = requests.Session()

# Đặt headers chung
session.headers.update({'Authorization': 'Bearer TOKEN'})

# Các request sau sẽ dùng headers này
response = session.get('https://api.example.com/users')
response = session.get('https://api.example.com/posts')

session.close()
```

---

## 📬**POSTMAN**

### Cài đặt

Tải từ [postman.com](https://www.postman.com/downloads/)

### Tạo Request

1. Click **New** → **HTTP Request**
2. Chọn method (GET, POST, PUT, DELETE)
3. Nhập URL
4. Thêm headers/body nếu cần
5. Click **Send**

### Tabs quan trọng

| Tab | Mô tả |
|-----|-------|
| **Params** | Query parameters |
| **Authorization** | Cấu hình auth |
| **Headers** | HTTP headers |
| **Body** | Request body (POST, PUT) |
| **Pre-request Script** | Script chạy trước request |
| **Tests** | Script test response |

### Body types

| Type | Dùng cho |
|------|----------|
| **form-data** | Upload file, form |
| **x-www-form-urlencoded** | Form thông thường |
| **raw (JSON)** | API với JSON |
| **binary** | File binary |

### Environment Variables

1. Click **Environments** → **New**
2. Thêm biến: `base_url = https://api.example.com`
3. Sử dụng trong request: `{{base_url}}/users`

### Collections

Nhóm các requests liên quan:
1. Click **Collections** → **New Collection**
2. Kéo các requests vào collection
3. Có thể chạy toàn bộ collection (Collection Runner)

### Tests Script (JavaScript)

```javascript
// Kiểm tra status code
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

// Kiểm tra response time
pm.test("Response time < 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});

// Kiểm tra JSON response
pm.test("Response has users array", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property('users');
    pm.expect(jsonData.users).to.be.an('array');
});

// Lưu giá trị vào biến
var jsonData = pm.response.json();
pm.environment.set("user_id", jsonData.id);
```

---

## 🔌**VSCODE EXTENSION: REST CLIENT**

### Cài đặt

1. Mở VSCode
2. Extensions → Tìm "REST Client"
3. Install

### Tạo file .http

Tạo file `api.http`:

```http
### GET Users
GET https://api.example.com/users
Authorization: Bearer {{token}}

### POST User
POST https://api.example.com/users
Content-Type: application/json

{
    "name": "John",
    "email": "john@example.com"
}

### PUT User
PUT https://api.example.com/users/1
Content-Type: application/json

{
    "name": "John Updated"
}

### DELETE User
DELETE https://api.example.com/users/1
```

### Variables

```http
@baseUrl = https://api.example.com
@token = your-token-here

### GET Users
GET {{baseUrl}}/users
Authorization: Bearer {{token}}
```

### Chạy Request

Click **Send Request** phía trên mỗi request.

---

## 📊**HTTP STATUS CODES**

### 2xx - Success

| Code | Ý nghĩa |
|------|---------|
| 200 | OK |
| 201 | Created |
| 204 | No Content |

### 3xx - Redirect

| Code | Ý nghĩa |
|------|---------|
| 301 | Moved Permanently |
| 302 | Found (Temporary Redirect) |
| 304 | Not Modified |

### 4xx - Client Error

| Code | Ý nghĩa |
|------|---------|
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 422 | Unprocessable Entity |
| 429 | Too Many Requests |

### 5xx - Server Error

| Code | Ý nghĩa |
|------|---------|
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

---

## 🧪**API CÔNG KHAI ĐỂ TEST**

| API | URL | Mô tả |
|-----|-----|-------|
| JSONPlaceholder | https://jsonplaceholder.typicode.com | Fake REST API |
| httpbin | https://httpbin.org | Test HTTP requests |
| ReqRes | https://reqres.in | Fake users API |
| Cat Facts | https://catfact.ninja | Facts về mèo |
| Pokemon API | https://pokeapi.co | Dữ liệu Pokemon |

### Ví dụ với JSONPlaceholder

```bash
# GET users
curl https://jsonplaceholder.typicode.com/users

# GET single user
curl https://jsonplaceholder.typicode.com/users/1

# POST user
curl -X POST https://jsonplaceholder.typicode.com/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Test", "email": "test@test.com"}'
```

---

## **LIÊN HỆ**

*Made with ❤️ by ThanhRòm*
