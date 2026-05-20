# PHẦN A — KIỂM TRA ĐỌC HIỂU

## Câu A1 — Viewport & Mobile-First

### 1.Cú pháp chuẩn của thẻ `<meta viewport>`

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
### 2.Ý nghĩa từng thuộc tính
```
- name="viewport": Định danh thẻ này dùng để cấu hình vùng hiển thị (cửa sổ nhìn) của trình duyệt trên các thiết bị.
- width=device-width: Thiết lập chiều rộng của trang web co giãn bằng đúng chiều rộng thực tế của màn hình thiết bị (ví dụ: màn hình điện thoại rộng 390px thì khung web sẽ tự động bo vừa khít 390px, tránh bị tràn viền).
- initial-scale=1.0: Đặt tỷ lệ thu phóng (zoom) ban đầu của trang web là 1:1 ngay khi vừa tải xong, giúp các phần tử chữ và ảnh hiển thị đúng kích thước thiết kế gốc.
```
### 3. Nếu thiếu thẻ viewport, trình duyệt Safari trên iPhone sẽ mặc định hiểu đây là một trang web cũ chưa tối ưu cho di động:
```
- Nó sẽ tự giả lập một chiều rộng ảo là 980px để ép toàn bộ trang web hiển thị vào trong đó.
- Kết quả: Giao diện, hình ảnh và chữ nghĩa trên trang web sẽ bị thu nhỏ tí hon lại để vừa khít màn hình iPhone. Người dùng nhìn vào sẽ thấy chữ nhỏ như con kiến, không thể đọc được và bắt buộc phải dùng hai ngón tay thu phóng (zoom in/out), kéo vuốt liên tục cực kỳ bất tiện.
```
### 4. Sự khác nhau giữa Mobile-First và Desktop-First
```
- Mobile-First (Ưu tiên di động): Tiếp cận thiết kế và viết CSS cho màn hình nhỏ nhất (Mobile) trước như một giao diện mặc định. Sau đó mới dùng Media Queries tăng dần (min-width) để bổ sung cấu trúc khi màn hình mở rộng lên các kích thước lớn hơn (Tablet, Desktop).
- Desktop-First (Ưu tiên máy tính): Tiếp cận viết CSS cho màn hình lớn (Desktop) trước làm giao diện mặc định. Sau đó mới dùng Media Queries giảm dần (max-width) để cắt xén, thu nhỏ hoặc ẩn bớt các phần tử khi màn hình co lại về các thiết bị nhỏ hơn (Tablet, Mobile).
```
### 5.Ví dụ CSS minh họa với Breakpoint 768px theo hướng Mobile-First (Dùng min-width):
```
/* Giao diện mặc định cho Mobile (Dưới 768px) */
.container {
    padding: 10px;
}
.sidebar {
    display: none;
}

/* Cấu hình khi màn hình to lên từ 768px trở lên (Tablet/Desktop) */
@media (min-width: 768px) {
    .container {
        padding: 30px;
    }
    .sidebar {
        display: block;
    }
}

```
### 6. Ví dụ CSS minh họa với Breakpoint 768px theo hướng Desktop-First (Dùng max-width):
```
/* Giao diện mặc định cho Desktop (Màn hình lớn) */
.container {
    padding: 30px;
}
.sidebar {
    display: block;
}

/* Cấu hình khi màn hình co nhỏ lại dưới 768px (Mobile) */
@media (max-width: 767.98px) {
    .container {
        padding: 10px;
    }
    .sidebar {
        display: none;
    }
}
```
## Câu A2
### 1. Hệ thống Breakpoints chuẩn (Theo tài liệu Bootstrap 5)
Dưới đây là bảng phân định kích thước màn hình hệ thống Breakpoints chuẩn, thiết bị đại diện và cách thiết kế số cột tối ưu cho lưới sản phẩm (Product Grid):

| Breakpoint | Kích thước pixel | Thiết bị đại diện | Thiết kế lưới sản phẩm (Product Grid) |
| :--- | :--- | :--- | :--- |
| **Extra Small (xs)** | `< 576px` | Điện thoại di động (màn hình đứng) | **1 cột** hoặc **2 cột nhỏ** (tránh bị chen chúc chữ) |
| **Small (sm)** | `≥ 576px` | Điện thoại di động (màn hình nằm ngang) | **2 cột** (giao diện thoáng, vừa mắt) |
| **Medium (md)** | `≥ 768px` | Máy tính bảng (iPad, Tablet màn hình đứng) | **3 cột** (tận dụng chiều rộng tăng thêm) |
| **Large (lg)** | `≥ 992px` | Máy tính bảng nằm ngang, Laptop màn hình nhỏ | **4 cột** (bố cục chuẩn của thương mại điện tử) |
| **Extra Large (xl)** | `≥ 1200px` | Màn hình máy tính để bàn (Desktop chuẩn) | **4 cột** hoặc **5 cột** (nếu sản phẩm ít chi tiết) |
| **Extra Extra Large (xxl)** | `≥ 1400px` | Màn hình PC cỡ lớn, màn hình Tivi/Chuyên dụng | **6 cột** (trải rộng không gian, hiển thị nhiều hàng) |

