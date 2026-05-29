# Problem Candidates

## 1. Tìm phòng trọ quanh Vinhomes

* Lăng kính: Tốn thời gian
* Problem: Người mới chuyển tới khu Vinhomes phải nhắn nhiều môi giới và tìm phòng qua nhiều nguồn khác nhau vì thông tin bị phân tán.
* Actor: Sinh viên, intern, người mới đi làm
* Dấu hiệu thật:

  * Mất 1-3 ngày để tìm được phòng phù hợp
  * Nhiều bài đăng hết phòng nhưng chưa xóa
  * Ảnh đăng khác thực tế

---

## 2. Chủ trọ/môi giới đăng thông tin không chính xác

* Lăng kính: Pain từ người khác
* Problem: Người thuê thường gặp tình trạng phòng ngoài thực tế khác ảnh hoặc giá/phí phát sinh không giống bài đăng.
* Actor: Người thuê trọ
* Dấu hiệu thật:

  * Phải đi xem nhiều nơi mới chốt được
  * Dễ mất thời gian và chi phí đi lại
  * Có trường hợp cọc nhầm phòng không phù hợp

---

## 3. Chọn đồ ăn trong canteen mất nhiều thời gian

* Lăng kính: Lặp lại
* Problem: Sinh viên và nhân viên văn phòng mỗi ngày phải mất thời gian suy nghĩ ăn gì vì thiếu thông tin về giá, chất lượng và độ đông của quán.
* Actor: Sinh viên, nhân viên văn phòng
* Dấu hiệu thật:

  * Mất 15-20 phút mỗi ngày để chọn món
  * Hay đổi quán nhiều lần trước khi mua
  * Dễ chọn phải quán chờ lâu

---

## 4. Giá đồ ăn nội khu quá cao

* Lăng kính: Tốn tiền
* Problem: Đồ ăn trong khu đô thị hoặc canteen có giá cao nhưng khó biết quán nào đang có deal hoặc combo hợp lý.
* Actor: Người sống trong khu đô thị, sinh viên
* Dấu hiệu thật:

  * Một bữa ăn thường 50k-80k
  * Tốn nhiều chi phí ăn uống mỗi tuần
  * Người dùng thường phải tự săn mã giảm giá

---

## 5. Không biết quán nào đang đông hoặc hết món

* Lăng kính: AI có thể tốt hơn
* Problem: Người dùng không có dữ liệu realtime về độ đông, thời gian chờ hoặc trạng thái món ăn nên thường mua theo cảm tính.
* Actor: Người ăn trong canteen hoặc khu đô thị
* Dấu hiệu thật:

  * Chờ đồ ăn 20-30 phút vào giờ cao điểm
  * Có trường hợp xếp hàng lâu nhưng quán hết món
  * Thường phải đi khảo sát trực tiếp từng quán

# Problem Card #1 – Tìm phòng trọ quanh Vinhomes

## Bài toán mô tả:

Người mới chuyển tới khu Vinhomes thường mất nhiều thời gian để tìm phòng phù hợp vì thông tin nằm rải rác ở Facebook, môi giới và group chat. Ảnh phòng, giá thuê và trạng thái còn phòng thường không chính xác.

---

## Actor:

* Sinh viên
* Intern
* Người mới đi làm

---

## Thời điểm / bối cảnh:

* Cuối tháng
* Đầu kỳ thực tập
* Khi gần hết hợp đồng thuê

---

## Current workflow:

1. Search bài đăng trong Facebook group
2. Nhắn nhiều môi giới khác nhau
3. Xin ảnh/video phòng
4. So sánh giá + vị trí
5. Đi xem phòng thực tế
6. Kiểm tra phí phát sinh
7. Đặt cọc

---

## Bottleneck:

* Tin đăng hết phòng nhưng chưa xóa
* Ảnh khác thực tế
* Phải nhắn nhiều người mới đủ thông tin
* Khó so sánh giá thật

