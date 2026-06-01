# Tính năng hệ thống Kiên Cường

Hệ thống quản lý bán hàng lưu động và kho hàng, hỗ trợ nhân viên kinh doanh đi tuyến, nhân viên kho xử lý nhập xuất, và quản trị viên theo dõi toàn bộ hoạt động.

## Mục lục

- [Tổng quan hệ thống](#tổng-quan-hệ-thống)
- [Đăng nhập & tài khoản](#đăng-nhập--tài-khoản)
- [Bảng điều khiển](#bảng-điều-khiển-dashboard)
- [Quản lý sản phẩm](#quản-lý-sản-phẩm)
- [Tuyến bán hàng](#tuyến-bán-hàng)
- [Đơn hàng & bán hàng](#đơn-hàng--bán-hàng)
- [Quản lý khách hàng](#quản-lý-khách-hàng)
- [Quản lý kho](#quản-lý-kho)
- [Thông báo](#thông-báo)
- [Cấu hình hệ thống](#cấu-hình-hệ-thống)
- [Lịch sử thay đổi](#lịch-sử-thay-đổi-dữ-liệu)
- [Phân quyền theo vai trò](#phân-quyền-theo-vai-trò-tóm-tắt)

---

## Tổng quan hệ thống

```mermaid
flowchart LR
  subgraph Master["Dữ liệu nền"]
    SP[Sản phẩm]
    KH[Khách hàng]
    CFG[Cấu hình]
  end

  subgraph SaleFlow["Bán hàng lưu động"]
    TB[Tuyến bán hàng]
    DH[Đơn hàng]
    TT[Thanh toán]
  end

  subgraph WarehouseFlow["Kho hàng"]
    KT[Kho tổng]
    KX[Kho xe]
    NK[Nhập kho]
    XK[Xuất kho]
    KK[Kiểm kê]
  end

  subgraph Insight["Theo dõi"]
    DB[Dashboard]
    TBao[Thông báo]
  end

  Master --> SaleFlow
  KT -->|Xuất hàng| KX
  KX -->|Bán / trả| DH
  SaleFlow --> KT
  SaleFlow --> WarehouseFlow
  WarehouseFlow --> Insight
  SaleFlow --> Insight
```

**Luồng chính:** Nhập hàng vào kho tổng → Sale lấy hàng về kho xe → Đi tuyến bán tại khách → Thu tiền / ghi nợ → Trả hàng hoặc chuyển tồn về kho tổng khi cần.

---

## Đăng nhập & tài khoản

- Đăng nhập bằng tên đăng nhập và mật khẩu.
- Quên mật khẩu và đổi mật khẩu cá nhân.
- Quản trị viên quản lý danh sách người dùng: tạo, sửa, khóa/mở tài khoản.
- Phân vai trò: **Quản trị viên**, **Nhân viên kinh doanh (Sale)**, **Nhân viên kho**.
- Mỗi vai trò chỉ thấy và thao tác đúng phần việc được phân công.
- Nhập/xuất danh sách người dùng bằng file Excel.

---

## Bảng điều khiển (Dashboard)

Dành cho quản trị viên, tổng hợp nhanh tình hình kinh doanh:

- **Chỉ số KPI**: doanh số, số đơn, số khách mới, công nợ chờ thu… theo ngày/tuần/tháng/quý/năm.
- **Biểu đồ**: xu hướng doanh số, khách hàng, sản phẩm mới theo thời gian.
- **Bản đồ tuyến bán hàng**: theo dõi lộ trình và điểm ghé thăm của từng nhân viên sale.
- **Top khách hàng**: theo doanh thu và theo hạng khách hàng.
- **Top 5**: sản phẩm đối thủ, đối thủ, nhóm hàng bán chạy, loại hàng bán chạy, khách ghé thăm nhưng chưa mua.
- **Việc cần làm**: các phiếu/tuyến/thanh toán đang chờ duyệt.
- **Cảnh báo tồn kho thấp**: sản phẩm sắp hết hàng tại kho.

---

## Quản lý sản phẩm

- Danh mục sản phẩm với thông tin giá, nhóm hàng, loại hàng, hình ảnh.
- Bật/tắt trạng thái sản phẩm (ngừng kinh doanh / đang bán).
- Tìm kiếm, lọc và xem chi tiết từng sản phẩm.
- Nhập/xuất danh sách sản phẩm bằng file Excel.

---

## Tuyến bán hàng

- Sale lập tuyến: chọn ngày, mô tả, danh sách khách hàng cần ghé thăm.
- Gửi tuyến chờ quản trị viên duyệt hoặc từ chối.
- Sau khi duyệt, sale **bắt đầu tuyến** và **kết thúc tuyến** khi hoàn thành.
- **Check-in / Check-out** tại từng khách hàng bằng GPS và ảnh chụp thực tế.
- Hệ thống kiểm tra vị trí check-in so với địa chỉ khách hàng; tự lưu tọa độ cho khách hàng mới.
- Bổ sung khách vào tuyến đang thực hiện (nếu cần).
- Xem tuyến trên bản đồ.

### Trạng thái tuyến bán hàng

```mermaid
stateDiagram-v2
    [*] --> ChoDuyet: Sale gửi tuyến
    ChoDuyet --> DaDuyet: Quản trị duyệt
    ChoDuyet --> KhongDuyet: Quản trị từ chối
    DaDuyet --> DangThucHien: Sale bắt đầu tuyến
    DangThucHien --> HoanThanh: Sale kết thúc tuyến
    KhongDuyet --> [*]
    HoanThanh --> [*]

    note right of ChoDuyet: Chờ duyệt
    note right of DaDuyet: Đã duyệt
    note right of DangThucHien: Đang thực hiện
    note right of HoanThanh: Hoàn thành
    note right of KhongDuyet: Không duyệt
```

### Một ngày làm việc của Sale (tuyến bán hàng)

```mermaid
flowchart TD
    A[Lập tuyến + chọn khách] --> B{Quản trị duyệt?}
    B -->|Không| Z[Kết thúc / chỉnh sửa tuyến]
    B -->|Có| C[Bắt đầu tuyến]
    C --> D[Đến khách hàng]
    D --> E[Check-in GPS + ảnh]
    E --> F[Nghiệp vụ tại điểm bán]
    F --> G[Check-out khách]
    G --> H{Còn khách trong tuyến?}
    H -->|Có| D
    H -->|Không| I[Kết thúc tuyến]
```

### Việc có thể làm khi đang check-in tại khách

```mermaid
flowchart LR
    CI[Check-in tại khách] --> O1[Tạo đơn hàng]
    CI --> O2[Tạo đơn chia sẻ]
    CI --> O3[Phiếu đổi hàng lỗi]
    CI --> O4[Phiếu trả hàng]
    CI --> O5[Báo cáo đối thủ]
    O1 --> CO[Check-out]
    O2 --> CO
    O3 --> CO
    O4 --> CO
    O5 --> CO
```

---

## Đơn hàng & bán hàng

### Đơn hàng thường (tại tuyến)

- Tạo đơn khi đang check-in tại khách hàng.
- Chọn sản phẩm từ kho xe, nhập số lượng, chiết khấu, ghi chú.
- Tự áp dụng chiết khấu theo hạng khách hàng.
- Hỗ trợ đơn có/không VAT.
- Trừ tồn kho xe khi hoàn tất đơn.
- Thanh toán ngay (tiền mặt/chuyển khoản) hoặc ghi nhận nợ.

```mermaid
flowchart LR
    T1[Tạo đơn từ kho xe] --> T2[Tính tiền + chiết khấu hạng]
    T2 --> T3[Trừ tồn kho xe]
    T3 --> T4{Thanh toán?}
    T4 -->|Tiền mặt| T5[Hoàn tất]
    T4 -->|Chuyển khoản| T6[Chờ duyệt CK]
    T4 -->|Ghi nợ| T7[Công nợ]
    T6 --> T8[Duyệt CK] --> T5
    T7 --> T9[Thu thêm sau] --> T5
```

### Đơn hàng chia sẻ

- Sale tạo đơn tại tuyến nhưng giao cho **kho tổng** xử lý đóng gói và giao hàng.
- Luồng xử lý: chờ xử lý → đóng gói → vận chuyển → hoàn thành (hoặc từ chối nếu thiếu hàng).
- Nhân viên kho đóng gói, nhập thông tin vận chuyển; quản trị viên xác nhận thanh toán và hoàn tất.

#### Trạng thái đơn chia sẻ

```mermaid
stateDiagram-v2
    [*] --> ChoXuLy: Sale tạo đơn
    ChoXuLy --> DangDongGoi: Kho bắt đầu đóng gói
    ChoXuLy --> TuChoi: Kho từ chối
    DangDongGoi --> DangVanChuyen: Kho gửi hàng
    DangVanChuyen --> HoanThanh: Quản trị xác nhận CK
    TuChoi --> [*]
    HoanThanh --> [*]

    note right of ChoXuLy: Chờ xử lý
    note right of DangDongGoi: Đang đóng gói
    note right of DangVanChuyen: Đang vận chuyển
    note right of HoanThanh: Hoàn thành
    note right of TuChoi: Từ chối
```

#### Quy trình đơn chia sẻ (theo vai trò)

```mermaid
flowchart TB
    subgraph Sale["Nhân viên Sale"]
        S1[Tạo đơn chia sẻ tại tuyến]
    end
    subgraph Kho["Nhân viên kho"]
        K1[Đóng gói + trừ tồn kho tổng]
        K2[Nhập DVVC + ảnh phiếu gửi]
    end
    subgraph QT["Quản trị viên"]
        Q1[Xác nhận thanh toán + ảnh CK]
        Q2[Hoàn tất đơn]
    end

    S1 --> K1
    K1 --> K2
    K2 --> Q1
    Q1 --> Q2
```

### Phiếu đổi hàng lỗi

- Tạo khi sale đang ghé khách: thu hàng lỗi, đổi hàng mới cho khách.
- Hệ thống tính chênh lệch tiền (khách bù thêm hoặc được hoàn lại).
- Cập nhật tồn kho bán được và tồn hàng lỗi trên kho xe.

```mermaid
flowchart LR
    P1[Thu hàng lỗi từ khách] --> P2[Đổi hàng mới từ kho xe]
    P2 --> P3{Tính chênh lệch tiền}
    P3 -->|Khách trả thêm| P4[Thu tiền]
    P3 -->|Hoàn cho khách| P5[Chi tiền]
    P2 --> P6[Cộng tồn hàng lỗi kho xe]
    P2 --> P7[Trừ tồn bán được kho xe]
    P6 --> P8[Có thể tạo phiếu thu lỗi về kho tổng]
```

### Phiếu trả hàng

- Trả hàng từ đơn đã bán, có thể kèm đổi sang sản phẩm khác.
- Ghi nhận hình thức thanh toán phần chênh lệch (tiền mặt/chuyển khoản).
- Cập nhật tồn kho xe tương ứng.

### Quản lý thanh toán

- Xem danh sách các lần thanh toán của đơn hàng.
- Ghi nhận thanh toán bổ sung (tiền mặt hoặc chuyển khoản kèm ảnh minh chứng).
- Duyệt thanh toán chuyển khoản đang chờ xác nhận.
- Theo dõi trạng thái: chưa trả / trả một phần / đã trả đủ.

```mermaid
flowchart TD
    P0[Đơn hàng] --> P1{Hình thức thanh toán}
    P1 -->|Tiền mặt| P2[Ghi nhận ngay]
    P1 -->|Chuyển khoản| P3[Chờ duyệt + ảnh CK]
    P3 --> P4[Quản trị / Sale duyệt]
    P4 --> P2
    P2 --> P5{Đã trả đủ?}
    P5 -->|Chưa| P6[Thu thêm các lần sau]
    P6 --> P1
    P5 -->|Rồi| P7[Đã trả đủ]
```

---

## Quản lý khách hàng

- Danh sách khách hàng với thông tin liên hệ, địa chỉ, tọa độ, trạng thái.
- Xem chi tiết khách: thông tin chung, hạng khách, tiến độ doanh số quý, lịch sử đơn hàng, báo cáo đối thủ liên quan.
- Tạo, sửa, xóa khách hàng.
- Nhập/xuất danh sách khách hàng bằng file Excel.

### Hạng khách hàng

- Thiết lập các hạng (A+, A, B, C, Loyal…) với mốc doanh thu và mức chiết khấu.
- Tự gán hạng cho khách theo doanh thu năm trước.
- Theo dõi tiến độ doanh số theo quý so với chỉ tiêu hạng.
- Chiết khấu hạng tự áp dụng khi tạo đơn hàng.

```mermaid
flowchart LR
    DT[Doanh thu năm trước] --> HG[Xác định hạng năm nay]
    HG --> CK[Mức chiết khấu cố định]
    CK --> DH[Tự áp dụng khi tạo đơn]
    DH --> TQ[Theo dõi tiến độ theo quý]
```

### Đối thủ & báo cáo đối thủ

- Quản lý danh sách đối thủ cạnh tranh.
- Sale ghi nhận báo cáo tại cửa hàng khách: sản phẩm đối thủ, giá, ghi chú, ảnh.
- Xem lịch sử báo cáo theo khách hàng hoặc theo đối thủ.

---

## Quản lý kho

### Kho tổng

- Quản lý danh sách kho, thông tin kho, nhân viên phụ trách.
- Xem tồn kho bán được, tồn hàng lỗi và lịch sử biến động tồn kho.

### Kho xe

- Mỗi kho xe gắn với một nhân viên sale và thông tin xe (biển số, loại xe…).
- Xem tồn kho bán được, tồn hàng lỗi và lịch sử nhập xuất trên từng kho xe.

### Tồn kho VAT

- Theo dõi riêng lượng hàng đã xuất hóa đơn VAT (dành cho quản trị viên).

### Đơn nhập kho

- Tạo phiếu nhập hàng vào kho tổng.
- Kiểm tra số lượng thực nhận so với dự kiến khi hoàn thành.
- Tự cập nhật tồn kho kho tổng.

```mermaid
stateDiagram-v2
    [*] --> Nhap: Tạo phiếu
    Nhap --> HoanThanh: Kho hoàn thành + nhập SL thực
    Nhap --> Huy: Hủy phiếu
    HoanThanh --> [*]
    Huy --> [*]

    note right of Nhap: Nháp
    note right of HoanThanh: Hoàn thành
    note right of Huy: Đã hủy
```

### Đơn xuất kho (xuất cho kho xe)

- Sale tạo phiếu đề nghị lấy hàng từ kho tổng về kho xe.
- Nhân viên kho duyệt hoặc từ chối; khi duyệt xác nhận số lượng thực xuất và **cập nhật tồn kho tổng + kho xe ngay**.

#### Trạng thái đơn xuất kho

```mermaid
stateDiagram-v2
    [*] --> ChoDuyet: Sale tạo phiếu
    ChoDuyet --> DaDuyet: Kho duyệt + cập nhật tồn
    ChoDuyet --> TuChoi: Kho từ chối
    DaDuyet --> [*]
    TuChoi --> [*]

    note right of ChoDuyet: Chờ duyệt
    note right of DaDuyet: Đã duyệt
    note right of TuChoi: Từ chối
```

#### Quy trình đơn xuất kho

```mermaid
flowchart TB
    subgraph Sale["Nhân viên Sale"]
        S1[Tạo phiếu + danh sách hàng]
    end
    subgraph Kho["Nhân viên kho"]
        K1{Kiểm tra tồn}
        K2[Duyệt + xác nhận SL thực xuất]
        K3[Từ chối]
    end

    S1 --> K1
    K1 -->|Đủ hàng| K2
    K1 -->|Không đủ| K3
    K2 --> R1[Trừ kho tổng]
    R1 --> R2[Cộng kho xe]
```

### Đơn thu lỗi kho xe

- Chuyển hàng lỗi từ kho xe về kho tổng (liên kết với phiếu đổi hàng lỗi).
- Nhân viên kho kiểm kê thực tế, duyệt hoặc từ chối.
- Cập nhật tồn hàng lỗi ở kho xe và kho tổng.

```mermaid
stateDiagram-v2
    [*] --> ChoKiemKe: Tạo phiếu thu lỗi
    ChoKiemKe --> ChoKiemTra: Kho kiểm kê xong
    ChoKiemTra --> DaDuyet: Kho duyệt
    ChoKiemTra --> TuChoi: Kho từ chối
    DaDuyet --> [*]
    TuChoi --> [*]

    note right of ChoKiemKe: Chờ kiểm kê
    note right of ChoKiemTra: Chờ kiểm tra
    note right of DaDuyet: Đã duyệt
    note right of TuChoi: Từ chối
```

### Đơn chuyển hàng (giữa hai kho xe)

- Sale A chuyển hàng sang kho xe của Sale B.
- Sale B xác nhận nhận hàng hoặc từ chối; Sale A có thể hủy phiếu khi còn chờ.

```mermaid
stateDiagram-v2
    [*] --> ChoNhan: Sale A tạo phiếu
    ChoNhan --> DaNhan: Sale B nhận hàng
    ChoNhan --> TuChoi: Sale B từ chối
    ChoNhan --> DaHuy: Sale A hủy
    DaNhan --> [*]
    TuChoi --> [*]
    DaHuy --> [*]

    note right of ChoNhan: Chờ nhận
    note right of DaNhan: Đã nhận
    note right of TuChoi: Từ chối
    note right of DaHuy: Đã hủy
```

### Trả tồn kho xe

- Sale tạo phiếu trả hàng bán được từ kho xe về kho tổng.
- Nhân viên kho kiểm thực tế từng dòng và duyệt/từ chối.
- Cập nhật tồn kho kho xe và kho tổng.

```mermaid
stateDiagram-v2
    [*] --> ChoDuyet: Sale tạo phiếu
    ChoDuyet --> DaDuyet: Kho duyệt
    ChoDuyet --> TuChoi: Kho từ chối
    DaDuyet --> [*]
    TuChoi --> [*]

    note right of ChoDuyet: Chờ duyệt
    note right of DaDuyet: Đã duyệt
    note right of TuChoi: Từ chối
```

### Kiểm kê kho

- Tạo phiếu kiểm kê cho kho tổng hoặc kho xe.
- Kiểm đếm tồn thực tế (hàng bán được và hàng lỗi).
- Hoàn thành kiểm kê → hệ thống điều chỉnh tồn kho cho khớp thực tế.
- Trong lúc kiểm kê, kho liên quan tạm khóa các thao tác nhập xuất.

```mermaid
stateDiagram-v2
    [*] --> ChoKiem: Tạo phiếu kiểm kê
    ChoKiem --> DangKiem: Bắt đầu kiểm
    DangKiem --> DaKiem: Hoàn thành + điều chỉnh tồn
    ChoKiem --> Huy: Hủy phiếu
    DangKiem --> Huy
    DaKiem --> [*]
    Huy --> [*]

    note right of ChoKiem: Chờ kiểm
    note right of DangKiem: Đang kiểm
    note right of DaKiem: Đã kiểm
    note right of Huy: Đã hủy
```

```mermaid
flowchart TB
    subgraph QT["Quản trị / Kho"]
        A[Tạo phiếu kiểm kê]
        B[Bắt đầu kiểm]
        C[Nhập SL thực tế]
        D[Hoàn thành]
    end
    subgraph HeThong["Hệ thống"]
        L[Tạm khóa nhập xuất kho đó]
        U[Điều chỉnh tồn cho khớp]
    end

    A --> L
    A --> B
    B --> C
    C --> D
    D --> U
```

---

## Thông báo

- Nhận thông báo realtime về các sự kiện nghiệp vụ: tuyến được duyệt, phiếu xuất kho chờ duyệt, kiểm kê mới, đơn chia sẻ, chuyển hàng giữa kho xe, trả hàng…
- Xem danh sách thông báo, lọc theo loại, đánh dấu đã đọc.
- Bấm vào thông báo để mở đúng phiếu/đơn liên quan.

```mermaid
flowchart LR
    SK[Sự kiện nghiệp vụ] --> TB[Thông báo trong app]
    TB --> ND[Nội dung + loại]
    TB --> LK[Link tới phiếu/đơn]
    LK --> MT[Mở đúng màn hình xử lý]
```

---

## Cấu hình hệ thống

- **Danh sách chọn**: quản lý các giá trị dropdown dùng chung (nhóm hàng, loại hàng, v.v.).
- **Danh sách phụ thuộc**: thiết lập các lựa chọn phụ thuộc lẫn nhau (ví dụ loại hàng thuộc nhóm hàng nào).

---

## Lịch sử thay đổi dữ liệu

- Tự ghi lại ai thay đổi gì, lúc nào trên các dữ liệu quan trọng (người dùng, sản phẩm, khách hàng, kho, phiếu nhập kho, cấu hình…).
- Xem lịch sử chỉnh sửa ngay trong trang chi tiết từng hạng mục.

---

## Phân quyền theo vai trò (tóm tắt)

| Vai trò | Phạm vi chính |
|---------|---------------|
| **Quản trị viên** | Toàn quyền: dashboard, tài khoản, cấu hình, tồn kho VAT, duyệt tuyến, hoàn tất đơn chia sẻ… |
| **Nhân viên kinh doanh** | Tuyến bán hàng, đơn hàng, khách hàng, đối thủ, phiếu xuất/chuyển/trả kho xe, thanh toán |
| **Nhân viên kho** | Kho tổng, kho xe, nhập/xuất kho, kiểm kê, duyệt phiếu, xử lý đơn chia sẻ |

Mỗi người dùng chỉ thấy dữ liệu thuộc phạm vi của mình (ví dụ: sale chỉ thấy đơn/tuyến/phiếu do mình tạo; nhân viên kho chỉ thấy kho mình phụ trách).

```mermaid
flowchart TB
    subgraph Owner["Quản trị viên"]
        O1[Dashboard + KPI]
        O2[Tài khoản + cấu hình]
        O3[Duyệt tuyến]
        O4[Tồn kho VAT]
        O5[Hoàn tất đơn chia sẻ]
    end

    subgraph Sale["Nhân viên Sale"]
        S1[Tuyến + check-in]
        S2[Đơn hàng + thanh toán]
        S3[Khách hàng + đối thủ]
        S4[Phiếu xuất / chuyển / trả kho xe]
    end

    subgraph WH["Nhân viên kho"]
        W1[Nhập / xuất kho tổng]
        W2[Duyệt phiếu kho]
        W3[Đóng gói đơn chia sẻ]
        W4[Kiểm kê]
    end

    Owner -.->|Giám sát| Sale
    Owner -.->|Giám sát| WH
    Sale -->|Đề nghị hàng| WH
    WH -->|Cấp hàng| Sale
```

---
