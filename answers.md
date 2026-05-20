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




