# Hướng dẫn Markdown

<u>Version:</u> 1.0.0  
<u>Author:</u> ThanhRòm  
<u>Release Date:</u> 2025-12-17

## 📋**GIỚI THIỆU**

Tổng hợp cú pháp Markdown để viết tài liệu đẹp và chuyên nghiệp.

---

## 📝**TIÊU ĐỀ (HEADINGS)**

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

**Kết quả:**
# Heading 1
## Heading 2
### Heading 3

---

## ✏️**ĐỊNH DẠNG VĂN BẢN**

```markdown
**Bold** hoặc __Bold__
*Italic* hoặc _Italic_
***Bold và Italic***
~~Strikethrough~~
`Inline code`
```

**Kết quả:**
- **Bold**
- *Italic*
- ***Bold và Italic***
- ~~Strikethrough~~
- `Inline code`

---

## 📋**DANH SÁCH**

### Danh sách không thứ tự

```markdown
- Item 1
- Item 2
  - Sub-item 2.1
  - Sub-item 2.2
- Item 3

* Cũng có thể dùng dấu *
+ Hoặc dấu +
```

**Kết quả:**
- Item 1
- Item 2
  - Sub-item 2.1
  - Sub-item 2.2
- Item 3

* Cũng có thể dùng dấu *
+ Hoặc dấu +

### Danh sách có thứ tự

```markdown
1. Bước 1
2. Bước 2
3. Bước 3
   1. Bước 3.1
   2. Bước 3.2
```

**Kết quả:**
1. Bước 1
2. Bước 2
3. Bước 3
   1. Bước 3.1
   2. Bước 3.2

### Checklist (Task list)

```markdown
- [x] Hoàn thành task 1
- [x] Hoàn thành task 2
- [ ] Chưa làm task 3
- [ ] Chưa làm task 4
```

**Kết quả:**
- [x] Hoàn thành task 1
- [x] Hoàn thành task 2
- [ ] Chưa làm task 3
- [ ] Chưa làm task 4

---

## 🔗**LIÊN KẾT**

### Link thường

```markdown
[Văn bản hiển thị](https://example.com)

[Link với title](https://example.com "Đây là title")

Hoặc URL trực tiếp: <https://example.com>
```

