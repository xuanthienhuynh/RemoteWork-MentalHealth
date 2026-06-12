# 📊 Remote Work & Mental Health Analysis | Phân tích Dữ liệu Nhân sự

* **Author:** Huynh Xuan Thien | Information Systems, Saigon University (SGU)
* **Tools:** SQL Server, Power Query, Microsoft Power BI, DAX
* **Domain:** HR Analytics (Data-driven Human Resources)

---

## 🇬🇧 ENGLISH VERSION

### 1. Project Background & Objective
In the post-pandemic era, remote work has transitioned from a perk to a standard operating model. However, this flexibility masks a growing mental health crisis. This project analyzes a dataset of 3,000 global employees to answer a core question: *"How does remote work impact burnout and social isolation compared to traditional onsite environments?"* The ultimate goal is to move beyond superficial reporting and provide HR departments with actionable, data-driven recommendations to optimize workforce well-being.

### 2. Dashboard Previews
*(The interactive `.pbix` file is available in this repository. Below are the static views of the dashboard.)*

**Page 1: Remote Work vs. Mental Health Overview**
![Dashboard Page 1 - Overview](dashboard_PRM/Remote%20Work%20&%20Mental%20Health.png)

**Page 2: Remote Work - Deep Dive Analysis**
![Dashboard Page 2 - Deep Dive](dashboard_PRM/Remote_Work%20Deep%20Dive.png)

### 3. Data Processing & Methodology (ETL Pipeline)
The data underwent a rigorous 2-step ETL process to ensure structural integrity and model performance:

* **Database Level (SQL Server):** 
    * **Feature Engineering:** Applied `CASE WHEN` to bin the `Age` column into generational groups (`< 35` and `>= 35`) and grouped severe mental issues (`IN ('Anxiety', 'Stress Disorder', 'Burnout')`).
    * **Data Type Casting:** Standardized status variables into strict Boolean logic (True/False) rather than string representations to optimize the BI querying engine.
* **Transformation Level (Power Query):**
    * **1NF Violation Handling:** Utilized *Split Column by Delimiter* to unnest the `Physical_Health_Issues` column (which contained multiple overlapping values separated by semicolons `;`). This step was crucial to ensure accurate frequency counting without data duplication.
    * **Sanity Checks:** Filtered out age outliers to restrict the dataset to valid working ages (22 - 65 years old).
* **Data Modeling & DAX:**
    * Authored dynamic measures using `CALCULATE` and `DIVIDE` to optimize Filter Context (e.g., `High_Burnout_Rate_Percent`, `Severe_Issue_Rate`, `Avg_Isolation_Score`).
    * *Design Choice:* Replaced the initial Dual-axis charts with Combo Charts (Line and Clustered Column) with independent data labels to prevent misleading crossover interpretations.

### 4. Key Findings & Business Insights
1.  **Marketing & Remote Work Vulnerability:** Marketing professionals working remotely suffer the highest burnout rate (63.16%). The deep-dive analysis reveals this correlates directly with severe overworking (averaging 49.9 hours/week) and the lowest Work-Life Balance (WLB) score (2.5/5).
2.  **The Onsite Paradox:** While remote workers face higher social isolation (3.5/5), onsite employees actually report the highest overall rate of broad mental issues such as Stress and Anxiety (76.43%).
3.  **DEI Red Flag in Tech:** Women in the Technology sector face notably higher rates of severe psychological stress compared to their male counterparts (37.55% vs. 33.67%), highlighting potential disparities in workplace pressure.
4.  **The Generation Gap:** The burnout gap between employees `< 35 years old` (33.92%) and those `>= 35 years old` (32.78%) is remarkably narrow (1.14%), indicating that high workload pressures affect all generations almost equally.

### 5. Repository Structure
* `archive/`: Old or supplementary files.
* `dashboard_PRM/`: Contains Dashboard screenshots and the complete Power BI (`.pbix`) file.

---

<details>
<summary><b>🇻🇳 PHIÊN BẢN TIẾNG VIỆT (Nhấn vào để xem chi tiết)</b></summary>

<br>

### 1. Bối cảnh & Mục tiêu
Dự án này khai thác bộ dữ liệu của 3,000 nhân sự toàn cầu nhằm trả lời câu hỏi: *"Mô hình làm việc từ xa (Remote) tác động thế nào đến rủi ro kiệt sức (Burnout) và sự cô lập xã hội so với môi trường văn phòng (Onsite)?"*, từ đó cung cấp đề xuất quản trị bằng dữ liệu (Data-driven recommendations) cho bộ phận HR.

### 2. Hình ảnh Dashboard
*(Xem hình ảnh minh họa ở phần tiếng Anh bên trên hoặc tải file `.pbix` trong thư mục `dashboard_PRM` để tương tác trực tiếp).*

### 3. Quy trình & Phương pháp xử lý dữ liệu
* **Xử lý bằng SQL Server:** 
    * Sử dụng lệnh `CASE WHEN` để Feature Engineering: Phân loại cột `Age` thành `Age_Group` (`< 35` và `>= 35 tuổi`) và gom nhóm các bệnh lý tâm lý.
    * Định dạng chuẩn hóa các cột trạng thái (Status) sang dữ liệu Boolean (True/False) thay vì chuỗi văn bản (String) để tối ưu hiệu suất truy vấn.
* **Làm sạch bằng Power Query:**
    * **Xử lý vi phạm 1NF:** Sử dụng *Split Column by Delimiter* để rã cột `Physical_Health_Issues` (chứa các bệnh lý ngăn cách bằng dấu chấm phẩy `;`) thành từng dòng độc lập, đảm bảo hàm Count không bị sai số.
    * Sanity Check để loại bỏ các giá trị ngoại lai về độ tuổi (giới hạn 22 - 65 tuổi).
* **Mô hình hóa & DAX:**
    * Xây dựng các Measure động sử dụng `CALCULATE`, `DIVIDE` (VD: `High_Burnout_Rate_Percent`, `Severe_Issue_Rate`).
    * Thay thế biểu đồ Dual-axis bằng Combo Chart để minh bạch hóa số liệu, tránh gây hiểu lầm cho người xem.

### 4. Kết quả phân tích cốt lõi
1.  **Marketing & Remote Work:** Ngành Marketing làm việc Remote dẫn đầu tỷ lệ kiệt sức nặng (63.16%). Nguyên nhân gốc do OT quá mức (trung bình 49.9h/tuần) khiến điểm cân bằng công việc-cuộc sống chạm đáy (2.5/5).
2.  **Nghịch lý Onsite:** Nhóm Remote bị cô lập cao nhất (3.5/5) dẫn tới Burnout nặng, nhưng nhóm Onsite mới là nhóm đối mặt với các vấn đề Stress & Lo âu trên diện rộng cao nhất (76.43%).
3.  **Vấn đề Đa dạng & Hòa nhập (DEI) ngành Tech:** Nữ giới khối Công nghệ chịu tổn thương tâm lý nghiêm trọng cao hơn đáng kể so với Nam giới (37.55% so với 33.67%).
4.  **Khoảng cách thế hệ:** Tỷ lệ kiệt sức ở nhóm `< 35 tuổi` (33.92%) và `>= 35 tuổi` (32.78%) gần như tương đương, cho thấy khối lượng công việc đang đè nặng lên mọi thế hệ.

</details>