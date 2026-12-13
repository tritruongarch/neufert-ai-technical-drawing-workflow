# Neufert AI Technical Drawing Workflow

## Concept to Detail — Quy trình bản vẽ kỹ thuật AI theo Neufert

**Professional English framework · Human-led AI · Dimension-checked drawings**

Không gian này là hệ thống làm việc chuyên nghiệp cho kiến trúc sư và họa viên kỹ thuật: dùng AI để tăng tốc phân tích, phát triển phương án và kiểm tra bản vẽ, đồng thời dùng các nguyên tắc nhân trắc học, công năng và tổ chức không gian của Neufert làm tham chiếu thiết kế. Con người giữ quyền quyết định; AI không thay thế tiêu chuẩn, quy chuẩn địa phương, kỹ sư chuyên ngành hay trách nhiệm nghề nghiệp.

> **Core principle:** Concept đúng công năng trước, detail đúng cấu tạo sau; mọi kích thước phải truy vết được tới nguồn, bản vẽ và người phê duyệt.

---

## 1. Hai giai đoạn chính — Two Design Tracks

| Giai đoạn | Mục tiêu | Đầu vào | Đầu ra | Cổng phê duyệt |
|---|---|---|---|---|
| **Concept Design** | Định hình ý tưởng, công năng, tỷ lệ và trải nghiệm không gian | Brief, hiện trạng, quy hoạch, nhu cầu sử dụng, ngân sách | Sơ đồ công năng, mặt bằng concept, mặt cắt nguyên lý, phối cảnh, bảng diện tích, vật liệu định hướng | Chốt phương án, diện tích, lưới cột, cao độ và hướng phát triển |
| **Detail Design** | Chuyển concept thành bản vẽ thi công rõ, phối hợp và kiểm chứng được | Concept đã duyệt, khảo sát, kết cấu, MEP, vật liệu, nhà sản xuất | Mặt bằng/mặt đứng/mặt cắt chi tiết, chi tiết cấu tạo, cửa, cầu thang, vệ sinh, bếp, trần, sàn, mái, chống thấm, bảng thống kê | Kiểm tra va chạm, kích thước, cao độ, vật liệu và khả năng thi công |

## 2. Quy trình tổng thể — End-to-End Workflow

```mermaid
flowchart LR
    A[Brief & Survey] --> B[Concept Design]
    B --> C{Concept Approval}
    C -->|Revise| B
    C -->|Approved| D[Design Development]
    D --> E[Detail Design]
    E --> F[AI + Human QA/QC]
    F -->|Issues found| E
    F -->|Passed| G[Issued Drawings]
```

1. **Brief & Survey — Tiếp nhận và khảo sát:** xác định người dùng, công năng, giới hạn khu đất, pháp lý, hiện trạng và rủi ro.
2. **Concept Design — Thiết kế ý tưởng:** tổ chức không gian, giao thông, ánh sáng, thông gió, tỷ lệ và hình khối.
3. **Neufert Check — Kiểm tra tham chiếu:** đối chiếu lối đi, khoảng thao tác, cầu thang, cửa, bếp, vệ sinh và đồ nội thất với nguồn tham chiếu hợp lệ.
4. **Design Development — Phát triển thiết kế:** khóa lưới cột, cao độ, trục, vật liệu chính và hệ thống kỹ thuật.
5. **Detail Design — Thiết kế chi tiết:** vẽ cấu tạo theo lớp, điểm tiếp giáp, dung sai, phụ kiện và trình tự thi công.
6. **Coordination — Phối hợp bộ môn:** kiểm tra kiến trúc với kết cấu, điện, nước, điều hòa, PCCC và nội thất.
7. **QA/QC — Kiểm soát chất lượng:** AI rà soát tính nhất quán; kiến trúc sư kiểm tra nguồn, kích thước và quyết định cuối.
8. **Issue — Phát hành:** đặt tên tệp, phiên bản, ngày phát hành, trạng thái bản vẽ và nhật ký thay đổi.

