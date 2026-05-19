### 1. Quy tắc sử dụng Danh từ hay Động từ trong URL
* **Đúng hay sai:** **ĐÚNG**. RESTful API yêu cầu sử dụng danh từ (thường ở số nhiều) để đại diện cho tập hợp tài nguyên và tuyệt đối không sử dụng động từ trên đường dẫn URL.
* **Ví dụ:**
    * *Đúng:* `GET /api/v1/books` (Lấy danh sách sách).
    * *Sai:* `GET /api/v1/getAllBooks` (Chứa động từ `getAll`).

### 2. Ví dụ cho API quản lý sinh viên
* **2 ví dụ ĐÚNG:**
    * `GET /api/v1/students` (Lấy danh sách toàn bộ sinh viên).
    * `DELETE /api/v1/students/{id}` (Xóa một sinh viên cụ thể theo mã ID).
* **2 ví dụ SAI:**
    * `POST /api/v1/createStudent` (Sai vì chứa động từ hành động `createStudent`).
    * `GET /api/v1/students/{id}/delete` (Sai vì chứa động từ hành động `delete` ở cuối URL).

---

### 3. Bảng phân mục đích các phương thức HTTP

| Method | Mục đích chính | Có body không? (thường) |
| :--- | :--- | :--- |
| **GET** | Truy vấn/Đọc dữ liệu từ Server (danh sách hoặc chi tiết). | **Không** |
| **POST** | Tạo mới một tài nguyên trên Server. | **Có** |
| **PUT** | Cập nhật/Thay thế toàn bộ thông tin của một tài nguyên theo ID. | **Có** |
| **PATCH** | Cập nhật cục bộ (chỉ sửa một vài trường thông tin) của tài nguyên. | **Có** |
| **DELETE** | Xóa bỏ một tài nguyên khỏi hệ thống theo ID. | **Không** |

---

### 4. Phân biệt PUT và PATCH qua ví dụ nhỏ
Giả sử có một sản phẩm gốc ban đầu: `{ "id": 1, "name": "Bút bi", "price": 5000 }`.

* **Trường hợp dùng PUT /products/1 với body `{ "name": "Bút mực" }`:**
    * *Sản phẩm sau khi cập nhật:* `{ "id": 1, "name": "Bút mực", "price": null }` (hoặc `price: 0` / biến mất tùy cấu hình hệ thống).
    * *Giải thích:* Do `PUT` ghi đè toàn bộ đối tượng, trường `price` không được truyền lên trong body sẽ bị coi là bị xóa hoặc đưa về giá trị rỗng/mặc định.
* **Trường hợp dùng PATCH /products/1 với cùng body `{ "name": "Bút mực" }`:**
    * *Sản phẩm sau khi cập nhật:* `{ "id": 1, "name": "Bút mực", "price": 5000 }`.
    * *Giải thích:* Do `PATCH` chỉ cập nhật cục bộ những trường được gửi lên, trường `price` không truyền lên vẫn được giữ nguyên vẹn giá trị cũ (5000).

---

### 5. Bảng ý nghĩa các mã trạng thái HTTP (Status Codes)

| Mã | Ý nghĩa | Tình huống ví dụ |
| :--- | :--- | :--- |
| **200** | **OK**: Yêu cầu xử lý thành công và trả về dữ liệu. | Client gửi `GET` lấy thông tin sinh viên thành công, nhận về JSON chứa thông tin. |
| **201** | **Created**: Tạo mới tài nguyên thành công. | Client gửi `POST` để thêm sinh viên mới, Server tạo thành công trong DB. |
| **204** | **No Content**: Xử lý thành công nhưng không có dữ liệu trả về trong body. | Thực hiện lệnh `DELETE` xóa sinh viên thành công, hệ thống chỉ trả về mã 204 mà không kèm chữ gì. |
| **400** | **Bad Request**: Yêu cầu sai cú pháp hoặc thiếu dữ liệu bắt buộc. | Gửi thông tin thêm sinh viên mới nhưng cấu trúc JSON bị thiếu trường tên (`name`). |
| **404** | **Not Found**: Không tìm thấy tài nguyên yêu cầu. | Client truy cập vào URL lấy chi tiết sinh viên với ID không tồn tại trên hệ thống. |
| **500** | **Internal Server Error**: Lỗi hệ thống từ phía Server. | Cơ sở dữ liệu (Database) bị sập hoặc code Backend bị lỗi logic xử lý (NullPointerException). |