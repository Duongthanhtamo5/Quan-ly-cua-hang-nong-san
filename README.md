# KỊCH BẢN KIỂM THỬ HỆ THỐNG QUẢN LÝ NÔNG SẢN

Dưới đây là các kịch bản kiểm thử (Test Cases) trọng tâm để đảm bảo hệ thống tính toán **Giá vốn**, **Doanh thu** và **Lợi nhuận** chính xác theo phương pháp Bình quân gia quyền.

---

## 1. Phân hệ Quản lý Kho & Giá vốn
| ID | Nội dung kiểm thử | Các bước thực hiện | Kết quả mong đợi |
|:---|:---|:---|:---|
| TC01 | Tính giá vốn TB (Lần đầu) | Nhập 10kg Cà chua giá 10,000đ | Giá vốn TB hiển thị là 10,000đ |
| TC02 | Tính giá vốn TB (Cộng dồn) | Nhập tiếp 10kg Cà chua giá 20,000đ | Giá vốn TB tự động cập nhật thành 15,000đ |

---

## 2. Phân hệ Bán hàng & Lợi nhuận
| ID | Nội dung kiểm thử | Các bước thực hiện | Kết quả mong đợi |
|:---|:---|:---|:---|
| TC03 | Chốt giá vốn đơn hàng | Bán 2kg Cà chua (vốn 15k) | Database bảng `chi_tiet_hoa_don` lưu đúng `gia_von = 15000` |
| TC04 | Kiểm tra Lợi nhuận | Xem báo cáo đơn hàng trên (Bán 25k/kg) | Lợi nhuận tăng đúng 20,000đ ( (25-15) * 2 ) |
| TC05 | Bán quá tồn kho | Bán 100kg trong khi kho còn 5kg | Hệ thống báo lỗi "Không đủ hàng trong kho" |

---

## 3. Phân hệ Báo cáo & Thống kê
| ID | Nội dung kiểm thử | Các bước thực hiện | Kết quả mong đợi |
|:---|:---|:---|:---|
| TC06 | Lọc dữ liệu theo ngày | Chọn Từ ngày 10/05 đến 11/05 | Chỉ hiển thị các hóa đơn trong khoảng thời gian này |
| TC07 | Sắp xếp lịch sử hủy | Mở tab Kho & Hàng hủy | Danh sách hàng hủy hiển thị theo ID tăng dần (1, 2, 3...) |

---

## 4. Kiểm thử giao diện & Hệ thống
- [x] Các nút bấm không bị văng app (Crash).
- [x] Chuyển đổi giữa các Tab mượt mà.
- [x] Thông tin chào mừng hiển thị đúng tên: **Dương Tâm**.
