##  Toàn cảnh Workflow Giải quyết Phase 2

Quy trình 30 phút chia làm 3 bước cốt lõi được tối ưu hóa như sơ đồ dưới đây:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        PHASE 2: QUICK-ASSESS (30 MIN)                  │
└────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
       ┌──────────────────────────────────────────────────────────┐
       │ Step 1: Sàng lọc & Lựa chọn Top 3 Bài toán (5 phút)      │
       │ - Tiêu chí: Tần suất cao, Workflow rõ ràng, Đau đớn lớn │
       └──────────────────────────────────────────────────────────┘
                                    │
                                    ▼
       ┌──────────────────────────────────────────────────────────┐
       │ Step 2: Phân tích & Điền Thẻ (10 phút / Card)            │
       │ - Định vị Actor & Vẽ chuỗi Workflow thủ công             │
       │ - Xác định Điểm nghẽn (Bottleneck) & Thời gian lãng phí  │
       │ - Đề xuất Giải pháp AI (LLM/Agent) & Metric đo lường     │
       └──────────────────────────────────────────────────────────┘
                                    │
                                    ▼
       ┌──────────────────────────────────────────────────────────┐
       │ Step 3: Đánh giá Kiến trúc & Phê duyệt (5 phút)          │
       │ - Phân loại: No AI / Rule-based / LLM Prompt / Agent     │
       └──────────────────────────────────────────────────────────┘
```

---

##  Danh sách 3 Quick Problem Cards (Đã hoàn thiện)

### QUICK PROBLEM CARD #01: Tự động hóa Chẩn đoán Lỗi Động cơ qua Dữ liệu Telemetry từ xa

```
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #01                                      │
│                                                             │
│ Bài toán (1 câu): Khách hàng gặp sự cố động cơ trên đường     │
│ nhưng kỹ thuật viên mất nhiều thời gian để tra cứu mã lỗi   │
│ và lịch sử telemetry để tìm nguyên nhân gốc rễ.            │
│ Công ty thành viên: [x] VinFast  [ ] Xanh SM  [ ] Vinhomes  │
│                     [ ] Vinmec   [ ] Khác (Ghi rõ)________  │
│                                                             │
│ Ai đang đau (Actor)? Kỹ thuật viên Chẩn đoán từ xa (Remote  │
│ Diagnostic Engineer) tại Trung tâm Điều hành Bán hàng & DV. │
│                                                             │
│ Workflow thủ công hiện tại (3-5 bước):                      │
│   1. Nhận thông báo lỗi từ xe ──> 2. Truy xuất log telemetry│
│   ──> 3. Tra cứu tài liệu kỹ thuật ──> 4. Chẩn đoán & Đề xuất│
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Bước 2 & 3 ( 45 phút/lượt)│
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2 & 3            │
│ (Trích xuất bất thường từ log và RAG cứu tài liệu sửa chữa) │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│   Giảm thời gian chẩn đoán lỗi từ 60 phút ──> dưới 10 phút. │
│                                                             │
│ Quick Architecture: [ ] No AI  [ ] Rule  [ ] LLM  [x] Agent │
└─────────────────────────────────────────────────────────────┘
```

####  Chi tiết Workflow & Giải pháp Kiến trúc #01
```
[Thủ công]  Nhận Mã Lỗi (5m) ──> Đọc Log Telemetry (20m) ──> Tra Cứu Manual (25m) ──> Ra Kết Luận (10m)
                                         │                       │
                                         ▼                       ▼
[AI Agent]                      (Xử lý bất thường)       (RAG Knowledge Base)
                                         └───────────┬───────────┘
                                                     ▼
[Tối ưu]    Nhận Mã Lỗi ───────────> Agent Đề xuất Chẩn đoán & Tài liệu (2m) ──> KTV Xác nhận (3m)
```

---

### QUICK PROBLEM CARD #02: Điều phối Xe thông minh dựa trên Dự báo Nhu cầu theo Thời gian thực

```
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #02                                      │
│                                                             │
│ Bài toán (1 câu): Tài xế Xanh SM tập trung sai khu vực cao   │
│ điểm dẫn đến việc khách gọi xe chờ lâu, trong khi tài xế    │
│ trống khách ở khu vực khác không có thu nhập.               │
│ Công ty thành viên: [ ] VinFast  [x] Xanh SM  [ ] Vinhomes  │
│                     [ ] Vinmec   [ ] Khác (Ghi rõ)________  │
│                                                             │
│ Ai đang đau (Actor)? Nhân viên Điều phối Trung tâm & Tài xế │
│ Đối tác Xanh SM.                                            │
│                                                             │
│ Workflow thủ công hiện tại (3-5 bước):                      │
│   1. Theo dõi bản đồ nhiệt ──> 2. Ước lượng nhu cầu thủ công│
│   ──> 3. Phát thông báo app tổng đài ──> 4. Tài xế tự di chuyển│
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Bước 2 & 3 (20 phút/lượt)│
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2 & 3            │
│ (ML model dự báo demand kết hợp LLM sinh gợi ý định tuyến)  │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│   Giảm thời gian chờ ghép xe của khách từ 7 phút ──> dưới 2m│
│                                                             │
│ Quick Architecture: [ ] No AI  [x] Rule  [x] LLM  [ ] Agent │
└─────────────────────────────────────────────────────────────┘
```


---

### QUICK PROBLEM CARD #03: Tự động hóa Sơ tuyển Hồ sơ Bệnh án & Tóm tắt Lịch sử Y khoa

```
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #03                                      │
│                                                             │
│ Bài toán (1 câu): Bác sĩ mất nhiều thời gian đọc lại toàn bộ│
│ lịch sử bệnh án dày đặc, các kết quả xét nghiệm cũ của bệnh │
│ nhân trong các lần tái khám trước khi đưa ra phác đồ mới.    │
│ Công ty thành viên: [ ] VinFast  [ ] Xanh SM  [ ] Vinhomes  │
│                     [x] Vinmec   [ ] Khác (Ghi rõ)________  │
│                                                             │
│ Ai đang đau (Actor)? Bác sĩ Chuyên khoa tại các bệnh viện   │
│ Vinmec.                                                     │
│                                                             │
│ Workflow thủ công hiện tại (3-5 bước):                      │
│   1. Mở hệ sinh thái EHR ──> 2. Đọc chuỗi bệnh án cũ ──>    │
│   3. Tổng hợp các chỉ số bất thường ──> 4. Ghi chú vào hồ sơ│
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Bước 2 & 3 ( 15 phút/lượt)│
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2 & 3            │
│ (LLM đọc hiểu văn bản y tế, trích xuất dữ liệu có cấu trúc) │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│   Giảm thời gian tổng hợp bệnh sử từ 15 phút ──> dưới 1.5   │
│   phút mỗi bệnh nhân trước khi vào phòng khám.              │
│                                                             │
│ Quick Architecture: [ ] No AI  [ ] Rule  [x] LLM  [ ] Agent │
└─────────────────────────────────────────────────────────────┘
```

---

