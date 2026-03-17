# 📚 Dự án Quản lý Bán Sách (FE-BANSACH)

Đây là mã nguồn Frontend cho dự án website Bán Sách, được xây dựng với các công nghệ web hiện đại, giao diện trực quan và tích hợp đầy đủ các chức năng cho cả người dùng mua hàng (Client) lẫn quản trị viên (Admin).

---

## 🚀 Công nghệ sử dụng
Dự án được phát triển dựa trên hệ sinh thái React với các thư viện và công cụ mạnh mẽ:

- **Core:** [React 18](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- **Build Tool:** [Vite](https://vitejs.dev/) (Tối ưu tốc độ build và HMR cực nhanh)
- **Routing:** [React Router v6](https://reactrouter.com/) (Quản lý điều hướng mượt mà, hỗ trợ Protected Routes)
- **UI Framework/Styling:**
  - [Ant Design (antd)](https://ant.design/) & [@ant-design/pro-components](https://procomponents.ant.design/) (Thư viện UI chuyên nghiệp, đặc biệt mạnh mẽ cho trang Admin)
  - [Tailwind CSS v4](https://tailwindcss.com/) (Utility-first CSS, thiết kế giao diện nhanh chóng và responsive)
  - SCSS/CSS thuần (Tùy chỉnh linh hoạt)
- **HTTP Client/Fetching:** [Axios](https://axios-http.com/)
- **Icons:** `@ant-design/icons`, `react-icons`
- **Utilities:**
  - `xlsx` & `file-saver`: Hỗ trợ Export/Import dữ liệu Excel.
  - `react-countup`: Tạo hiệu ứng số đếm.
  - `react-spinners`: Hiển thị loading chuyên nghiệp.
  - `uuid`: Tạo chuỗi định danh duy nhất.
  - `async-mutex`: Xử lý đồng bộ các request (như refresh token).

---

## 🌟 Chức năng chính (Features)

### 🛒 1. Giao diện Người dùng (Client Page)
- **Trang chủ (Home):** Hiển thị danh sách sách nổi bật, phân trang, lọc sản phẩm.
- **Xác thực (Auth):**
  - Đăng nhập (Login).
  - Đăng ký (Register).
- **Chi tiết sản phẩm (Book Details):** Xem thông tin chi tiết về sách, tác giả, giá tiền, hình ảnh.
- **Giỏ hàng & Thanh toán (Order):** Quản lý giỏ hàng, thực hiện các bước thanh toán đơn hàng.
- **Lịch sử mua hàng (History):** Xem lại các đơn hàng đã đặt và trạng thái.

### ⚙️ 2. Giao diện Quản trị (Admin Dashboard)
- **Dashboard:** Thống kê tổng quan về doanh thu, số lượng đơn hàng, người dùng bằng Chart/Số liệu (react-countup).
- **Quản lý Tài khoản (User):** Xem, thêm, sửa, xóa người dùng.
- **Quản lý Sản phẩm/Sách (Book):** CRUD thông tin sách, tính năng Upload ảnh, phân loại. Hỗ trợ import/export file Excel.
- **Quản lý Đơn hàng (Order):** Theo dõi trạng thái đơn hàng của hệ thống.

---

## 🔐 Tài khoản Trải nghiệm Admin

Để đăng nhập và trải nghiệm các chức năng quản trị hệ thống, bạn vui lòng sử dụng thông tin tài khoản sau:

- **Tài khoản (Email):** `guest@gmail.com`
- **Mật khẩu:** `123456`

---

## 🛠 Hướng dẫn Cài đặt & Khởi chạy

Yêu cầu môi trường mạng cài đặt `Node.js` (phiên bản 16 trở lên).

1. **Clone dự án (nếu dùng git) hoặc vào thư mục code:**
   ```bash
   cd FE-BANSACH
   ```

2. **Cài đặt các gói phụ thuộc (Dependencies):**
   ```bash
   npm install
   ```

3. **Khởi chạy môi trường Dev (Development):**
   ```bash
   npm run dev
   ```
   > Ứng dụng sẽ chạy ở chế độ dev với Vite tại địa chỉ `http://localhost:5173` (hoặc cổng hiển thị trên Terminal).

4. **Biên dịch để Deploy (Production Build):**
   ```bash
   npm run build
   ```
   > File tĩnh dùng để host sẽ được xuất vào thư mục `dist`.

---

> *Phát triển và bảo trì bởi đội ngũ dự án. Chúc bạn có trải nghiệm tuyệt vời với ứng dụng!*
