# BÁO CÁO PHÂN TÍCH DỮ LIỆU KHÁM PHÁ & THỐNG KÊ CHUYÊN SÂU (EDA & STATISTICAL ANALYSIS REPORT)
## Khách hàng: Ban Giám đốc Chuỗi Phúc Long Coffee & Tea
- **Người thực hiện:** Customer Data Analyst — Phúc Long Coffee & Tea
- **Phạm vi dữ liệu:** `phuclong_pos_orders.csv` (460 đơn hàng, 01/10/2024 – 31/10/2024), `phuclong_menu_items.csv` (35 SKU), `phuclong_customer_ratings.csv` (460 phiếu đánh giá nối 1-1 theo `Order_Code`).
- **Tệp dữ liệu & biểu đồ đầu ra đi kèm:**
  - `aov_distribution.png` — Biểu đồ phân phối tần số AOV (`Net_Amount`) kèm mốc `Q1`, `Q2 (Median)`, `Q3` và `Mean`.
  - `phuclong_pos_orders_cleaned.csv` — Bộ dữ liệu POS đã chuẩn hóa, gắn cờ `Is_Outlier`, `Outlier_Type`, `Order_Segment`, `Gross_Amount`, `Discount_Percent`.
  - `correlation_heatmap.png` — Biểu đồ nhiệt ma trận tương quan Pearson 4 biến.

> **Ghi chú minh bạch về ánh xạ tên trường (Schema Mapping):**
> 1. Cột giá trị đơn hàng thực thu trong `phuclong_pos_orders.csv` có tên thực tế là **`Net_Amount`** (tương ứng `Total_Amount`), thỏa mãn 100% công thức `Quantity * Unit_Price - Discount_Amount == Net_Amount` với tổng doanh thu thuần đối soát **31,823,000 VNĐ** trên **460 đơn hàng** (không phải 60 đơn).
> 2. Biến tỷ lệ chiết khấu được tính chính xác theo công thức `Discount_Percent = (Discount_Amount / (Quantity * Unit_Price)) * 100`.
> 3. Biến điểm hài lòng khách hàng **`Customer_Rating`** (tương ứng `CSAT_Rating`) được tích hợp 1-1 từ tệp `phuclong_customer_ratings.csv` theo khóa `Order_Code` (khớp 460/460 đơn, 0 giá trị thiếu).
> 4. Tệp POS hiện không có cột `Customer_Group` (thay bằng ngữ cảnh kênh `Order_Channel` & định dạng cửa hàng `Store_Format`) và lưu ở độ chi tiết **1 `Order_Code` = 1 `SKU` duy nhất** (460/460 mã đơn không trùng lặp), ảnh hưởng trực tiếp đến phép đo Market Basket tại Mục 5.

---

## 1. Executive Summary (Tóm tắt điều hành)

1. **Hành vi chi tiêu phổ thông lệch phải mạnh (Right-skewed, $\text{Skewness} = +1.49$):** Giá trị đơn hàng trung bình (`Mean = 69,180 VNĐ`) cao hơn trung vị (`Median = 52,000 VNĐ`) tới **+33.04%**, và có tới **69.78% khách hàng (`321/460` đơn)** chi tiêu thấp hơn mức trung bình. Ban Giám đốc nên lấy **Median (`52,000 VNĐ`)** làm chuẩn định giá/upsell cho khách hàng phổ thông và dùng **Mean** riêng cho dự báo tổng doanh thu.
2. **14 đơn Outlier hoàn toàn hợp lệ & nhóm Đơn lớn dẫn dắt doanh thu:** Theo quy tắc Tukey $1.5 \times \text{IQR}$ (`Upper Bound = 162,000 VNĐ`), có **14 đơn dị biệt đuôi trên (`3.04%` số đơn, đóng góp `8.78%` doanh thu)** và **0 đơn dị biệt đuôi dưới**. Đối chiếu với `phuclong_menu_items.csv` xác nhận **100% khớp giá niêm yết** — đây đều là đơn đặt nhóm hợp lệ (3–4 ly), không phải lỗi POS. Về phân đoạn, nhóm **Đơn lớn (`> 96,000 VNĐ`)** chỉ chiếm **24.78% số đơn** nhưng tạo ra **45.77% tổng doanh thu** (14.565 triệu VNĐ).
3. **Khuyến mãi đi kèm CSAT thấp hơn chủ yếu do biến nhiễu thời gian chờ, không chứng minh quan hệ nhân quả:** Tương quan Pearson giữa `Discount_Percent` và `Total_Amount` dương nhẹ ($r = +0.1289$), còn giữa `Discount_Percent` và `CSAT_Rating` mang dấu âm ($r = -0.2297$). Tuy nhiên, dữ liệu không có đơn nào nằm trong dải giảm giá 20–30% (62/64 đơn giảm giá thực chất nằm trong 2.4%–15%, chỉ có 2 đơn Topping giảm 50%). Nguyên nhân sâu xa kéo giảm CSAT nằm ở **thời gian chờ pha chế** ($r(\text{Prep\_Wait\_Minutes}, \text{CSAT}) = -0.8952$): đơn có mã giảm giá thường là đơn nhiều ly (`2.50` ly vs `1.32` ly) và tập trung trên app giao hàng (`GrabFood` 22%), dẫn đến thời gian chờ trung bình tăng lên **16.17 phút** (so với **11.87 phút** ở đơn không khuyến mãi).
4. **Khoảng trống dữ liệu giỏ hàng & Cơ hội tăng trưởng Bánh ngọt giờ trưa:** Do hệ thống POS hiện xuất ở mức 1 `SKU`/đơn, tỷ lệ đồng xuất hiện Đồ uống + Bánh ngọt trong cùng 1 hóa đơn là **không thể quan sát trực tiếp (`0/460` đơn)**. Khi đo bằng chỉ số thay thế (*Tỷ lệ đơn Bakery / đơn Đồ uống*), toàn chuỗi mới đạt **6.63%** (`27/407`), đạt đỉnh ở **Ca trưa (`10.09%` khung 11h–13h; riêng mốc 11h đạt `18.00%`)**, cao hơn rõ rệt so với Ca tối (`6.52%`) và Ca sáng (`2.38%`). Việc triển khai **2 Combo Đồ uống + Bánh ngọt mức giá 59,000 VNĐ và 75,000 VNĐ** (giữ biên lợi nhuận gộp `61.3%–63.6%`, tăng thêm `+7,000 VNĐ` lợi nhuận gộp/đơn) kết hợp nâng cấp dữ liệu POS cấp độ dòng hàng (`Order_Line_Items`) sẽ tạo đòn bẩy trực tiếp cho mục tiêu nâng Attach Rate khung giờ trưa lên **30%**.