---

## Impact:

* Mất 1-3 ngày để tìm phòng
* Đi xem nhiều nơi rất tốn thời gian
* Dễ bị cọc nhầm hoặc thuê giá cao

---

## Success metric:

* Giảm thời gian tìm phòng từ vài ngày xuống dưới 2 giờ
* Giảm số lần đi xem phòng
* Tăng tỉ lệ “đúng như mô tả”

---

## Non-AI alternative:

* Excel tổng hợp phòng
* Môi giới quen
* Telegram/Zalo group

---

## AI hypothesis:

AI hỗ trợ:

* Auto summarize thông tin phòng
* Match theo budget/location
* Detect bài đăng thiếu minh bạch
* Generate shortlist phù hợp

---

## Phán đoán ban đầu:

**Workflow**

---

## Current workflow (Mermaid)

```mermaid
flowchart TD
    A[Search Facebook] --> B[Nhắn nhiều môi giới]
    B --> C[So sánh giá]
    C --> D[Đi xem phòng]
    D --> E[Kiểm tra hợp đồng]
    E --> F[Đặt cọc]

    F -.-> G([🔴 Bottleneck:<br/>Thông tin không đồng nhất])

    classDef bottleneck fill:#ffe5e5,stroke:#ff4d4f,stroke-width:2px,color:#b30000;
    class G bottleneck;
```

---

## Future workflow (Mermaid)

```mermaid
flowchart TD
    A[Nhập budget + location] --> B[Auto pull listings]
    B --> C[AI lọc & summarize]
    C --> D[Shortlist phòng phù hợp]
    D --> E[Đi xem 1-2 phòng]

    E -.-> F([🟢 Human boundary:<br/>User vẫn tự quyết định đặt cọc])

    classDef human fill:#e8ffe8,stroke:#34c759,stroke-width:2px,color:#0b6b2e;
    class F human;
```

---

# Problem Card #2 – Chọn đồ ăn trong canteen

## Bài toán mô tả:

Sinh viên và nhân viên văn phòng thường mất nhiều thời gian mỗi ngày để quyết định ăn gì trong canteen vì thiếu thông tin về giá, độ đông, chất lượng món và thời gian chờ.

---

## Actor:

* Sinh viên
* Nhân viên văn phòng

---

## Thời điểm / bối cảnh:

* Giờ nghỉ trưa
* Giờ tan học/tan làm

---

## Current workflow:

1. Đi quanh canteen xem quán
2. Xem menu từng nơi
3. Hỏi giá hoặc nhìn suất ăn
4. Quan sát hàng chờ
5. Phân vân giữa nhiều quán
6. Chọn món
7. Chờ đồ ăn

---

## Bottleneck:

* Không biết quán nào ngon/rẻ
* Không biết quán nào đông
* Mất thời gian đi khảo sát từng quán
* Dễ chọn phải quán chờ lâu

---

## Impact:

* Mất 15-20 phút mỗi ngày chỉ để chọn món
* Giờ nghỉ trưa bị ngắn lại
* Dễ mua đồ ăn không đúng kỳ vọng

---

## Success metric:

* Giảm thời gian chọn món từ 20 phút xuống dưới 5 phút
* Giảm thời gian chờ
* Tăng mức độ hài lòng khi ăn

---

## Non-AI alternative:

* Hỏi bạn bè
* Nhóm review đồ ăn
* Ăn cố định một quán quen

---

## AI hypothesis:

AI hỗ trợ:

* Recommend quán theo budget
* Predict độ đông
* Suggest món theo lịch sử ăn uống
* Tóm tắt review nhanh

---

## Phán đoán ban đầu:

**Rule**

---

## Current workflow (Mermaid)

