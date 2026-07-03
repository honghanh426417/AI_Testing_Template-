# TÀI LIỆU YÊU CẦU NGHIỆP VỤ & ĐẶC TẢ LOGIC (BRD/SRS)
## DỰ ÁN: HỆ THỐNG BOOKING DỊCH VỤ SÂN BAY AVIA (AVIA.VN)

---

## 1. THÔNG TIN CHUNG VỀ TÀI LIỆU

| Mục | Nội dung |
| :--- | :--- |
| **Tên dự án** | Hệ thống Website Thông tin & Booking Dịch vụ Sân bay AVIA |
| **Phiên bản** | v1.0 |
| **Trạng thái** | Hoàn thành |
| **Vai trò soạn thảo** | Senior Business Analyst (BA) |
| **Ngày cập nhật** | 22/06/2026 |
| **Đối tượng áp dụng** | Đội ngũ Thiết kế UI/UX, Lập trình viên Frontend, Backend, Integrations Engineer, QA/QC và Vận hành |

---

## 2. DANH MỤC SẢN PHẨM CHIẾN LƯỢC & USP (UNIQUE SELLING PROPOSITION)

Hệ thống AVIA tập trung vào 5 nhóm dịch vụ chính phục vụ khách hàng quốc tế đến/đi từ các sân bay tại Việt Nam:

### 2.1. Arrival Fast Track (Sản phẩm chủ lực)
*   **Mô tả**: Dịch vụ hỗ trợ nhập cảnh nhanh cho khách hàng ngay khi hạ cánh tại Việt Nam.
*   **USP vận hành & trải nghiệm**:
    *   **Tốc độ xử lý thực tế cực nhanh**: Rút ngắn thời gian dán tem visa xuống còn **2 - 5 phút**, đi qua làn nhập cảnh ưu tiên trong **chưa đầy 5 - 10 phút** (so với thời gian chờ xếp hàng thông thường từ 30 - 45 phút).
    *   **Đón tiếp ngay tại cửa máy bay (Immediate Meet & Greet)**: Nhân viên túc trực sẵn tại cửa ống lồng máy bay hoặc cửa vào ga đến (arrival gate) với biển đón ghi rõ tên khách hàng, loại bỏ hoàn toàn sự hỗn loạn và bỡ ngỡ tại sân bay.
    *   **Quy trình khép kín & chuyên nghiệp**: Hỗ trợ trọn gói từ lúc xuống máy bay, xử lý thủ tục visa tại chỗ, dẫn qua làn ưu tiên, hỗ trợ lấy hành lý và hộ tống ra tận xe cá nhân/taxi.

### 2.2. Departure Fast Track
*   **Mô tả**: Dịch vụ hỗ trợ xuất cảnh nhanh cho hành khách rời Việt Nam.
*   **USP vận hành & trải nghiệm**:
    *   **Rút ngắn thời gian làm thủ tục**: Giảm thiểu thời gian check-in ký gửi hành lý và kiểm tra an ninh từ 90 phút xuống còn **5 - 10 phút**.
    *   **Phân cấp dịch vụ linh hoạt**: Cung cấp 2 gói tùy chọn:
        *   **Standard**: Hỗ trợ thủ tục an ninh/nhập cảnh nhanh.
        *   **Full**: Hỗ trợ toàn diện từ sảnh đi, check-in ký gửi hành lý, qua làn ưu tiên cho tới tận cửa máy bay.
    *   **Giải pháp cứu cánh khẩn cấp (Emergency Assistance)**: Hỗ trợ khách hàng đến sát giờ bay tránh bị trễ chuyến bằng cách xử lý thủ tục nhanh cấp tốc.

### 2.3. Connecting Fast Track
*   **Mô tả**: Hỗ trợ hành khách trung chuyển (transit) giữa các chuyến bay.
*   **USP vận hành & trải nghiệm**:
    *   **Giải tỏa lo lắng**: Đặc biệt hữu ích cho khách hàng lần đầu tới sân bay Tân Sơn Nhất (SGN) hoặc Nội Bài (HAN), giúp họ di chuyển chính xác giữa ga quốc tế (T2) và ga quốc nội (T1) mà không lo bị lạc đường hoặc trễ chuyến nối tiếp.
    *   **Dịch vụ trung chuyển cao cấp**: Sử dụng xe riêng sạch sẽ, tài xế giao tiếp tiếng Anh tốt để đưa đón khách giữa các terminal thay vì đi xe buýt công cộng miễn phí của sân bay.