---

## 2. Bảng thống kê mô tả AOV & Nhận định phân phối (Nhiệm vụ 1)

### 2.1. Bảng chỉ số thống kê mô tả cho `Total_Amount` (`Net_Amount`)

| Nhóm chỉ số | Chỉ số thống kê | Giá trị | Ghi chú / Đơn vị |
| :--- | :--- | :---: | :--- |
| **Tổng quan mẫu** | Số quan sát ($N$) | **460** | Đơn hàng (0 giá trị thiếu) |
| | Tổng doanh thu thuần (`Sum`) | **31,823,000** | VNĐ |
| **Thước đo tập trung** | **Mean** (Trung bình) | **69,180.43** | VNĐ |
| | **Median** (Trung vị / Q2) | **52,000.00** | VNĐ |
| | **Mode** (Yếu vị) | **52,000.00** | VNĐ (`195/460` đơn = `42.39%`) |
| **Thước đo phân tán** | **Variance** (Phương sai mẫu, `ddof=1`) | **1,591,490,248.18** | $\text{VNĐ}^2$ |
| | **Standard Deviation** (Độ lệch chuẩn, `ddof=1`) | **39,893.49** | VNĐ (`CV = 57.67%`) |
| | `Min` / `Max` | **10,000** / **208,000** | VNĐ |
| | **Range** (`Max - Min`) | **198,000.00** | VNĐ |
| | **IQR** (`Q3 - Q1`) | **44,000.00** | VNĐ |
| **Thước đo phân vị** | **Q1 (P25)** | **52,000.00** | VNĐ *(trùng Q2 & Mode)* |
| | **Q2 (P50 / Median)** | **52,000.00** | VNĐ |
| | **Q3 (P75)** | **96,000.00** | VNĐ |
| | **P90** | **116,400.00** | VNĐ |
| | **P99** | **205,050.00** | VNĐ |
| **Hình dạng phân phối** | **Skewness** (Fisher-Pearson) | **+1.4883** | Lệch phải mạnh (`> 1.0`) |
| | **Kurtosis** (Excess / Fisher) | **+2.1472** | Đỉnh nhọn, đuôi dày (`Pearson = 5.1472`) |

![Phân phối Giá trị đơn hàng AOV tại Phúc Long](aov_distribution.png)

### 2.2. Nhận định phân phối & Ý nghĩa quản trị
- **Khẳng định phân phối lệch phải mạnh (Right-skewed):** $\text{Skewness} = +1.4883 > 1.0$, đồng thời $\text{Mean} \; (69,180\text{ đ}) > \text{Median} \; (52,000\text{ đ}) = \text{Mode} \; (52,000\text{ đ})$. Khoảng cách giữa Mean và Median lên tới **+17,180 VNĐ (+33.04%)**. Biểu đồ `aov_distribution.png` thể hiện rõ các cụm đa đỉnh theo bội số số lượng ly (1 ly quanh `52,000đ`, 2 ly quanh `99,000–104,000đ`, 3 ly quanh `150,000–156,000đ`, 4 ly quanh `198,000–208,000đ`).
- **Tại sao Giám đốc Kinh doanh nên dùng Median thay vì Mean cho khách hàng phổ thông?**
  - **69.78% khách hàng (`321/460` đơn)** chi tiêu thực tế **dưới mức Mean (`69,180 VNĐ`)**. Mean bị kéo lệch bởi nhóm thiểu số đơn mua nhiều ly (top `>= P90` gồm 46 đơn chiếm `23.52%` doanh thu).
  - Sử dụng **Median (`52,000 VNĐ`)** phản ánh trung thực nhất sức chi tiêu của khách hàng đi lẻ (1 ly đồ uống chuẩn), tránh đặt ngưỡng ưu đãi/combo quá cao (như 70,000–80,000đ cho khách lẻ) gây rớt tỷ lệ chuyển đổi. Mean chỉ nên dùng cho bài toán **dự báo tổng doanh thu**.