```mermaid
flowchart TD
    A[Đi quanh canteen xem quán] --> B[Xem menu từng nơi]
    B --> C[Hỏi giá hoặc nhìn suất ăn]
    C --> D[Quan sát hàng chờ]
    D --> E[Phân vân giữa nhiều quán]
    E --> F[Chọn món]
    F --> G[Chờ đồ ăn]

    G -.-> H([🔴 Bottleneck:<br/>Thiếu thông tin realtime])

    classDef bottleneck fill:#ffe5e5,stroke:#ff4d4f,stroke-width:2px,color:#b30000;
    class H bottleneck;
```

---

## Future workflow (Mermaid)

```mermaid
flowchart TD
    A[Nhập budget + preference] --> B[App pull dữ liệu quán]
    B --> C[AI recommend quán phù hợp]
    C --> D[Hiển thị độ đông + thời gian chờ]
    D --> E[User chọn món]
    E --> F[Đến lấy đồ ăn]

    F -.-> G([🟢 Human boundary:<br/>User vẫn tự quyết định mua])

    classDef human fill:#e8ffe8,stroke:#34c759,stroke-width:2px,color:#0b6b2e;
    class G human;
```

---

# Problem Card #3 – Giá đồ ăn nội khu quá cao

## Bài toán mô tả:

Người sống trong khu đô thị thường khó tìm được đồ ăn có giá hợp lý vì các quán trong nội khu có mức giá cao và thiếu công cụ so sánh deal/combo giữa nhiều quán.

---

## Actor:

* Sinh viên
* Người mới đi làm
* Cư dân sống trong khu đô thị

---

## Thời điểm / bối cảnh:

* Buổi trưa
* Buổi tối
* Cuối tháng khi cần tối ưu chi tiêu

---

## Current workflow:

1. Mở app giao đồ ăn
2. Search quán gần khu vực
3. So sánh giá từng quán
4. Xem phí ship
5. Tìm mã giảm giá
6. Đắn đo giữa nhiều lựa chọn
7. Đặt món

---

## Bottleneck:

* Giá giữa các app khác nhau
* Khó biết combo nào lợi nhất
* Mã giảm giá thay đổi liên tục
* Tốn thời gian so sánh thủ công

---

## Impact:

* Mỗi tuần tốn thêm nhiều chi phí ăn uống
* Mất thời gian tìm deal
* Dễ mua theo cảm tính

---

## Success metric:

* Giảm chi phí ăn uống mỗi tuần
* Giảm thời gian so sánh giá
* Tăng số lần mua được deal tốt

---

## Non-AI alternative:

* Tự săn mã giảm giá
* Theo dõi nhiều app giao đồ ăn
* Hỏi bạn bè chia sẻ deal

---

## AI hypothesis:

AI hỗ trợ:

* Auto compare giá nhiều app
* Detect combo tối ưu
* Recommend quán theo budget
* Theo dõi deal realtime

---

## Phán đoán ban đầu:

**Agent**

---

## Current workflow (Mermaid)

```mermaid
flowchart TD
    A[Mở app giao đồ ăn] --> B[Search quán gần khu vực]
    B --> C[So sánh giá từng quán]
    C --> D[Xem phí ship]
    D --> E[Tìm mã giảm giá]
    E --> F[Đắn đo giữa nhiều lựa chọn]
    F --> G[Đặt món]

    G -.-> H([🔴 Bottleneck:<br/>So sánh deal thủ công])

    classDef bottleneck fill:#ffe5e5,stroke:#ff4d4f,stroke-width:2px,color:#b30000;
    class H bottleneck;
```

---

## Future workflow (Mermaid)

```mermaid
flowchart TD
    A[Nhập budget ăn uống] --> B[Agent scan nhiều app]
    B --> C[Compare giá + deal]
    C --> D[Recommend lựa chọn tối ưu]
    D --> E[User confirm món]
    E --> F[Đặt hàng]

    F -.-> G([🟢 Human boundary:<br/>User vẫn xác nhận thanh toán])

    classDef human fill:#e8ffe8,stroke:#34c759,stroke-width:2px,color:#0b6b2e;
    class G human;
```
