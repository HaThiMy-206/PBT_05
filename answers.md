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
```
$primary-color: #007bff;
$base-padding: 15px;

button {
    background-color: $primary-color;
    padding: $base-padding;
}
```
#### b.Nesting (Viết CSS lồng nhau)
Giải thích: Cho phép viết các bộ chọn CSS lồng vào nhau theo đúng cấu trúc hình cây của phân cấp HTML. Tính năng này giúp code gọn gàng, dễ quản lý và tránh việc phải viết lặp đi lặp lại các bộ chọn cha.
- **Ví dụ:**
``` 
.navbar {
    background-color: #333;
    
    .nav-item {
        display: inline-block;
        
        a {
            color: #fff;
            text-decoration: none;
        }
    }
}
```
#### c. Mixins (@mixin và @include)
Giải thích: Định nghĩa một nhóm các thuộc tính CSS có thể tái sử dụng (giống như một hàm trong lập trình), thậm chí có thể truyền tham số vào. Khi cần dùng lại, chỉ cần gọi @include. Tính năng này cực kỳ mạnh mẽ khi viết các thuộc tính cần tiền tố trình duyệt (vendor prefixes) hoặc tạo flexbox/center group nhanh.
- **Ví dụ:**
```
// Khai báo mixin căn giữa bằng Flexbox
@mixin flex-center($direction: row) {
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: $direction;
}

// Sử dụng mixin
.card-wrapper {
    @include flex-center(column);
}
```
#### d. @extend / Inheritance (Kế thừa)
Giải thích: Cho phép một bộ chọn chia sẻ hoặc kế thừa lại toàn bộ các thuộc tính CSS của một bộ chọn khác. Giúp giảm thiểu tối đa việc lặp code (DRY - Don't Repeat Yourself) khi các phần tử có thiết kế gần giống nhau.
- **Ví dụ:**
```
// Định nghĩa một class thông báo cơ bản
.alert-box {
    padding: 15px;
    border: 1px solid #ccc;
    border-radius: 4px;
}

// Class lỗi kế thừa lại class thông báo cơ bản và chỉ đổi màu nền
.alert-danger {
    @extend .alert-box;
    background-color: #f8d7da;
    color: #721c24;
}
```
### 2. Trình duyệt không đọc được file .scss vì:
- Các trình duyệt web (như Chrome, Edge, Safari, Firefox) từ trước đến nay chỉ được thiết kế để hiểu và biên dịch cú pháp CSS tiêu chuẩn.

- Cú pháp của SCSS (như dấu $, lồng nhau, hàm @mixin...) là các cú pháp mở rộng nâng cao, trình duyệt hoàn toàn không có bộ dịch để đọc hiểu trực tiếp được các file có đuôi .scss.
### 3. Bước cần làm để chuyển đổi SCSS $\rightarrow$ CSSĐể trình duyệt có thể hiểu được, chúng ta bắt buộc phải trải qua một bước gọi là Biên dịch (Compilation / Transpilation):
Cài đặt công cụ biên dịch: Lập trình viên sẽ sử dụng một công cụ phần mềm như Sass compiler (hoặc cài extension Live Sass Compiler ngay trên Visual Studio Code).Quá trình biên dịch: Công cụ này sẽ quét file .scss, tự động tính toán các biến, bóc tách cấu trúc lồng nhau, và xuất (compile) ra một file .css truyền thống tương ứng.Liên kết vào HTML: Lập trình viên sẽ dùng thẻ <link> để nhúng file .css đã được biên dịch đó vào file HTML để trình duyệt hiển thị giao diện.

# PHẦN C — PHÂN TÍCH

## Câu C1 — Phân tích trang web thực (VNExpress.net)

### 1. Phân tích sự thay đổi giao diện qua các kích thước màn hình

#### a. Thanh điều hướng (Navigation) thay đổi thế nào?
- **Desktop (1440px):** Thanh điều hướng hiển thị đầy đủ danh mục chính dạng ngang (Thời sự, Góc nhìn, Thế giới, Kinh doanh, Giải trí...). Có menu "Tất cả danh mục" dạng Dropdown mở rộng khi click.
- **Tablet (768px):** Menu ngang bị thu gọn lại, chỉ giữ lại một số danh mục quan trọng nhất. Một số danh mục phụ được đẩy vào trong menu ẩn.
- **Mobile (375px):** Toàn bộ thanh điều hướng ngang biến mất hoàn toàn. Thay vào đó, VNExpress sử dụng nút **Hamburger Menu (Biểu tượng 3 dấu gạch ngang)** ở góc trên. Khi người dùng chạm vào nút này, một danh sách menu dạng dọc (Slide-out menu) mới trượt ra để chọn chuyên mục.

#### b. Lưới nội dung (Content Grid) thay đổi mấy cột?
- **Desktop (1440px):** Layout chia làm **3 cột** rõ rệt: Cột trái (Tin tiêu điểm, ảnh lớn), Cột giữa (Các tin phụ, danh sách tin mới), Cột phải (Tin xem nhiều, Quảng cáo, Tiện ích).
- **Tablet (768px):** Giao diện co về còn **2 cột**: Cột phải (Quảng cáo và tin phụ) bị thu hẹp hoặc đẩy xuống, dồn không gian cho cột nội dung chính hiển thị rõ hơn.
- **Mobile (375px):** Toàn bộ hệ thống lưới chuyển thành **1 cột duy nhất (Single-column Layout)**. Toàn bộ các khối nội dung được xếp chồng lên nhau theo chiều dọc từ trên xuống dưới, giúp người dùng cuộn mượt mà bằng một ngón tay mà không phải vuốt ngang.

#### c. Các phần tử (Elements) bị ẩn trên màn hình Mobile
Để tối ưu không gian chật hẹp trên di động, VNExpress đã chủ động ẩn đi các phần tử sau:
- Các banner quảng cáo lớn ở hai bên rìa trang web (Skyscraper ads).
- Khối "Bình luận nhiều nhất", "Xem nhiều nhất" ở cột phải.
- Các widget phụ như: Bảng giá vàng, thời tiết, tỷ giá ngoại tệ trực tiếp.
- Đoạn mô tả ngắn (Sapo) của các bài tin phụ, di động chỉ hiển thị mỗi Tiêu đề ảnh và Tiêu đề chữ để tiết kiệm diện tích.

#### d. Kích thước phông chữ (Font size) có thay đổi không?
- Cỡ chữ có sự thay đổi rõ rệt để phù hợp với khoảng cách nhìn của mắt người dùng:
  - **Desktop (1440px):** Tiêu đề bài báo lớn (Headline) sử dụng cỡ chữ lớn (khoảng `32px - 36px`), chữ nội dung khoảng `18px`.
  - **Mobile (375px):** Tiêu đề bài báo lớn được hạ xuống còn khoảng `24px - 26px`, chữ nội dung bài viết hạ xuống khoảng `16px` để tránh việc tiêu đề quá dài chiếm hết màn hình điện thoại.

---

### 2. Minh chứng ảnh chụp thực tế trong thư mục project
Các hình ảnh phân tích giao diện và Media Queries tìm thấy từ DevTools của VNExpress đã được lưu trữ đầy đủ trong thư mục dự án theo cấu trúc:
- `screenshots/mobile.jpg` (Giao diện Mobile 375px)
- `screenshots/tablet.jpg` (Giao diện Tablet 768px)
- `screenshots/desktop.jpg` (Giao diện Desktop 1440px)
- `screenshots/media_1.jpg` (Minh chứng luật Media Query 1)
- `screenshots/media_2.jpg` (Minh chứng luật Media Query 2)