---

## 3. Ngưỡng Tukey 1.5×IQR, Danh sách Outliers & Phân khúc đơn hàng (Nhiệm vụ 2)

### 3.1. Tính toán hàng rào Tukey (1.5×IQR)
- $Q_1 = 52,000\text{ VNĐ}$, $Q_3 = 96,000\text{ VNĐ}$
- $\text{IQR} = Q_3 - Q_1 = 96,000 - 52,000 = \mathbf{44,000\text{ VNĐ}}$
- $\text{Lower Bound} = Q_1 - 1.5 \times \text{IQR} = 52,000 - 66,000 = \mathbf{-14,000\text{ VNĐ}}$ $\rightarrow$ **0 đơn ngoại lai đuôi dưới** *(lưu ý: giá trị thấp nhất là `10,000 VNĐ` gồm 19 đơn chỉ mua lẻ 1 `Topping`, nằm trong hàng rào toán học nhưng cần lưu ý về vận hành)*.
- $\text{Upper Bound} = Q_3 + 1.5 \times \text{IQR} = 96,000 + 66,000 = \mathbf{162,000\text{ VNĐ}}$ $\rightarrow$ **14 đơn ngoại lai đuôi trên** (`3.04%` số đơn, đóng góp **2,793,000 VNĐ** = **8.78%** tổng doanh thu).

### 3.2. Danh sách chi tiết 14 đơn hàng dị biệt (Outlier Orders) & Đối chiếu giá thực đơn

*(Do tệp POS không có cột `Customer_Group`, bảng hiển thị `Order_Channel` & `Store_Format` phản ánh bối cảnh nhóm khách hàng/kênh mua.)*

| STT | Mã đơn (`Order_Code`) | Ngày & Giờ đặt | Kênh / Định dạng cửa hàng | Món gọi (`SKU` – `Item_Name`) | SL | Đơn giá POS | Giá niêm yết Menu | Giảm giá | Tổng tiền (`Net_Amount`) | Khớp giá Menu? |
| :---: | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | `PL_ORD_10016` | 2024-10-17 • 17h | `Take_Away` / `Street_Front` | `SKU_PL_25` – Do uong dac biet PL 25 | 4 | 52,000 | 52,000 | 0 | **208,000** | Khớp 100% |
| 2 | `PL_ORD_10202` | 2024-10-16 • 15h | `Dine_In` / `Kiosk_Express` | `SKU_PL_31` – Do uong dac biet PL 31 | 4 | 52,000 | 52,000 | 0 | **208,000** | Khớp 100% |
| 3 | `PL_ORD_10249` | 2024-10-30 • 9h | `Dine_In` / `Street_Front` | `SKU_PL_33` – Do uong dac biet PL 33 | 4 | 52,000 | 52,000 | 0 | **208,000** | Khớp 100% |
| 4 | `PL_ORD_10383` | 2024-10-15 • 10h | `GrabFood` / `Street_Front` | `SKU_PL_23` – Do uong dac biet PL 23 | 4 | 52,000 | 52,000 | 0 | **208,000** | Khớp 100% |
| 5 | `PL_ORD_10405` | 2024-10-06 • 16h | `ShopeeFood` / `Kiosk_Express` | `SKU_PL_16` – Do uong dac biet PL 16 | 4 | 52,000 | 52,000 | 0 | **208,000** | Khớp 100% |
| 6 | `PL_ORD_10346` | 2024-10-18 • 17h | `Dine_In` / `Kiosk_Express` | `SKU_PL_30` – Do uong dac biet PL 30 | 4 | 52,000 | 52,000 | 5,000 | **203,000** | Khớp 100% |
| 7 | `PL_ORD_10355` | 2024-10-11 • 10h | `ShopeeFood` / `Kiosk_Express` | `SKU_PL_22` – Do uong dac biet PL 22 | 4 | 52,000 | 52,000 | 5,000 | **203,000** | Khớp 100% |
| 8 | `PL_ORD_10294` | 2024-10-09 • 11h | `Dine_In` / `Flagship_Mall` | `SKU_PL_03` – Tra Vai Sen | 4 | 50,000 | 50,000 | 0 | **200,000** | Khớp 100% |
| 9 | `PL_ORD_10086` | 2024-10-20 • 19h | `ShopeeFood` / `Flagship_Mall` | `SKU_PL_23` – Do uong dac biet PL 23 | 4 | 52,000 | 52,000 | 10,000 | **198,000** | Khớp 100% |
| 10 | `PL_ORD_10273` | 2024-10-15 • 16h | `GrabFood` / `Flagship_Mall` | `SKU_PL_29` – Do uong dac biet PL 29 | 4 | 52,000 | 52,000 | 10,000 | **198,000** | Khớp 100% |
| 11 | `PL_ORD_10299` | 2024-10-14 • 11h | `Take_Away` / `Street_Front` | `SKU_PL_30` – Do uong dac biet PL 30 | 4 | 52,000 | 52,000 | 10,000 | **198,000** | Khớp 100% |
| 12 | `PL_ORD_10354` | 2024-10-09 • 12h | `GrabFood` / `Flagship_Mall` | `SKU_PL_29` – Do uong dac biet PL 29 | 4 | 52,000 | 52,000 | 10,000 | **198,000** | Khớp 100% |
| 13 | `PL_ORD_10224` | 2024-10-25 • 17h | `ShopeeFood` / `Street_Front` | `SKU_PL_03` – Tra Vai Sen | 4 | 50,000 | 50,000 | 10,000 | **190,000** | Khớp 100% |
| 14 | `PL_ORD_10154` | 2024-10-25 • 18h | `GrabFood` / `Street_Front` | `SKU_PL_08` – Matcha Latte Da | 3 | 55,000 | 55,000 | 0 | **165,000** | Khớp 100% |

