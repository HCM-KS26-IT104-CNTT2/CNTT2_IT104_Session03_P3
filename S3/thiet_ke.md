# Thiết kế trang hướng dẫn bỏ rác của khu trọ

Khu trọ (hư cấu) vừa đặt hai loại thùng rác. Tuần đầu xe thu gom trả lại ba thùng vì bỏ lẫn, tờ hướng dẫn dán ở cầu thang bị mưa ướt. Trang này thay tờ giấy đó: đọc được trên điện thoại, chia thành các vùng rõ ràng.

## 1. Sơ đồ vùng (vẽ trước khi viết mã)

```text
body
  header                       phần đầu trang
    p                          tên khu trọ
    nav                        thanh điều hướng (4 liên kết)
      ul > li > a              3 liên kết nhảy trong trang, 1 liên kết ra ngoài
  main                         nội dung chính
    article                    bài hướng dẫn trọn ý
      h1                       tiêu đề của trang
      p                        câu dẫn
      section #phan-loai       mục 1: bỏ gì vào thùng nào
        h2
        h3 + ul                thùng xanh: 4 ý ngang hàng
        h3 + ul                thùng cam: 4 ý ngang hàng
        h3 + ul                không bỏ vào hai thùng: 3 ý ngang hàng
      section #cac-buoc        mục 2: các bước bỏ rác
        h2
        ol                     4 bước có thứ tự
      section #lich-thu-gom    mục 3: lịch thu gom
        h2
        table                  hàng tên cột (thead) + 5 hàng dữ liệu (tbody)
      section #bi-tra-lai      mục 4: khi thùng bị xe thu gom trả lại
        h2
        p, ol
  aside                        nội dung phụ, nằm ngoài article và section
    h2
    p, ul                      gợi ý giảm rác từ phòng trọ (liên quan gián tiếp)
  footer                       chân trang, một câu
```

Lý do chọn thẻ:

- Bài hướng dẫn tự đứng được một mình nên dùng `article`; mỗi mục có tiêu đề riêng nên dùng `section`.
- Ba nhóm ý ngang hàng (không có thứ tự) dùng `ul`; các bước làm theo thứ tự dùng `ol`.
- Lịch thu gom có cột và hàng nên dùng `table`, hàng tên cột đặt ở `thead` bằng `th`.
- Gợi ý giảm rác liên quan gián tiếp đến bài nên dùng `aside`, đặt sau `main`, ngoài `article` và `section`.

## 2. Vùng dự kiến và vai trò đo được ở ngăn Accessibility

Đo bằng Chrome, mở `index.html` và đọc cây trợ năng của trang.

| Vùng dự kiến | Thẻ | Vai trò đo được ở ngăn Accessibility |
|---|---|---|
| Phần đầu trang | `header` | banner |
| Thanh điều hướng | `nav` | navigation |
| Nội dung chính | `main` | main |
| Bài hướng dẫn | `article` | article |
| Nội dung phụ, ngoài bài hướng dẫn | `aside` | complementary |
| Chân trang | `footer` | contentinfo |
| Bảng lịch thu gom | `table` | table; hàng tên cột có 3 columnheader |
| Bốn mục của bài | `section` | không hiện vùng riêng (section chưa có tên nên không thành vùng); tiêu đề `h2` của mỗi mục đọc ra là heading cấp 2 |

Trang có đúng 5 vùng chính: banner, navigation, main, complementary, contentinfo (thêm `article` nằm trong main).

## 3. Bảng tự kiểm

| Điều cần kiểm | Công cụ | Kết quả |
|---|---|---|
| Khung nội dung phụ (đặt ngoài bài hướng dẫn) là vùng | Ngăn Accessibility của DevTools | Vai trò complementary; phần tử cha của `aside` là `body`, không nằm trong `article` hay `section` |
| Số vùng của trang | Ngăn Accessibility | 5 vùng: banner, navigation, main, complementary, contentinfo |
| Thanh điều hướng có từ 3 liên kết, ít nhất 1 liên kết nhảy trong trang | Trình duyệt, bấm từng liên kết | 4 liên kết: 3 liên kết nhảy trong trang, 1 liên kết ra `example.com`; bấm 3 liên kết đầu, địa chỉ thành `#phan-loai`, `#lich-thu-gom`, `#bi-tra-lai` và mục tương ứng hiện trong khung nhìn |
| Bảng lịch thu gom có hàng tên cột | Ngăn Accessibility | Bảng có 3 columnheader (Ngày, Giờ xe tới, Thùng được thu) và 5 hàng dữ liệu |
| Ít nhất 3 mục có tiêu đề; một nhóm ý ngang hàng từ 3 mục | Dàn tiêu đề và thẻ Elements | 4 `section`, mỗi mục có một `h2`; ba danh sách không thứ tự có 4, 4 và 3 mục |
| Một `h1`, cấp tiêu đề không nhảy bậc | Dàn tiêu đề | 1 `h1`, các mục là `h2`, ba tiêu đề `h3` nằm trong mục đầu |
| HTML hợp lệ | Trình kiểm W3C (bản `vnu` chạy trên máy) | 0 lỗi, 0 cảnh báo |
| Đúng phạm vi kiến thức: không `div`, không ARIA, không CSS, không JavaScript, không thẻ hoặc thuộc tính chưa học | Bộ kiểm chung của môn (script) | 31/31 mục đạt |
| Điện thoại 390 px | Trình duyệt, chế độ 390 px | `scrollWidth` 390: không cuộn ngang; đọc được; không lỗi tải tệp |