### 2.4. Airport Transfer
*   **Mô tả**: Dịch vụ xe riêng đón/tiễn sân bay.
*   **USP vận hành & trải nghiệm**:
    *   **Theo dõi chuyến bay thời gian thực (Flight Tracking)**: Tài xế chủ động cập nhật giờ hạ cánh thực tế, sẵn sàng chờ đợi ngay cả khi chuyến bay bị hoãn (delay) lên tới **3 giờ** mà không tính thêm phí.
    *   **Tránh sự hỗn loạn & chèo kéo (Avoid Airport Chaos)**: Tài xế đón khách tại khu vực quy định với biển tên rõ ràng, bảo vệ khách hàng khỏi tình trạng chèo kéo, lừa đảo cước taxi tại sân bay.
    *   **Chất lượng xe & tài xế**: Cam kết xe đời mới, sạch sẽ, máy lạnh hoạt động tốt; tài xế lịch sự và có khả năng giao tiếp tiếng Anh cơ bản.

### 2.5. Vietnam eSIM
*   **Mô tả**: Thẻ SIM kỹ thuật số cung cấp data internet tại Việt Nam.
*   **USP vận hành & trải nghiệm**:
    *   Kích hoạt tức thì qua mã **QR Code** gửi qua email/WhatsApp.
    *   Có kết nối internet tốc độ cao ngay khi máy bay chạm bánh xuống Việt Nam.
    *   Không cần xếp hàng mua SIM vật lý, không cần xuất trình hộ chiếu trực tiếp tại quầy sân bay.

### 2.6. Điểm cốt lõi trong USP Vận hành chung của AVIA
*   **Hỗ trợ phút chót (Last-minute & Emergency Support)**: Nhận xử lý khẩn cấp khi khách đã lên máy bay, sát giờ bay 1 ngày, hoặc hoàn thành visa khẩn trong vòng **20 phút**.
*   **Kênh hỗ trợ WhatsApp 24/7**: Phản hồi tức thì bởi nhân sự trực tiếp (Human Touch), giải đáp mọi thắc mắc trong đêm (giờ Việt Nam) hoặc ngày lễ Tết, tạo sự tin cậy tuyệt đối. Khách hàng thực tế thường xuyên nhắc tên cảm ơn các nhân sự cụ thể như *Rocky, Jessica, Weifeng, Tracy, Phoebe*.

---

## 3. CƠ CẤU WEBSITE & KIẾN TRÚC THÔNG TIN (SITEMAP)

Hệ thống AVIA bao gồm các trang thông tin giới thiệu và cổng booking nhanh với cấu trúc sitemap như sau:

```mermaid
graph TD
    A[Trang chủ - Home Page] --> B[Trang Dịch vụ - Service Pages x5]
    A --> C[Trang Sân bay - Airport Pages x5]
    A --> D[Giới thiệu - About Us]
    A --> E[Blog Kiến thức / Tin tức]
    A --> F[Liên hệ - Contact Us]
    A --> G[Câu hỏi thường gặp - FAQ]
    
    B --> H[Trang Form Booking - https://form-avia.vnb.dev/]
    C --> H
    
    subgraph Services
        B1[Arrival Fast Track]
        B2[Departure Fast Track]
        B3[Connecting Fast Track]
        B4[Airport Transfer]
        B5[Vietnam eSIM]
    end
    
    subgraph Airports
        C1[Ho Chi Minh City - SGN]
        C2[Hanoi - HAN]
        C3[Da Nang - DAD]
        C4[Phu Quoc - PQC]
        C5[Nha Trang - CXR]
    end
```

---

## 4. ĐẶC TẢ CHI TIẾT LOGIC GIAO DIỆN & LUỒNG TƯƠNG TÁC (FRONTEND LOGIC)

### 4.1. Header & Navigation
*   **Logo**: Đặt phía bên trái header. Khi click vào logo, hệ thống redirect người dùng về trang chủ (Home).
*   **Tab Services**: Dropdown menu chứa liên kết đến 5 trang dịch vụ con.
*   **Tab Airports**: Dropdown menu chứa liên kết đến 5 trang sân bay con.
*   **About Us & Blog**: Liên kết trực tiếp đến trang giới thiệu và trang danh sách bài viết blog.
*   **Nút WhatsApp 24/7**: CTA kết nối trực tiếp đến link chat WhatsApp số điện thoại hỗ trợ của AVIA (`https://wa.me/84989383767`).