**Kết luận đối chiếu giá bán:** Toàn bộ **14/14 đơn Outlier** (và `460/460` đơn toàn tập dữ liệu) đều khớp tuyệt đối giá niêm yết trong `phuclong_menu_items.csv` và đúng công thức thanh toán. Trong đó, 13 đơn mua 4 ly và 1 đơn mua 3 ly, phân bổ đều trên các kênh giao hàng (`GrabFood`/`ShopeeFood`: 8/14 đơn = 57.1%) và tại quán/mang đi (6/14 đơn). **Đây là các đơn đặt nhóm/văn phòng hoàn toàn hợp lệ, KHÔNG phải lỗi nhập liệu POS** $\rightarrow$ cần giữ nguyên trong sổ sách doanh thu nhưng gắn cờ phân tách (`Is_Outlier = True`) trong tệp `phuclong_pos_orders_cleaned.csv`.

### 3.3. Phân đoạn quy mô đơn hàng (Toàn bộ $N = 460$ đơn)

| Phân khúc đơn hàng | Ngưỡng giá trị (`Net_Amount`) | Số lượng đơn | Tỷ trọng % số đơn | Tổng doanh thu (VNĐ) | Tỷ trọng % doanh thu | Mean AOV (VNĐ) | Median AOV (VNĐ) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Đơn nhỏ (`< Q1`)** | 10,000 – 50,000 VNĐ | **98** | **21.30%** | 3,334,000 | **10.48%** | 34,020 | 38,000 |
| **Đơn trung bình (`Q1 – Q3`)** | 52,000 – 96,000 VNĐ | **248** | **53.91%** | 13,924,000 | **43.75%** | 56,145 | 52,000 |
| **Đơn lớn (`> Q3`)** | 99,000 – 208,000 VNĐ | **114** | **24.78%** | 14,565,000 | **45.77%** | 127,763 | 110,000 |
| **Tổng cộng** | **10,000 – 208,000 VNĐ** | **460** | **100.00%** | **31,823,000** | **100.00%** | **69,180** | **52,000** |

- **Hàm ý kinh doanh:** Nhóm **Đơn lớn** chỉ chiếm **24.78%** lượng giao dịch nhưng đóng góp tới **45.77% tổng doanh thu** (vượt nhóm Đơn trung bình chiếm hơn nửa lượng đơn). Ngược lại, nhóm **Đơn nhỏ** chiếm hơn 1/5 số đơn nhưng chỉ tạo ra **10.48%** doanh thu — đây là phân khúc trọng điểm cần thúc đẩy bán kèm (topping/bánh ngọt).

---

## 4. Ma trận tương quan & Đánh giá hiệu quả khuyến mãi (Nhiệm vụ 3)

### 4.1. Ma trận tương quan Pearson ($N = 460$)

| Biến số | `Unit_Price` | `Discount_Percent` | `Total_Amount` (`Net_Amount`) | `CSAT_Rating` (`Customer_Rating`) |
| :--- | :---: | :---: | :---: | :---: |
| **`Unit_Price`** | **+1.0000** | -0.1482 *(p = 0.0013)* | +0.3814 *(p < 0.0001)* | -0.0008 *(p = 0.9855)* |
| **`Discount_Percent`** | -0.1482 | **+1.0000** | **+0.1289** *(p = 0.0054)* | **-0.2297** *(p < 0.0001)* |
| **`Total_Amount` (`Net_Amount`)** | +0.3814 | **+0.1289** | **+1.0000** | **-0.5533** *(p < 0.0001)* |
| **`CSAT_Rating` (`Customer_Rating`)** | -0.0008 | **-0.2297** | **-0.5533** | **+1.0000** |

