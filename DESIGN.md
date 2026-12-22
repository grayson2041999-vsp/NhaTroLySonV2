# DESIGN.md — Nhà trọ Lý Sơn

Phong cách: **mực navy trên nền sáng mát**. Dựa trên [mẫu Calendly của Refero Styles](https://styles.refero.design/style/9946887b-ffa9-4276-af81-ae6352795afb), chỉnh lại cho app quản lý dùng hằng ngày.

## 1. Nguyên tắc

1. **Việc cần làm đi trước.** Mở app là thấy lợi nhuận, ai chưa đóng và việc cần xử lý.
2. **Một webapp, hai cách bày.** Máy tính để đối chiếu, điện thoại để thao tác nhanh.
3. **Mỗi màn hình một nút chính.** Chỉ hành động chính dùng nền xanh đặc.
4. **Màu có nghĩa.** Xanh lá, cam, đỏ chỉ dùng cho trạng thái, luôn kèm chữ.
5. **Số tiền ghi đủ**, ví dụ `1.850.000 ₫`, chữ số thẳng cột.

## 2. Màu

| Token | Mã | Dùng cho |
|---|---|---|
| `--ink` | `#0b3558` | Chữ chính, tiêu đề, icon |
| `--muted` | `#476788` | Chữ phụ, nhãn |
| `--primary` | `#006bff` | Nút chính, mục đang chọn, cột "Thu" |
| `--primary-ink` | `#004eba` | Link, chữ trên nền xanh nhạt |
| `--primary-soft` | `#e6f0ff` | Nền mục đang chọn |
| `--canvas` | `#f8f9fb` | Nền trang |
| `--surface` | `#ffffff` | Thẻ, bảng, hộp thoại |
| `--fill` | `#f0f3f8` | Nền phụ, hover, thanh tiến độ |
| `--line` | `#d4e0ed` | Viền, đường kẻ |
| `--chart-2` | `#a6bbd1` | Cột "Chi" trong biểu đồ |

### Trạng thái

| Nghĩa | Chữ | Nền |
|---|---|---|
| Đã thu, có lãi, còn hạn | `#0f6b47` | `#e3f5ec` |
| Chưa đóng, sắp hết hạn, đến hạn | `#8a4b00` | `#fff1db` |
| Quá hạn, lỗ, xoá | `#b42318` | `#fdecea` |

Không dùng `#000000` cho chữ. Không dùng gradient hay mảng màu trang trí.

## 3. Chữ

Font **Manrope** (thay Gilroy, miễn phí, có tiếng Việt), dự phòng `system-ui, sans-serif`.

| Vai trò | Cỡ / đậm / giãn dòng |
|---|---|
| Số chính | 28px / 700 / 1.2 |
| Tiêu đề trang | 22px / 700 / 1.3 |
| Tiêu đề thẻ | 16px / 700 / 1.4 |
| Nội dung | 15px / 500 / 1.5 |
| Nhãn, chữ phụ | 13px / 500 / 1.45 |

- Không nhỏ hơn 12px. Ô nhập trên điện thoại tối thiểu 16px để iPhone không tự phóng to.
- Viết hoa chữ đầu câu, không viết hoa toàn bộ.
- Số tiền dùng `font-variant-numeric: tabular-nums`.

## 4. Khoảng cách, bo góc, bóng

- Bước 4px: 4, 8, 12, 16, 24, 32.
- Đệm trong thẻ: 20px trên máy tính, 16px trên điện thoại.
- Bo góc: nút và ô nhập 8px, thẻ 16px, nhãn trạng thái bo tròn.
- Thẻ dùng viền 1px, không bóng. Bóng ánh xanh chỉ dành cho hộp thoại và nút nổi: `0 8px 15px rgba(71,103,136,.08), 0 30px 50px rgba(71,103,136,.16)`.

## 5. Bố cục

| | Dưới 900px | Từ 900px |
|---|---|---|
| Điều hướng | Thanh dưới: Tổng quan, Phòng, **+**, Thu chi, Thêm | Menu trái 232px |
| Nội dung | Một cột | Lưới nhiều cột, tối đa 1200px |
| Danh sách | Thẻ hoặc dòng gọn | Bảng |
| Hộp thoại | Trượt từ dưới lên | Giữa màn hình, rộng 480px |

Bộ chọn nhà và tháng nằm đầu trang và giữ nguyên khi chuyển màn hình.

## 6. Thành phần

- **Nút:** cao tối thiểu 44px. Chính: nền xanh. Phụ: nền trắng có viền. Xoá: chữ đỏ, luôn hỏi lại.
- **Nhãn trạng thái:** chữ 12px đậm, nền nhạt, ghi rõ nghĩa ("Chưa đóng"), không chỉ dùng chấm màu.
- **Ô phòng:** tên phòng, loại, số người/tối đa, trạng thái thu tiền. Phòng trống dùng viền nét đứt.
- **Biểu đồ:** cột đôi Thu/Chi, có chú thích và số liệu khi chạm.
- **Trạng thái rỗng:** nói rõ đang trống và gợi ý bước tiếp theo.
- **Icon:** Lucide, nét mảnh. Nút chỉ có icon phải có nhãn cho trình đọc màn hình.

## 7. Câu chữ

- Ngắn, dùng động từ: "Ghi thu chi", "Gia hạn", "Khoá tháng".
- Báo lỗi nói rõ cách sửa: "Nhập số tiền lớn hơn 0".
- Dùng thống nhất: *khách*, *phòng*, *thu*, *chi*, *khoá tháng*.

## 8. Dễ tiếp cận

- Độ tương phản chữ tối thiểu 4.5:1.
- Dùng được bằng bàn phím, viền focus xanh 2px.
- Tôn trọng cài đặt giảm chuyển động.