---

### 4.2. Trang chủ (Home Page)

#### 4.2.1. Quick Form Booking (Form tìm kiếm / Đặt dịch vụ nhanh)
Đây là cấu phần quan trọng nhất trên trang chủ nhằm tối ưu tỷ lệ chuyển đổi. Form gồm 3 trường nhập liệu dạng Dropdown tùy chỉnh:
1.  **Field 1: Airport** (Sân bay)
2.  **Field 2: Service** (Dịch vụ)
3.  **Field 3: Passengers / Cars / eSIM** (Số lượng khách / Số lượng xe / Số lượng eSIM)

##### A. Logic ràng buộc bộ lọc chéo (Interdependent Cascading Filter)
Để đảm bảo người dùng chọn đúng dịch vụ có sẵn tại sân bay đó, hệ thống áp dụng logic lọc chéo hai chiều:
*   **Hiển thị mặc định ban đầu**:
    *   Trường 3 (Passengers) ở trạng thái **Disabled** (Bị khóa).
    *   Hiển thị dòng text hướng dẫn nhỏ: *"Choose Your Airport First"* hoặc hướng dẫn điền đầy đủ thông tin.
*   **Kịch bản 1: Chọn Airport trước -> Chọn Service**:
    *   Khi người dùng chọn một Airport (ví dụ: `air-cxr` - Cam Ranh), khi click chọn **Service**, hệ thống chỉ hiển thị các dịch vụ có hỗ trợ tại sân bay đó (ví dụ: Cam Ranh chỉ hỗ trợ *Arrival Fast Track* và *Vietnam eSIM*, ẩn đi các dịch vụ còn lại).
*   **Kịch bản 2: Chọn Service trước -> Chọn Airport**:
    *   Khi người dùng chọn một Service trước (ví dụ: `connecting-fast-track`), khi click chọn **Airport**, danh sách chỉ hiển thị các sân bay hỗ trợ dịch vụ này (ví dụ: chỉ hiện *Tan Son Nhat - SGN* và *Noi Bai - HAN*, ẩn các sân bay khác).
*   **Ràng buộc khóa Trường thứ 3 (Passengers/Cars/eSIM)**:
    *   Trường thứ 3 **bắt buộc bị khóa (Disabled)** cho đến khi người dùng đã điền/chọn thành công **cả Airport và Service** (hoặc chọn ít nhất trường Service đối với các trang cụ thể). Khi đủ điều kiện, trường này tự động mở khóa (Enabled) để người dùng lựa chọn số lượng.
*   **Trường hợp thay đổi hoặc xóa lựa chọn**:
    *   Nếu người dùng đã chọn đầy đủ các trường, sau đó tiến hành đổi Airport hoặc Service dẫn đến việc combo hiện tại không còn khả dụng, hệ thống sẽ tự động xóa (reset) giá trị đã chọn ở trường 3 và khóa trường này lại cho đến khi bộ lọc chéo được thỏa mãn.

##### B. Logic hiển thị động nhãn (Label), Placeholder và Option của Trường thứ 3
Nhãn hiển thị và nội dung các option trong Dropdown 3 sẽ thay đổi linh hoạt dựa trên dịch vụ được chọn tại Trường thứ 2:

| Dịch vụ được chọn ở Trường 2 | Nhãn Trường 3 (Field Label) | Placeholder | Danh sách Option hiển thị & Định dạng giá | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| **Arrival / Departure / Connecting Fast Track** (3 loại Fast Track) | `Passengers` | `Select passenger` (hoặc `Select Passengers`) | - **1-2 passengers - From $X**<br>- **3-4 passengers - From $Y**<br>- **+5 passengers - From $Z** | Giá $X, $Y, $Z được lấy từ mức giá nhỏ nhất (From) tương ứng với từng dải số lượng của Sân bay + Dịch vụ được chọn. |
| **Airport Transfer** | `Number of Cars` | `Select` | - **1-2 cars - From $X**<br>- **3-4 cars - From $Y**<br>- **+5 cars - From $Z** | Hiển thị theo số lượng xe cần đặt thay vì số người. Giá được tính theo đầu xe. |
| **Vietnam eSIM** | `Number of eSIM` | `Select` (hoặc `Select eSIM Plan`) | - **1 esim plan - From $X**<br>- **2 esim plan - From $X**<br>- **3 esim plan - From $X** | eSIM sẽ chuyển đổi giao diện dropdown sang chọn số lượng eSIM hoặc gói cước (Plan) với giá từ mức nhỏ nhất trên mỗi gói. |