*(Kiểm tra độ bền bằng tương quan hạng Spearman do biến lệch và nhiều giá trị 0: $\rho(\text{Discount\_Percent}, \text{Total\_Amount}) = +0.4168$; $\rho(\text{Discount\_Percent}, \text{CSAT\_Rating}) = -0.3331$; $\rho(\text{Total\_Amount}, \text{CSAT\_Rating}) = -0.4095$.)*

![Ma trận tương quan Pearson](correlation_heatmap.png)

### 4.2. Phân tích chi tiết tác động của chính sách khuyến mãi

#### A. Quan hệ `Discount_Percent` ↔ `Total_Amount`: Dấu dương nhưng yếu ($r = +0.1289$) — Thực tế về mức giảm 20–30%
- **Chiều hướng và độ mạnh:** Hệ số Pearson $r = +0.1289$ mang **dấu dương, cường độ yếu** (có ý nghĩa thống kê $p = 0.0054$). Khi so sánh trực tiếp theo nhóm:
  - **Nhóm có khuyến mãi (`64` đơn = `13.91%`):** Mean `Net_Amount` = **115,625 VNĐ** (Median `99,000 VNĐ`), số lượng trung bình **2.50 ly/đơn**.
  - **Nhóm không khuyến mãi (`396` đơn = `86.09%`):** Mean `Net_Amount` = **61,674 VNĐ** (Median `52,000 VNĐ`), số lượng trung bình **1.32 ly/đơn**.
- **Trả lời câu hỏi "Giảm giá 20–30% có kích thích khách chi tiêu nhiều hơn không?":**
  - **Không có bằng chứng thực nghiệm trong dữ liệu hiện tại cho mức giảm 20–30%.** Kiểm tra phân bố `Discount_Percent` cho thấy Phúc Long đang áp dụng **mã giảm tiền cố định** (`5,000 VNĐ`: 35 đơn; `10,000 VNĐ`: 29 đơn), với tỷ lệ giảm trung bình trên nhóm có khuyến mãi chỉ là **7.48%** (trung vị **4.81%**).
  - Trong toàn bộ 460 đơn, có **0 đơn nằm trong dải giảm giá 20%–30%**. Hai đơn duy nhất vượt ngưỡng 15% là `PL_ORD_10104` và `PL_ORD_10120` (đều là 2 phần Topping giá gốc `20,000 VNĐ`, giảm `10,000 VNĐ` $\rightarrow$ `50%`, tổng thu chỉ `10,000 VNĐ`). Chính 2 đơn ngoại lệ này kéo giảm Pearson $r$ xuống thấp (`+0.1289`) dù Spearman đạt `+0.4168`.
  - Do đó, doanh nghiệp **chưa thể kết luận** việc tăng sâu chiết khấu lên 20–30% sẽ kích thích chi tiêu; trái lại, thực tế mức giảm nhỏ (`4.8%–8.4%`) đi kèm đơn giá trị cao nhiều khả năng phản ánh **cơ chế điều kiện áp mã (ví dụ chỉ giảm 5k–10k cho đơn từ 2 ly trở lên)**.

#### B. Quan hệ `Discount_Percent` ↔ `CSAT_Rating`: Dấu âm ($r = -0.2297$) — Khách săn mã có thực sự khắt khe hơn?
- Nhóm đơn có khuyến mãi có điểm hài lòng trung bình **3.95 / 5.0** (tỷ lệ hài lòng `>= 4.0` chỉ **67.19%**), thấp hơn rõ rệt so với nhóm không khuyến mãi (**4.47 / 5.0**, hài lòng **92.93%**).
- Tuy nhiên, khi phân tích mở rộng cùng bảng `phuclong_customer_ratings.csv`, dữ liệu chỉ ra **biến nhiễu vận hành cực mạnh**:
  - $r(\text{Prep\_Wait\_Minutes}, \text{CSAT\_Rating}) = \mathbf{-0.8952}$ (thời gian chờ giải thích phần lớn sự sụt giảm CSAT).
  - $r(\text{Quantity}, \text{Prep\_Wait\_Minutes}) = \mathbf{+0.5410}$ và $r(\text{Total\_Amount}, \text{CSAT\_Rating}) = \mathbf{-0.5533}$.
  - Nhóm đơn có khuyến mãi có số lượng ly gần gấp đôi (`2.50` vs `1.32` ly) và tỷ lệ khuyến mãi cao nhất trên **`GrabFood` (`22.0%` đơn có mã, CSAT trung bình kênh thấp nhất `4.09`, thời gian chờ `15.60` phút)**. Hệ quả là thời gian chờ trung bình của nhóm có khuyến mãi lên tới **16.17 phút** (so với **11.87 phút** ở nhóm không khuyến mãi).
  - Nhãn phản hồi (`Feedback_Tag`) xác nhận cơ chế này: ở nhóm có khuyến mãi, **32.81%** phàn nàn `Cho_Hoi_Lau_Gio_Cao_Diem` (gấp đôi mức `16.67%`), **20.31%** phàn nàn `Da_Hoi_Tan_Khi_Giao` (vs `8.59%`), và **7.81%** phàn nàn `Qua_Tai_Don_Nhieu_Ly` (vs `1.26%`).