---

### 2. Ví dụ thực tế về thiết kế số cột cho lưới sản phẩm
Trong thực tế phát triển giao diện Web (Sử dụng hệ thống Grid 12 cột), để lưới sản phẩm co giãn mượt mà qua các kích thước trên, lập trình viên sẽ áp dụng phân chia cột như sau:

- **Trên màn hình Điện thoại (xs, sm):** Hiển thị **2 cột** sản phẩm trên một hàng. Mỗi sản phẩm chiếm 6 cột của hệ thống (`col-6`). Layout này giúp ảnh sản phẩm đủ to để người dùng nhìn rõ chi tiết và dễ bấm bằng ngón cái.
- **Trên màn hình Máy tính bảng (md):** Hiển thị **3 cột** sản phẩm trên một hàng. Mỗi sản phẩm chiếm 4 cột của hệ thống (`col-md-4`). Giúp cân bằng không gian khi màn hình rộng ra, không bị kéo giãn ảnh quá mức.
- **Trên màn hình Máy tính/Laptop (lg, xl trở lên):** Hiển thị **4 cột** sản phẩm trên một hàng. Mỗi sản phẩm chiếm 3 cột của hệ thống (`col-lg-3`). Đây là tỷ lệ vàng của các trang TMĐT lớn như Shopee, Lazada giúp hiển thị được nhiều sản phẩm nhất trên một màn hình mà không làm người dùng bị rối mắt.

## Câu A3 — Media Queries

### 1. Bảng xác định chiều rộng (width) của `.container` theo từng kích thước màn hình

| Chiều rộng màn hình | `.container` width | Giải thích chi tiết dòng code được áp dụng |
| :--- | :--- | :--- |
| **375px** (iPhone SE) | **100%** | Nhỏ hơn `576px`, không kích hoạt Media Query nào $\rightarrow$ Nhận thuộc tính mặc định ở ngoài cùng: `width: 100%`. |
| **600px** | **540px** | Lớn hơn `576px` nhưng nhỏ hơn `768px` $\rightarrow$ Kích hoạt `@media (min-width: 576px)` $\rightarrow$ Nhận `width: 540px`. |
| **800px** | **720px** | Lớn hơn `768px` nhưng nhỏ hơn `992px` $\rightarrow$ Kích hoạt `@media (min-width: 768px)` $\rightarrow$ Nhận `width: 720px`. |
| **1000px** | **960px** | Lớn hơn `992px` nhưng nhỏ hơn `1200px` $\rightarrow$ Kích hoạt `@media (min-width: 992px)` $\rightarrow$ Nhận `width: 960px`. |
| **1400px** | **1140px** | Lớn hơn `1200px` $\rightarrow$ Kích hoạt Media Query cao nhất là `@media (min-width: 1200px)` $\rightarrow$ Nhận `width: 1140px`. |

---

### 2. Nguyên lý hoạt động của đoạn code CSS trên
Đoạn CSS trên hoạt động theo nguyên lý **Kế thừa và Ghi đè (Cascading)** kết hợp với tư duy **Mobile-First**:
- Trình duyệt sẽ đọc code từ trên xuống dưới. 
- Khi chiều rộng màn hình tăng lên và chạm đến các mốc điều kiện `min-width`, giá trị `width` mới nằm ở phía dưới sẽ được kích hoạt để **ghi đè** lên giá trị cũ ở phía trên.
- Đối với màn hình cực đại như `1400px`, mặc dù nó thỏa mãn tất cả các điều kiện `min-width`, nhưng vì quy tắc đọc từ trên xuống dưới, giá trị `width: 1140px` ở vị trí cuối cùng sẽ là giá trị chốt hạ được áp dụng.

## Câu A4 — SCSS Basics

### 1. Giải thích 4 tính năng chính của SCSS và ví dụ

#### a. Variables (Biến số - `$`)
- **Giải thích:** Cho phép lưu trữ các giá trị được sử dụng lại nhiều lần (như màu sắc, cỡ chữ, font nền...) vào một cái tên biến. Khi cần thay đổi giao diện, chỉ cần sửa giá trị tại nơi khai báo biến, toàn bộ trang web sẽ tự động cập nhật theo.
- **Ví dụ:**
```scss
$primary-color: #007bff;
$base-padding: 15px;

button {
    background-color: $primary-color;
    padding: $base-padding;
}