##### C. Logic chuyển tiếp dữ liệu (Form Submission & Redirect)
*   **Điều kiện submit**: Người dùng bắt buộc phải điền/chọn đầy đủ thông tin cả 3 trường dữ liệu. Nếu chưa đủ, khi nhấn nút, tiêu điểm (focus) sẽ tự động nhảy vào dropdown còn trống gần nhất để yêu cầu chọn.
*   **Hành vi chuyển trang**: Khi nhấn nút **"Book My Service"**, hệ thống sẽ mở ra một tab mới dẫn đến link booking form: `https://form-avia.vnb.dev/`.
*   **Luồng truyền tham số (Parameter Passing)**: Toàn bộ thông số người dùng đã chọn ngoài Quick Form trên trang chủ phải được đính kèm vào URL dưới dạng Query Parameters để hệ thống form tự động điền (autofill) dữ liệu, rút ngắn thao tác của khách hàng.
    *   *Ví dụ URL sinh ra khi chọn: Sân bay Tân Sơn Nhất (air-sgn), Dịch vụ Arrival Fast Track (arrival-fast-track), Số lượng 1-2 hành khách*:
        `https://form-avia.vnb.dev/arrival-fast-track/?airport=air-sgn&passengers=1-2&service=stamping-ft&time=gmt7-197`
    *   *Các tham số phụ bổ sung*: Dựa trên cấu trúc dữ liệu JSON (`data-pricing`), hệ thống tự động đính kèm thêm các tham số đi kèm của gói giá nhỏ nhất như: sub-service (`service=stamping-ft`), múi giờ (`time=gmt7-197`), hoặc cỡ xe (`car_size=4s`) nếu đặt Airport Transfer.

---

#### 4.2.2. Khối Top Pick (Các gói dịch vụ tiêu biểu được đặt nhiều nhất)
*   **Hiển thị**: Danh sách các thẻ (card) thông tin dịch vụ bán chạy (ví dụ: *Immigration Fast Track tại sân bay Tân Sơn Nhất giá từ $69*).
*   **Hành vi nút "Book Now"**:
    *   Redirect người dùng trực tiếp sang trang form đặt dịch vụ tương ứng.
    *   Đồng thời lưu và truyền chính xác các tham số định sẵn của card đó lên URL để fill trực tiếp vào form.
    *   *Ví dụ*: Thẻ "Full Fast Track for Arrivals" tại SGN sẽ liên kết thẳng đến: `https://form-avia.vnb.dev/arrival-fast-track/?airport=air-sgn&service=full-arr-ft`

#### 4.2.3. Khối Our Services
*   **Hiển thị**: Danh sách tab phân loại theo từng dịch vụ. Mỗi tab chứa 1 card mô tả chi tiết của dịch vụ đó.
*   **Hành vi nút "View All Packages"**:
    *   Dẫn người dùng đến trang giới thiệu chi tiết của chính dịch vụ đó trên website chính.
    *   *Ví dụ*: Nhấp vào "View All Packages" trong tab *Arrival Fast Track* sẽ dẫn tới trang: `https://avia.vnb.dev/vietnam-arrival-fast-track/`

#### 4.2.4. Khối Choose Your Airports
*   **Hiển thị**: Các card đại diện cho 5 sân bay quốc tế tại Việt Nam. Trên mỗi card có các nhãn dịch vụ tương ứng dưới dạng các thẻ nhỏ (pills/tags) như: *Arrival Fast Track, Departure Fast Track, Airport Transfer...*
*   **Logic liên kết (Link mapping)**:
    *   Khi người dùng click vào một **tag dịch vụ** cụ thể trên card sân bay: Hệ thống sẽ redirect đến trang của sân bay đó và tự động cuộn đến phần (anchor section) giới thiệu của dịch vụ tương ứng.
        *   *Ví dụ*: Nhấp vào tag "Arrival Fast Track" trên card "Noi Bai Airport" sẽ dẫn tới: `https://avia.vnb.dev/airports/noi-bai-ha-noi/#arrival`
    *   Khi người dùng click vào liên kết **"View Services"** ở góc dưới card: Hệ thống redirect trực tiếp tới trang tổng quan của sân bay đó.
        *   *Ví dụ*: `https://avia.vnb.dev/airports/noi-bai-ha-noi/`

