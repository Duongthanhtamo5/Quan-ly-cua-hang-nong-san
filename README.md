#  KỊCH BẢN KIỂM THỬ HỆ THỐNG QUẢN LÝ NÔNG SẢN


## 1. Phân hệ Quản lý Kho & Giá vốn
| ID | Nội dung kiểm thử | Các bước thực hiện | Kết quả mong đợi |
|:---|:---|:---|:---|
| **TC01** | Tính giá vốn TB (Lần đầu) | Kiểm tra sản phẩm Cà chua đang có tồn kho 23kg trong bảng Quản lý. | Giá vốn trung bình hiển thị chính xác là **9,034đ**. |
| **TC02** | Tính giá vốn TB (Cộng dồn) | Nhập thêm 10kg Cà chua với giá 17,861đ (để khớp tổng vốn mới). | Giá vốn TB tự động cập nhật thành **11,709đ**. <br>*(Công thức: [(23*9034) + (10*17861)] / 33)* |

---

## 2. Phân hệ Bán hàng & Lợi nhuận
| ID | Nội dung kiểm thử | Các bước thực hiện | Kết quả mong đợi |
|:---|:---|:---|:---|
| **TC03** | Chốt giá vốn đơn hàng | Bán 2kg Cà chua (vốn TB lúc này là 11,709đ). | Database bảng `chi_tiet_hoa_don` lưu đúng `gia_von = 11709`. |
| **TC04** | Kiểm tra Lợi nhuận | Xem báo cáo đơn hàng Cà chua (Bán giá 16,000đ/kg). | Lợi nhuận tăng đúng **8,582đ**. <br>*(Công thức: (16000 - 11709) * 2)* |
| **TC05** | Kiểm tra Doanh thu | Xem thẻ KPI Tổng doanh thu trên Dashboard. | Tổng doanh thu tăng thêm **32,000đ** (2kg * 16k). Tổng doanh thu đạt **583,700đ**. |
| **TC06** | Bán quá tồn kho | Bán 100kg trong khi kho chỉ còn 31kg. | Hệ thống báo lỗi "Không đủ hàng trong kho" và ngăn thanh toán. |

---

## 3. Phân hệ Báo cáo & Thống kê
| ID | Nội dung kiểm thử | Các bước thực hiện | Kết quả mong đợi |
|:---|:---|:---|:---|
| **TC07** | Lọc dữ liệu theo ngày | Chọn bộ lọc Từ ngày 10/05 đến 11/05. | Chỉ hiển thị các hóa đơn và biểu đồ trong khoảng thời gian đã chọn. |
| **TC08** | Sắp xếp lịch sử hủy | Mở tab Kho & Hàng hủy. | Danh sách hàng hủy hiển thị theo ID tăng dần (1, 2, 3...) chính xác. |

---

## 4. Kiểm thử giao diện & Hệ thống
- [x] Chuyển đổi giữa các Tab Dashboard, Báo cáo, Sản phẩm mượt mà.
- [x] Thông tin chào mừng hiển thị đúng tên: **Dương Tâm**.
- [x] Biểu đồ cột tự động cập nhật ngay sau khi thanh toán hóa đơn thành công.
