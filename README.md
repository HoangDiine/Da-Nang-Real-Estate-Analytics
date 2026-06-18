# Real Estate Analytics Da Nang

## Giới thiệu
Real Estate Analytics Da Nang là dự án phân tích dữ liệu bất động sản tại thành phố Đà Nẵng nhằm hỗ trợ nhà đầu tư, người mua và các bên liên quan đánh giá thị trường bất động sản dựa trên dữ liệu thực tế được thu thập từ Batdongsan.com.vn. Dự án ứng dụng quy trình KDD (Knowledge Discovery in Databases), phân tích dữ liệu và các thuật toán khai phá dữ liệu để phát hiện bất động sản có giá bất thường, dự đoán giá trị bất động sản và đưa ra các khuyến nghị đầu tư.

Nguồn:

---

## Mục tiêu dự án

### 1. Phát hiện bất động sản có giá bất thường

- Xác định các bất động sản được đăng bán với giá quá cao hoặc quá thấp so với mặt bằng thị trường.
- Hỗ trợ người mua tránh các rủi ro về giá và pháp lý.

### 2. Dự đoán giá bất động sản

- Xây dựng mô hình Machine Learning để dự đoán giá dựa trên các đặc trưng:
  - Vị trí
  - Diện tích
  - Số phòng ngủ
  - Số phòng tắm
  - Nội thất
  - Loại hình bất động sản
  - Tình trạng pháp lý

### 3. Phân tích xu hướng thị trường

- Xác định khu vực có giá trị đầu tư cao.
- Phân tích sự khác biệt giữa các quận, phường và loại hình bất động sản.
- Tìm kiếm các tín hiệu thị trường tiềm năng.

### 4. Đưa ra khuyến nghị đầu tư

- Hỗ trợ nhà đầu tư lựa chọn khu vực phù hợp.
- Đánh giá tiềm năng tăng trưởng của từng phân khúc bất động sản.

---

## Chức năng chính

### Thu thập dữ liệu tự động
Dữ liệu được thu thập từ:
- Batdongsan.com.vn

Công nghệ sử dụng:
- Python
- Selenium
- BeautifulSoup

Thông tin được thu thập:
- Địa chỉ
- Quận / Phường
- Giá bán
- Diện tích
- Số phòng ngủ
- Số phòng tắm
- Hướng nhà
- Hướng ban công
- Pháp lý
- Nội thất
- Loại hình bất động sản
- Ngày đăng tin

---

### Tiền xử lý dữ liệu

- Xử lý dữ liệu thiếu (Missing Values)
- Chuẩn hóa dữ liệu
- Mã hóa dữ liệu phân loại bằng One-Hot Encoding
- Chuyển đổi dữ liệu sang định dạng phù hợp cho Machine Learning

---

### Phân tích dữ liệu khám phá (EDA)
Dự án cung cấp:
- Phân bố loại hình bất động sản
- Phân bố nội thất
- Phân tích giá theo quận
- Phân tích giá theo loại hình bất động sản
- So sánh giá trung bình giữa các khu vực

Các phát hiện nổi bật:
- Nhà mặt phố có giá trị cao nhất.
- Ngũ Hành Sơn, Sơn Trà và Hải Châu là các khu vực có giá trung bình cao.
- Chung cư và nhà riêng là phân khúc phục vụ nhu cầu ở thực lớn nhất.

---

### Phân tích tương quan
Đánh giá mức độ ảnh hưởng của các yếu tố tới giá bất động sản:
- Số phòng ngủ
- Số phòng tắm
- Diện tích
- Nội thất
- Loại hình bất động sản

Kết quả cho thấy:
- Số phòng ngủ và số phòng tắm là các yếu tố ảnh hưởng mạnh nhất đến giá.
- Diện tích có ảnh hưởng nhưng không phải yếu tố quyết định duy nhất.
- Yếu tố vị trí cần được xử lý riêng do là dữ liệu phân loại.

---

### Mô hình dự đoán giá bất động sản
Thuật toán sử dụng:
- Decision Tree

Đầu ra:
- Giá bất động sản dự đoán
- Đánh giá các yếu tố ảnh hưởng đến giá
- Hỗ trợ ra quyết định đầu tư

---

### Khai phá luật kết hợp

- Tìm kiếm các mối quan hệ thường xuất hiện cùng nhau giữa:
  - Khu vực
  - Loại hình bất động sản
  - Nội thất
  - Pháp lý
  - Mức giá

Giúp phát hiện các mẫu hành vi và xu hướng thị trường.

---

## Công nghệ sử dụng
| Thành phần | Công nghệ |
| --- | --- |
| Data Crawling | Python, Selenium, BeautifulSoup |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-Learn |
| Data Mining | Decision Tree, Association Rules |
| Storage | CSV |

---

## Kết quả đạt được

- Thu thập dữ liệu bất động sản Đà Nẵng từ nguồn thực tế.
- Xây dựng bộ dữ liệu phục vụ phân tích thị trường.
- Phân tích xu hướng giá bất động sản theo khu vực.
- Xây dựng mô hình dự đoán giá bất động sản.
- Phát hiện các bất động sản có giá bất thường.
- Hỗ trợ người dùng và nhà đầu tư ra quyết định hiệu quả hơn.

---

## Giá trị thực tiễn

### Đối với người mua

- Đánh giá giá trị thực của bất động sản.
- Giảm rủi ro mua phải tài sản bị thổi giá.

### Đối với nhà đầu tư

- Xác định khu vực tiềm năng.
- Phân tích cơ hội đầu tư theo từng phân khúc.

### Đối với thị trường

- Góp phần minh bạch hóa thông tin bất động sản.
- Hỗ trợ phát hiện các bất thường về giá.

---

## Nhóm thực hiện
Nhóm 1 – Phân tích Bất động sản Đà Nẵng.