---

### 4.3. Trang Dịch vụ (Service Pages) và Trang Sân bay (Airport Pages)
*   Các trang này chứa form đăng ký/booking tích hợp ở khu vực đầu trang (Hero section).
*   **Nguyên tắc chung**: Áp dụng hoàn toàn các quy tắc nghiệp vụ, logic bộ lọc chéo và logic hiển thị của Quick Form trên trang chủ.
*   **Điểm khác biệt**:
    *   **Trang Sân bay con (ví dụ: Trang Sân bay Nội Bài)**: Giá trị sân bay đã được cố định sẵn (`fixedAirport = "air-han"`). Giao diện Quick Form tại đây sẽ ẩn hoặc khóa trường Sân bay, người dùng chỉ chọn Dịch vụ và Số lượng khách. Hệ thống tự động chọn gói giá phù hợp cho sân bay Nội Bài.
    *   **Trang Dịch vụ con (ví dụ: Trang eSIM)**: Dịch vụ được cố định sẵn (`vietnam-esim`). Hệ thống tự động chuyển đổi Trường 1 từ chọn "Sân bay" thành chọn "Nhà mạng" (Operator: Viettel, Vinaphone, Wintel...) và Trường 3 thành chọn gói cước eSIM tương ứng, sau đó fetch dữ liệu gói cước thực tế từ API hệ thống để hiển thị cho khách hàng chọn.

---

## 5. KIẾN TRÚC FORM CHECKOUT VÀ THANH TOÁN (BOOKING FORM SYSTEM)

Khi người dùng được chuyển hướng đến cổng booking tại `https://form-avia.vnb.dev/`, hệ thống sẽ xử lý qua quy trình từ 2 đến 3 bước (tùy dịch vụ):

```mermaid
sequenceDiagram
    autonumber
    actor Khách hàng
    participant Form as Booking Form (form-avia)
    participant Odoo as Hệ thống ERP (Odoo)
    participant FS as CRM (Freshsales)
    participant Pay as Cổng thanh toán (Stripe/PayPal)
    
    Khách hàng->>Form: Nhập thông tin & Hoàn tất bước điền thông tin (Draft)
    Note over Form, Odoo: Tự động đẩy thông tin đơn dự thảo
    Form->>Odoo: Gửi thông tin đơn hàng nháp (Draft Order / Lead)
    Odoo-->>Form: Trả về thông tin Invoice ID
    
    rect rgb(240, 240, 240)
        Note over Khách hàng, Pay: BƯỚC THANH TOÁN (PAYMENT)
        Khách hàng->>Pay: Tiến hành thanh toán qua Cổng thanh toán
        alt Thanh toán THÀNH CÔNG
            Pay-->>Form: Xác nhận Giao dịch thành công (IPN / Webhook)
            Form->>Odoo: Cập nhật trạng thái Invoice: "ĐÃ THANH TOÁN"
            Form->>FS: Đồng bộ thông tin khách hàng & Gắn tag "Paid"
            Form->>Khách hàng: Gửi Email xác nhận đặt dịch vụ thành công
        else Thanh toán THẤT BẠI hoặc HỦY GIAO DỊCH
            Pay-->>Form: Xác nhận Giao dịch thất bại / Khách hàng bấm Hủy
            Form->>Odoo: Giữ nguyên trạng thái Invoice: "CHƯA THANH TOÁN" (Not Paid)
            Form->>FS: Đẩy thông tin Lead về Freshsales (Sales chăm sóc)
            Form->>FS: Phân bổ Lead theo cơ chế Round-robin (Territory: Tour Inbound G1)
            Form->>Khách hàng: Gửi Email Marketing chăm sóc (Luồng cứu giỏ hàng bỏ quên)
        end
    end
```

### 5.1. Các bước trong Form Booking
*   **Bước 1: Thông tin dịch vụ chi tiết**: Nhập các thông tin đặc thù của dịch vụ (Số hiệu chuyến bay - Flight Number, Ngày giờ bay - Flight Date/Time, Sân bay đến/đi...).
*   **Bước 2: Thông tin cá nhân & Liên hệ**: Nhập Họ tên khách hàng (chính xác theo Hộ chiếu), Quốc tịch, Email liên hệ, Số điện thoại (ưu tiên có WhatsApp).
*   **Bước 3: Tóm tắt đơn hàng & Chọn cổng thanh toán**: Hiển thị tổng số tiền cần thanh toán dựa trên số lượng khách/xe và dịch vụ đã chọn. Khách hàng lựa chọn phương thức thanh toán (Thẻ tín dụng quốc tế qua Stripe, PayPal...).