**Kết quả:**
- [Văn bản hiển thị](https://example.com)
- [Link với title](https://example.com "Đây là title")
- Hoặc URL trực tiếp: <https://example.com>

### Link tham chiếu (Reference)

```markdown
Đây là [link tham chiếu][1] và [link khác][google].

[1]: https://example.com
[google]: https://google.com
```

**Kết quả:**
- Đây là [link tham chiếu][1] và [link khác][google].
[1]: https://example.com
[google]: https://google.com

### Link đến heading trong file

```markdown
[Đến phần Giới thiệu](#giới-thiệu)
[Đến file khác](./docs/guide.md#section)
```

**Kết quả:**
- [Đến phần Giới thiệu](#giới-thiệu)
- [Đến file khác](./docs/guide.md#section)

---

## 🖼️**HÌNH ẢNH**

```markdown
![Alt text](path/to/image.png)

![Logo](https://example.com/logo.png "Title của ảnh")

<!-- Ảnh với kích thước (HTML) -->
<img src="image.png" alt="Alt text" width="200">
```

**Kết quả:**

![Logo](https://example.com/logo.png "Title của ảnh")

<!-- Ảnh với kích thước (HTML) -->
<img src="image.png" alt="Alt text" width="200">

### Ảnh với caption

```markdown
<figure>
  <img src="image.png" alt="Mô tả">
  <figcaption>Caption của ảnh</figcaption>
</figure>
```

**Kết quả:**

<figure>
  <img src="image.png" alt="Mô tả">
  <figcaption>Caption của ảnh</figcaption>
</figure>

---

## 💻**CODE**

### Inline code

```markdown
Sử dụng hàm `print()` để in ra màn hình.
```

### Code block

````markdown
```python
def hello():
    print("Hello, World!")

hello()
```
````

### Code block với highlight dòng (một số platform)

````markdown
```python {3-4}
def calculate():
    x = 1
    y = 2  # highlight
    return x + y  # highlight
```
````

### Các ngôn ngữ phổ biến

| Ngôn ngữ | Syntax |
|----------|--------|
| Python | `python` |
| JavaScript | `javascript` hoặc `js` |
| HTML | `html` |
| CSS | `css` |
| JSON | `json` |
| YAML | `yaml` |
| Bash/Shell | `bash` hoặc `shell` |
| SQL | `sql` |
| Markdown | `markdown` hoặc `md` |
| Diff | `diff` |

---

## 📊**BẢNG (TABLE)**

```markdown
| Cột 1 | Cột 2 | Cột 3 |
|-------|-------|-------|
| A1 | B1 | C1 |
| A2 | B2 | C2 |
| A3 | B3 | C3 |
```

### Căn chỉnh

```markdown
| Trái | Giữa | Phải |
|:-----|:----:|-----:|
| Left | Center | Right |
| Left | Center | Right |
```

**Kết quả:**

| Trái | Giữa | Phải |
|:-----|:----:|-----:|
| Left | Center | Right |
| Left | Center | Right |

---

## 💬**TRÍCH DẪN (BLOCKQUOTES)**

```markdown
> Đây là trích dẫn.
> Có thể nhiều dòng.

> Cấp 1
>> Cấp 2
>>> Cấp 3
```

**Kết quả:**
> Đây là trích dẫn.
> Có thể nhiều dòng.

> Cấp 1
>> Cấp 2
>>> Cấp 3

---

## ⚠️**ALERTS (GITHUB FLAVORED)**

```markdown
> [!NOTE]
> Thông tin bổ sung

> [!TIP]
> Mẹo hữu ích

> [!IMPORTANT]
> Thông tin quan trọng

> [!WARNING]
> Cảnh báo

> [!CAUTION]
> Thận trọng - có thể gây lỗi
```

---

## ➖**ĐƯỜNG KẺ NGANG**

```markdown
---

***

___
```

**Kết quả:**

---

***

___

---

## 📧**EMAIL & SĐT**

```markdown
Email: <email@example.com>
```

**Kết quả:**

Email: <email@example.com>

---

## 🔢**ESCAPE CHARACTERS**

Dùng `\` để hiển thị ký tự đặc biệt:

```markdown
\* Không phải italic \*
\# Không phải heading
\[ Không phải link \]
```

**Kết quả:**

\* Không phải italic \*
\# Không phải heading
\[ Không phải link \]

---

## 📝**FOOTNOTES**

```markdown
Đây là văn bản có chú thích[^1].

Văn bản khác có chú thích[^note].

[^1]: Đây là nội dung chú thích 1.
[^note]: Đây là nội dung chú thích note.
```

**Kết quả:**

Đây là văn bản có chú thích[^1].

Văn bản khác có chú thích[^note].

[^1]: Đây là nội dung chú thích 1.
[^note]: Đây là nội dung chú thích note.

---

## 📑**MỤC LỤC TỰ ĐỘNG**

```markdown
## Mục lục

- [Giới thiệu](#giới-thiệu)
- [Cài đặt](#cài-đặt)
- [Sử dụng](#sử-dụng)
- [FAQ](#faq)
```

**Kết quả:**

- [Giới thiệu](#giới-thiệu)
- [Cài đặt](#cài-đặt)
- [Sử dụng](#sử-dụng)
- [FAQ](#faq)

---

## 🎨**EMOJI**

```markdown
:smile: :heart: :thumbsup: :rocket: :star:

Hoặc copy trực tiếp: 😀 ❤️ 👍 🚀 ⭐
```

**Kết quả:**

:smile: :heart: :thumbsup: :rocket: :star:

Hoặc copy trực tiếp: 😀 ❤️ 👍 🚀 ⭐

### Emoji thường dùng

| Emoji | Code | Ý nghĩa |
|-------|------|---------|
| ✅ | `:white_check_mark:` | Hoàn thành |
| ❌ | `:x:` | Lỗi |
| ⚠️ | `:warning:` | Cảnh báo |
| 📝 | `:memo:` | Ghi chú |
| 🔧 | `:wrench:` | Cấu hình |
| 🚀 | `:rocket:` | Deploy |
| 🐛 | `:bug:` | Bug |
| ✨ | `:sparkles:` | Tính năng mới |
| 📦 | `:package:` | Package |
| 🔒 | `:lock:` | Bảo mật |

---

## 🔽**COLLAPSIBLE SECTION**

```markdown
<details>
<summary>Click để mở rộng</summary>

Nội dung ẩn ở đây...

- Item 1
- Item 2

</details>
```

**Kết quả:**

<details>
<summary>Click để mở rộng</summary>

Nội dung ẩn ở đây...

- Item 1
- Item 2

</details>

---

## 🎯**KEYBOARD KEYS**

```markdown
Nhấn <kbd>Ctrl</kbd> + <kbd>S</kbd> để lưu.

<kbd>Ctrl</kbd> + <kbd>C</kbd>: Copy
<kbd>Ctrl</kbd> + <kbd>V</kbd>: Paste
```

**Kết quả:**

Nhấn <kbd>Ctrl</kbd> + <kbd>S</kbd> để lưu.

---

## 🌈**HIGHLIGHT TEXT (HTML)**

```markdown
<mark>Đây là text được highlight</mark>

<span style="color: red">Chữ đỏ</span>
<span style="background-color: yellow">Nền vàng</span>
```

**Kết quả:**

<mark>Đây là text được highlight</mark>

<span style="color: red">Chữ đỏ</span>
<span style="background-color: yellow">Nền vàng</span>

---

## 📐**DIAGRAM (MERMAID)**

Một số platform hỗ trợ Mermaid:

````markdown
```mermaid
graph TD
    A[Start] --> B{Điều kiện?}
    B -->|Có| C[Thực hiện 1]
    B -->|Không| D[Thực hiện 2]
    C --> E[End]
    D --> E
```
````

---

## 📋**TEMPLATE README NHANH**

```markdown
# Tên Dự Án

> Mô tả ngắn gọn

## ✨ Tính năng

- Feature 1
- Feature 2

## 🚀 Cài đặt

\`\`\`bash
npm install
\`\`\`

## 📖 Sử dụng

\`\`\`bash
npm start
\`\`\`

## 📝 License

MIT
```

---

## **LIÊN HỆ**

*Made with ❤️ by ThanhRòm*