#### C. Lưu ý trọng yếu: Tương quan thống kê (Correlation) ≠ Quan hệ nhân quả (Causation)
- Hệ số tương quan Pearson chỉ đo **mức độ đồng biến tuyến tính** trên dữ liệu quan sát lịch sử, **không chứng minh biến này gây ra biến kia**:
  1. **Quan hệ `Discount_Percent` $\leftrightarrow$ `Total_Amount` ($r = +0.1289$):** Có thể chịu tác động của **nhân quả ngược / thiên lệch chọn mẫu (Reverse Causality / Selection Bias)** — khách vốn đã mua đơn lớn (2–4 ly) mới đủ điều kiện áp voucher 5k–10k, chứ không phải voucher khiến họ mua thêm ly.
  2. **Quan hệ `Discount_Percent` $\leftrightarrow$ `CSAT_Rating` ($r = -0.2297$):** Chịu ảnh hưởng mạnh của **biến nhiễu (Confounding Variables)** là `Prep_Wait_Minutes`, `Quantity` và `Order_Channel`. Do đó, **không thể quy kết** "khách săn khuyến mãi vốn khắt khe hơn" hay "tung khuyến mãi làm hại CSAT". Để kiểm chứng quan hệ nhân quả thực sự, Phúc Long cần chạy **A/B Testing có đối chứng** (ngẫu nhiên hóa việc cấp ưu đãi trên cùng kênh, cùng khung giờ và cùng quy mô đơn).

---

## 5. Phân tích Giỏ hàng, Attach Rate theo khung giờ & Top cặp sản phẩm (Nhiệm vụ 4)

### 5.1. Cảnh báo giới hạn cấu trúc dữ liệu (Market Basket Readiness)
Kiểm tra độ chi tiết dữ liệu từ `phuclong_pos_orders.csv` xác nhận:
- Có `460` dòng giao dịch tương ứng `460` mã `Order_Code` duy nhất — **mỗi hóa đơn chỉ ghi nhận duy nhất 1 mã `SKU`** (`0/460` đơn chứa đồng thời 2 nhóm sản phẩm).
- Cơ cấu toàn hệ thống gồm: **Đồ uống (`Drink`)**: `407` đơn (`88.48%`, doanh thu `29,895,000 VNĐ`, biên lợi nhuận TB `73.63%`); **Bánh ngọt (`Bakery`)**: `27` đơn (`5.87%`, doanh thu `1,553,000 VNĐ`, biên lợi nhuận TB `54.23%`); **Topping**: `26` đơn (`5.65%`, doanh thu `375,000 VNĐ`, biên lợi nhuận TB `77.12%`).
- **Hệ quả:**
  - **True Same-Order Pastry Attach Rate** (tỷ lệ đơn gọi thức uống *có kèm bánh ngọt trong cùng một hóa đơn*): **Không thể quan sát trực tiếp (`0/407` = `0.00%`)** do thiếu bảng chi tiết dòng hóa đơn (`Order_Line_Items`).
  - Để hỗ trợ điều hành minh bạch, báo cáo tính **Chỉ số thay thế (Proxy Ratio)** theo đúng công thức: $\text{Bakery-to-Drink Ratio (\%)} = \frac{\text{Số đơn mua Bakery}}{\text{Tổng số đơn gọi Đồ uống}} \times 100$.

### 5.2. Tỷ lệ Bánh ngọt / Đồ uống tổng thể và so sánh giữa 3 khung giờ

*(Lưu ý: cột `Hour_Of_Day` là số nguyên từ `8` đến `21`, không có dữ liệu giờ `7h` và không có mốc `:30` phút.)*

| Khung giờ / Ca bán hàng | Định nghĩa khung giờ trên dữ liệu | Tổng số đơn | Số đơn Đồ uống (`Drink`) | Số đơn Bánh ngọt (`Bakery`) | Số đơn `Topping` | Proxy Attach Rate (`Bakery / Drink`) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Ca sáng (`7h–9h`)** | Giờ nguyên `8h–9h` | 49 | 42 | **1** | 6 | **2.38%** |
| **Ca trưa (`11h30–13h30`)** | Giờ nguyên `11h–13h` *(mở rộng)* | 129 | 109 | **11** | 9 | **10.09%** |
| ↳ *Riêng mốc `11h` (đỉnh trưa)* | *Giờ nguyên `11h`* | *63* | *50* | ***9*** | *4* | ***18.00%*** |
| ↳ *Khung hẹp `12h–13h`* | *Giờ nguyên `12h–13h`* | *66* | *59* | *2* | *5* | *3.39%* |
| **Ca tối (`18h–21h`)** | Giờ nguyên `18h–21h` | 51 | 46 | **3** | 2 | **6.52%** |
| **Toàn hệ thống (`8h–21h`)** | Toàn bộ 460 đơn | **460** | **407** | **27** | **26** | **6.63%** |