---

## 6. QUY TRÌNH TÍCH HỢP HỆ THỐNG VÀ XỬ LÝ DỮ LIỆU (INTEGRATIONS & CRM SYNC LOGIC)

Đây là phần đặc tả logic tích hợp giữa cổng Booking Form (`https://form-avia.vnb.dev/`), hệ thống ERP Odoo và hệ thống quản trị quan hệ khách hàng Freshsales CRM.

### 6.1. Logic xử lý đơn hàng nháp (Draft Order Booking)
*   **Nguyên tắc**: Ngay khi khách hàng hoàn thành việc nhập thông tin cá nhân và nhấn chuyển sang bước thanh toán, hệ thống lập tức tạo một đơn hàng nháp (Draft Order / Draft Invoice) và đẩy dữ liệu về hệ thống Odoo để lưu trữ thông tin, ngăn ngừa việc mất thông tin khách hàng nếu họ thoát trang giữa chừng.

---

### 6.2. Kịch bản 1: Thanh toán thành công (Payment Successful)

Khi cổng thanh toán trả về trạng thái giao dịch thành công:
1.  **Cập nhật trên Odoo**:
    *   Trạng thái của Invoice tương ứng trên Odoo được chuyển sang **"Đã thanh toán" (Paid)**.
    *   Áp dụng luồng xử lý đơn hàng tự động cho các dịch vụ Fast track và Car tương tự như quy trình hiện hành của hệ thống **SB SDT** (hoặc luồng điều phối của VDT).
    *   **Nguồn đơn hàng (Source/Origin)** trên Odoo ghi nhận giá trị: `Avia.vn`.
2.  **Cập nhật trên Freshsales (CRM)**:
    *   Đồng bộ thông tin khách hàng sang Freshsales dưới trạng thái **"Khách hàng đã thanh toán thành công"** tương tự như luồng VDT hiện tại để phục vụ công tác chăm sóc sau bán.
3.  **Hệ thống gửi Email**:
    *   Hệ thống kích hoạt luồng email tự động gửi xác nhận đơn hàng thành công, đính kèm thông tin hướng dẫn điểm hẹn đón khách tại sân bay, thông tin liên lạc của điều phối viên và số hotline hỗ trợ.

---

### 6.3. Kịch bản 2: Thanh toán không thành công (Payment Failed / Canceled / Draft)

Nếu khách hàng hủy giao dịch, giao dịch bị từ chối do lỗi thẻ, hoặc khách hàng bỏ ngang ở bước thanh toán:
1.  **Cập nhật trên Odoo**:
    *   Hệ thống giữ nguyên hóa đơn ở trạng thái dự thảo hoặc chuyển sang trạng thái **"Chưa thanh toán" (Not Paid / Unpaid)** tương tự như luồng của hệ thống **SB VDT** hiện tại.
    *   **Nguồn đơn hàng (Source/Origin)** trên Odoo ghi nhận giá trị: `Avia.vn`.
2.  **Kích hoạt luồng chăm sóc tự động (Email Marketing)**:
    *   Áp dụng luồng gửi email tự động (Email Marketing / Abandoned Cart recovery) theo mẫu nội dung marketing cung cấp để nhắc nhở khách hàng hoàn tất thanh toán hoặc hỗ trợ giải đáp thắc mắc.