## 3. Vai trò của AI — AI Operating Model

AI được dùng như trợ lý phân tích và kiểm tra, không phải người ký duyệt bản vẽ.

- Tóm tắt brief, lập bảng yêu cầu và phát hiện thông tin còn thiếu.
- Đề xuất phương án bố trí, so sánh ưu/nhược điểm và kịch bản sử dụng.
- Lập checklist theo từng không gian, từng loại bản vẽ và từng chi tiết.
- Rà soát mâu thuẫn giữa mặt bằng, mặt cắt, mặt đứng, bảng cửa và ghi chú.
- Chuẩn hóa thuật ngữ tiếng Anh, tên layer, mã bản vẽ và mô tả chi tiết.
- Ghi lại giả định, nguồn tham chiếu, câu hỏi mở và quyết định đã phê duyệt.

### Khung prompt chuyên nghiệp — Professional Prompt Framework

```text
Role: Senior architectural technologist
Context: [project type, location, stage, approved concept]
Inputs: [drawings, dimensions, constraints, reference source]
Task: [specific concept or detail task]
Constraints: [codes, budget, structure, materials, accessibility]
Output: [table / checklist / drawing notes / options]
Verification: List assumptions, conflicts, missing data and items
              requiring human approval. Do not invent dimensions.
```

## 4. Nguyên tắc Neufert — Neufert-Based Principles

- Thiết kế từ cơ thể người, hành vi sử dụng và khoảng thao tác thực tế.
- Ưu tiên giao thông rõ, ít xung đột; không gian phụ trợ không phá vỡ không gian chính.
- Kích thước phải đi cùng ngữ cảnh: người dùng, đồ đạc, thiết bị, vật liệu và dung sai thi công.
- Không sao chép bảng biểu có bản quyền; luôn kiểm chứng bằng bản Neufert hợp lệ, tiêu chuẩn hiện hành và điều kiện dự án.
- Khi Neufert, quy chuẩn địa phương và yêu cầu chủ đầu tư khác nhau, ghi rõ nguồn được chọn và lý do.

## 5. Cấu trúc tài liệu — Repository Structure

- [`docs/01-concept-design.md`](docs/01-concept-design.md) — quy trình concept, đầu ra và checklist phê duyệt.
- [`docs/02-detail-design.md`](docs/02-detail-design.md) — quy trình detail, cấu tạo và kiểm tra thi công.
- [`docs/03-ai-qa-qc-checklist.md`](docs/03-ai-qa-qc-checklist.md) — checklist AI + con người cho QA/QC và phát hành bản vẽ.
- Dự án liên quan: [Arch Tristan — Technical Drawing AI](https://github.com/tritruongarch/tristan)

## 6. Chuẩn đầu ra — Professional Deliverables

- **Concept package:** brief, site analysis, zoning diagram, plans, sections, elevations, 3D views, area schedule, material direction.
- **Detail package:** coordinated plans, enlarged plans, wall sections, construction details, door/window schedules, finishes schedule, specifications and revision log.
- **Quality record:** assumptions log, reference log, clash/issue log, approval record and issued-drawing register.

## 7. Quy tắc an toàn nghề nghiệp — Professional Guardrails

1. Không bịa kích thước, tiêu chuẩn, vật liệu hoặc thông số nhà sản xuất.
2. Mọi đề xuất của AI phải được kiểm chứng trên bản vẽ gốc và tại hiện trường khi cần.
3. Bản vẽ phát hành phải có phiên bản, trạng thái, người kiểm tra và ngày phê duyệt.
4. Chi tiết liên quan kết cấu, PCCC, điện, chống thấm và an toàn phải có chuyên gia phụ trách xác nhận.
5. Dữ liệu khách hàng và dự án chỉ đưa vào công cụ AI khi được phép và đã loại bỏ thông tin nhạy cảm.

---

**Maintained by:** [Tri Truong Architecture](https://github.com/tritruongarch)  
**Positioning:** Concept with clarity. Detail with evidence. Drawings with accountability.