- **Nhận xét nổi bật:** Nhu cầu bánh ngọt tập trung mạnh nhất vào **đầu giờ trưa (mốc `11h` đạt `9/50 = 18.00%`**, đóng góp 1/3 tổng lượng đơn bánh cả ngày) và khung **xế chiều (`14h–15h`: `8/69 = 11.59%`)**, trong khi **Ca sáng (`2.38%`)** và **khung `12h–13h` (`3.39%`)** vẫn còn rất thấp.

### 5.3. Top 5 cặp sản phẩm (Đồ uống + Bánh ngọt)
- **Kết quả đo đồng xuất hiện trong cùng 1 hóa đơn:** **0 cặp thực tế** (vì mỗi `Order_Code` chỉ chứa 1 SKU; ngay cả ở mức cùng `Store_Code × Order_Date × Hour_Of_Day` cũng chỉ có `3/443` khung giờ phát sinh đồng thời đơn Đồ uống và đơn Bánh ngọt riêng lẻ).
- **Top 5 cặp ghép ưu tiên thử nghiệm (Priority Cross-sell Candidates):** Xếp hạng dựa trên sức cầu đơn lẻ thực tế (`phuclong_pos_orders.csv`) và biên lợi nhuận gộp kết hợp (`phuclong_menu_items.csv`) từ 3 món Bakery hiện có (`Bánh Croissant Bơ` 10 đơn, `Bánh Trứng Muối Chảy` 9 đơn, `Bánh Tiramisu` 8 đơn) kết hợp các đồ uống bán chạy nhất:

| Hạng | Cặp sản phẩm đề xuất (Đồ uống + Bánh ngọt) | Sức cầu đơn lẻ (Số đơn) | Tổng giá niêm yết | Tổng giá vốn (`Base_Cost`) | Biên LN gộp gộp (chưa giảm) | Cơ sở ghép cặp |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **#1** | `SKU_PL_07` Cà Phê Sữa Đá + `SKU_PL_12` Bánh Croissant Bơ | 18 + 10 | 68,000 VNĐ | 21,500 VNĐ | **68.38%** | Cà phê bán chạy nhất (18 đơn) + Bánh bán chạy & biên cao nhất (`57.14%`) |
| **#2** | `SKU_PL_02` Trà Đào Cam Sả + `SKU_PL_11` Bánh Trứng Muối Chảy | 14 + 9 | 88,000 VNĐ | 29,000 VNĐ | **67.05%** | Trà trái cây biên cao nhất (`78.0%`) + Bánh mặn-ngọt hợp bữa trưa |
| **#3** | `SKU_PL_09` Trà Xanh Đá Xay + `SKU_PL_13` Bánh Tiramisu | 14 + 8 | 102,000 VNĐ | 36,000 VNĐ | **64.71%** | Đồ uống doanh thu cao nhất nhóm chủ lực + Bánh doanh thu cao nhất |
| **#4** | `SKU_PL_03` Trà Vải Sen + `SKU_PL_12` Bánh Croissant Bơ | 10 + 10 | 78,000 VNĐ | 23,500 VNĐ | **69.87%** | Biên lợi nhuận kết hợp cao nhất nhóm, phù hợp khách nữ/văn phòng |
| **#5** | `SKU_PL_21` Đồ uống đặc biệt PL 21 + `SKU_PL_11` Bánh Trứng Muối Chảy | 22 + 9 | 90,000 VNĐ | 32,000 VNĐ | **64.44%** | SKU dẫn đầu số đơn toàn hệ thống (22 đơn) + Bánh ăn no giờ trưa |

---

## 6. Khuyến nghị chiến lược Menu & Lộ trình hành động

### 6.1. Đề xuất 2 Combo (Đồ uống + Bánh ngọt) nhằm tăng Attach Rate khung giờ trưa từ 18% lên 30%

Dựa trên điểm neo chi tiêu phổ thông **Median = 52,000 VNĐ**, cơ cấu giá vốn – giá bán thực tế từ `phuclong_menu_items.csv`, và tập trung đánh vào khoảng trống khung giờ trưa (`11h–13h30`), đề xuất triển khai 2 gói Combo chủ lực:

| Tiêu chí | **Combo 1: "Trưa Tỉnh Táo" (Mass / Văn phòng)** | **Combo 2: "Trưa Thanh Mát" (Signature / Dine-in & App)** |
| :--- | :--- | :--- |
| **Thành phần Combo** | `SKU_PL_07` **Cà Phê Sữa Đá** (40,000đ)<br>+ `SKU_PL_12` **Bánh Croissant Bơ** (28,000đ) | `SKU_PL_02` **Trà Đào Cam Sả** (50,000đ)<br>+ `SKU_PL_11` **Bánh Trứng Muối Chảy** (38,000đ) |
| **Tổng giá niêm yết** | **68,000 VNĐ** | **88,000 VNĐ** |
| **Tổng giá vốn (`Base_Cost`)** | 21,500 VNĐ (`9,500 + 12,000`) | 29,000 VNĐ (`11,000 + 18,000`) |
| **Giá Combo ưu đãi đề xuất** | **59,000 VNĐ** | **75,000 VNĐ** |
| **Mức tiết kiệm cho khách** | **9,000 VNĐ** (`-13.24%`) | **13,000 VNĐ** (`-14.77%`) |
| **Lợi nhuận gộp / Combo** | **37,500 VNĐ** | **46,000 VNĐ** |
| **Biên lợi nhuận gộp (`Margin`)** | **63.56%** *(cao hơn biên lẻ bánh `57.14%`)* | **61.33%** *(cao hơn biên lẻ bánh `52.63%`)* |
| **LN gộp tăng thêm vs. bán 1 ly lẻ** | **+7,000 VNĐ / đơn** *(vs. 30,500đ)* | **+7,000 VNĐ / đơn** *(vs. 39,000đ)* |
| **Tác động lên AOV phổ thông** | Nâng giỏ hàng vượt Median (`52,000đ`) thêm **+7,000 VNĐ** (+13.5%), rào cản tâm lý cực thấp | Nâng giỏ hàng vượt Median thêm **+23,000 VNĐ** (+44.2%), giữ khách ở phân khúc Đơn trung bình cao |
| **Kênh & Thời điểm đẩy bán** | `Take_Away`, `Kiosk_Express`, `GrabFood` khung **11h00–13h30** (thêm upsell nhẹ `8h–10h`) | `Dine_In` (`Flagship_Mall`, `Street_Front`) & `ShopeeFood` khung **11h00–13h30** |

### 6.2. Lộ trình thực thi đồng bộ (Menu – Vận hành – Dữ liệu)
1. **Kích hoạt điểm bán giờ trưa (`11h–13h30`) — Tận dụng đà `18%` ở mốc `11h` để kéo khung `12h–13h` (`3.39%`) lên mục tiêu `30%`:**
   - Thiết lập nút **Combo SKU riêng trên POS và trên đầu thực đơn GrabFood/ShopeeFood** (hiển thị nổi bật mức *"Tiết kiệm 9k–13k"*).
   - Áp dụng kịch bản gợi ý bán kèm tại quầy (*Suggestive Selling*) cho mọi đơn đồ uống lẻ quanh mốc 40,000–52,000 VNĐ: *"Chỉ thêm 19,000đ có ngay Croissant Bơ nóng kèm Cà Phê Sữa Đá"*.
2. **Bảo vệ CSAT khi đẩy khuyến mãi & đơn nhóm (Giải quyết nút thắt `Prep_Wait_Minutes`):**
   - Do thời gian chờ có tương quan cực mạnh với CSAT ($r = -0.8952$), khi đẩy Combo giờ trưa và đơn nhiều ly trên `GrabFood`/`ShopeeFood`, cần chuẩn bị sẵn quầy hâm nóng bánh nhanh (`< 2` phút) và tách line pha chế cho đơn giao hàng / đơn từ 3 ly trở lên nhằm kéo thời gian chờ nhóm đơn khuyến mãi từ **16.17 phút** xuống dưới **12 phút**, đồng thời cải thiện đóng gói giữ đá (`Da_Hoi_Tan_Khi_Giao`).
   - Thiết lập quy tắc chặn áp mã giảm cố định `10,000 VNĐ` lên đơn chỉ mua lẻ `Topping` (tránh lặp lại trường hợp giảm giá `50%` như `PL_ORD_10104` và `PL_ORD_10120`).
3. **Nâng cấp hạ tầng dữ liệu POS & Đo lường nhân quả:**
   - Yêu cầu bộ phận IT trích xuất dữ liệu ở cấp độ **chi tiết dòng hóa đơn (`Order_Line_Items`: 1 `Order_Code` – nhiều `SKU`)** kèm `Order_Timestamp` chính xác đến phút để đo lường chính xác **Same-Order Attach Rate**, chỉ số *Support / Confidence / Lift* và theo dõi tiến độ đạt mục tiêu **30%** khung giờ trưa.
   - Triển khai **A/B Testing trong 4 tuần** tại nhóm cửa hàng thử nghiệm (nhóm triển khai Combo trưa vs. nhóm đối chứng) để đo tác động nhân quả thực sự lên Attach Rate, lợi nhuận gộp và CSAT.