3.  **Tích hợp & Đẩy Lead về Freshsales CRM cho bộ phận Sales**:
    *   Toàn bộ thông tin thu thập được từ form (kể cả khi chưa thanh toán) sẽ được gửi về Freshsales dưới dạng **Lead mới** để đội ngũ Sales liên hệ trực tiếp hỗ trợ. Quy tắc phân bổ và gắn tag cụ thể như sau:
        *   **Khu vực quản lý (Territory)**: Phân bổ Lead vào vùng dữ liệu `Tour Inbound G1`.
        *   **Người phụ trách (Lead Owner)**: Chỉ định ngẫu nhiên theo cơ chế xoay vòng chia đều (**Round-robin**) cho các nhân viên Sales trong vùng `Tour Inbound G1`.
        *   **Sản phẩm quan tâm (Vidi Products)**: Hệ thống tự động điền sản phẩm tương ứng với loại dịch vụ khách đã chọn trong form (ví dụ: *Arrival Fast Track*, *eSIM*, *Airport Transfer*...).
        *   **Kênh tiếp cận (Channel)**: Ghi nhận giá trị `Website`.
        *   **Nguồn kênh chi tiết (CHANNEL DEPENDENCE/SOURCES)**: Ghi nhận giá trị `Booking`.
        *   **Nguồn chiến dịch (UTM Source)**: Ghi nhận giá trị `Avia.vn`.
        *   **Nhãn phân loại (Tag)**: Gắn tag `Avia` để phân biệt với các nguồn dịch vụ khác của tập đoàn.
        *   **Dữ liệu liên hệ (Contact Fields Mapping)**: Điền tự động toàn bộ Họ, Tên, Email, Số điện thoại và Số lượng khách/dịch vụ từ form booking vào các trường dữ liệu tương ứng trên Freshsales.
        *   **Ghi chú chi tiết (Note Mapping)**: Đổ toàn bộ thông tin chi tiết khác trong form đặt chỗ (như mã chuyến bay, ngày giờ đón, yêu cầu đặc biệt) kèm theo **đường dẫn URL đầy đủ của trang booking khách đang thao tác dang dở** vào phần **Ghi chú (Note)** của Lead trên Freshsales để nhân viên Sales nắm rõ bối cảnh khi liên hệ lại.
4.  **Thông báo nội bộ (Internal Notification)**:
    *   Hệ thống tự động bắn thông báo tức thì (Alert) vào các nhóm chat nội bộ (Zalo, Slack hoặc Telegram) của bộ phận điều hành sân bay và nhóm Sales tương tự như luồng cảnh báo đơn hàng nháp của VDT hiện tại để đảm bảo việc tiếp cận khách hàng nhanh nhất.

---

## 7. YÊU CẦU PHI CHỨC NĂNG & ĐO LƯỜNG HIỆU QUẢ (NON-FUNCTIONAL & ANALYTICS)

### 7.1. Tối ưu hóa SEO (SEO Best Practices)
*   **Title Tags & Meta Descriptions**: Mỗi trang dịch vụ và trang sân bay phải cấu hình thẻ Title và Meta Description tối ưu theo từ khóa tìm kiếm (ví dụ: *"Vietnam Airport Fast Track Services"*, *"Noi Bai Airport Transfer"*).
*   **Heading Structure**: Mỗi trang chỉ tồn tại duy nhất 1 thẻ `<h1>` (chính là tên dịch vụ hoặc tiêu đề chính của trang sân bay). Các đề mục lớn tiếp theo sử dụng cấu trúc phân cấp `<h2>`, `<h3>` chuẩn chỉ.
*   **Unique IDs**: Tất cả các phần tử tương tác (nút bấm, ô dropdown, form submit) trên giao diện phải có thuộc tính `id` duy nhất và mang tính mô tả để phục vụ kiểm thử tự động (Automation Testing) và đo lường sự kiện.

### 7.2. Tích hợp đo lường chiến dịch (Analytics & Tracking)
*   **Google Tag Manager (GTM) & Google Analytics 4 (GA4)**:
    *   Hệ thống cài đặt GTM tracking tích hợp sẵn trên toàn trang.
    *   Mỗi khi người dùng hoàn thành tương tác có ý nghĩa trên trang (Ví dụ: nhấn gửi form booking, nhấp vào nút Chat WhatsApp, nhấp gọi số hotline, hay click chuyển đổi tab dịch vụ), hệ thống JavaScript sẽ tự động kích hoạt đẩy một sự kiện có tên `avia_cta` vào `window.dataLayer`.
    *   **Tham số đo lường (Event parameters)**:
        *   `cta_type`: Nhận các giá trị phân loại như `book_submit` (submit form), `apply` (chuyển sang trang booking), `whatsapp` (click chat WhatsApp), `phone` (nhấp gọi hotline), `email` (gửi mail), `nav` (nhấp liên kết điều hướng quan trọng như card sân bay).
        *   `cta_text`: Nội dung chữ hiển thị trên nút bấm/thẻ liên kết.
        *   `cta_url`: Đường dẫn URL đích của liên kết hành động.
        *   `cta_location`: Tên phân khu/khối chứa nút bấm đó trên giao diện (ví dụ: `header`, `footer`, `reservation_form`, `top_picks`, `faq`).
