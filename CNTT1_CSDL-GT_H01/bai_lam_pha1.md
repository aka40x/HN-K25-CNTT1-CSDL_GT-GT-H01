# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Trịnh Huy Hoàng  
- **Lớp:** K25-CNTT1
- **Link repository:** https://github.com/aka40x/HN-K25-CNTT1-CSDL_GT-GT-H01
- **Hệ điều hành (Windows/macOS):** Windows
- **Phiên bản Python (gõ `python --version`):** 3.14.5

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_khach_tiem | O(n) | Duyệt tuần tự từ đầu, xấu nhất kiểm tra cả n khách tiêm. |
| loc_trung | O(n²) | Mỗi khách tiêm gọi `not in ket_qua` là quét một list dài tới n, lặp n lần. |
| goi_het | O(n²) | Mỗi lần `pop(0)` phải dồn cả list lên một ô (O(n)) và gọi n lần. |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x] huy_tiem
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
la_doi_xung("VXXV")

```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range

```

### b) Nguyên nhân

Mã độ dài chẵn bị cắt hai đầu dần dần đến chuỗi rỗng "" mà không bao giờ có độ dài đúng 1, nên điều kiện dừng `len(ma) == 1` không chạy và `ma[0]` bị gọi trên chuỗi rỗng. Sửa thành `len(ma) <= 1`.
