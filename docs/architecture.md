# Content OS — Foundation Architecture

Status: APPROVED — Phase 00, 2026-12-17. Đây là specification nền tảng, không xác nhận runtime hoặc Skills chi tiết đã được xây dựng.

## 1. Mục tiêu
Giúp Creator nhận sản phẩm sát ý ngay lần đầu: đúng văn phong, từ ngữ, gu thẩm mỹ, ý đồ và chiến lược kênh. Giảm số lần sửa và lỗi lặp lại; duy trì sáng tạo và tính xác thực. Hệ thống phục vụ nhiều dự án, vận hành qua Agent đọc tài liệu ngay cả khi chưa có app.

## 2. Boundaries
| Layer | Ownership | Examples |
|---|---|---|
| Core | Cơ chế, giới hạn và hợp đồng toàn hệ thống | Harness, roles, context/routing, loops, evaluation, governance |
| Shared | Năng lực và kiến thức tái sử dụng | Skills, domain knowledge, templates, tool guidance |
| Projects | Đặc điểm, tài sản, nghiên cứu, chiến lược và feedback riêng | Project, brand, channel, golden examples, content bank, custom skills |
| Apps (optional) | Giao diện sử dụng các lớp trên | Workspace, studio, calendar, analytics |

Dependency: project sử dụng Core và Shared; Shared không phụ thuộc dữ liệu project; Core không phụ thuộc dự án. Không copy skill chung sang project; dùng reference và bổ sung context. Không đưa tên, giọng văn hay tài sản brand vào skill chung. Cross-project reuse phải có quyền và phạm vi rõ ràng.

## 3. Scope and context
System → Project → Brand → Channel → Current Task. Shared là thư viện được chọn theo nhu cầu, không phải lớp preference ghi đè. Project có thể chứa nhiều brand; brand có nhiều channel. Một task xác định project/brand/channel khi liên quan. Với nhiệm vụ không phụ thuộc brand, chỉ nạp context chung; không tự suy đoán scope nếu việc đó gây rủi ro đáng kể.

Progressive disclosure: bootstrap nhỏ → project/brand/channel profile → relevant skills, knowledge, rules, examples → task evidence/asset references. Không nạp toàn bộ kho. Canonical authority: một tài liệu chính cho mỗi quy chuẩn, tài liệu khác liên kết; explicit task có thể thay đổi preference trong scope, không override hard constraints. Xung đột hoặc thiếu context quan trọng: hỏi đúng điểm hoặc báo giả định; không trộn dự án.

## 4. Operating architecture
- Harness: môi trường làm việc, context loading, task contract, tool selection, rights, resources và persistent knowledge.
- Skills: phương pháp chuyên môn tái sử dụng; Role Profile là trách nhiệm, không phải số lượng agents.
- Execution Loop: hiểu yêu cầu → tạo sản phẩm → review theo tiêu chí → refine → deliver; có giới hạn theo nhiệm vụ và điều kiện dừng success/budget/stall. Không claim pass nếu gate chưa đạt.
- Graph: routing theo intent; chain cho phụ thuộc, fan-out/join cho công việc độc lập, cycle cho review/refinement. Single agent trước, multi-agent khi thực sự hữu ích và được hỗ trợ. Chưa yêu cầu graph runtime.
- Learning Loop: phản hồi → phân tích nguyên nhân → candidate lesson → xác định scope → cập nhật tri thức khi đủ căn cứ và quyền → kiểm tra lại. Không đồng nhất sửa sản phẩm hiện tại với cải tiến dài hạn.

Task contract là dữ liệu nội bộ tối giản: scope, intent/objective, output, angle/format, constraints, inputs, acceptance. Không bắt Creator điền form nếu có thể suy ra. Review chọn deterministic/constraint/reference/independent/expert tùy rủi ro; rubric chủ quan cần calibration bằng feedback thật. Safety/accuracy/rights là gates, không bù bằng điểm sáng tạo. Không mặc định mọi bài phải trải qua cùng một graph hoặc số vòng.

## 5. Learning scope
Task-local feedback chỉ sửa task. Channel/brand/project preferences được ghi đúng scope. Kinh nghiệm có khả năng tái sử dụng có thể đề xuất promotion lên Shared; thay đổi cơ chế có thể đề xuất lên Core. Không promote tự động dựa trên một phản hồi. Ghi nguồn, trước/sau, lý do, phạm vi, trạng thái và xác nhận cần thiết. Loại bỏ dữ liệu riêng khi tổng quát hóa; không chia sẻ assets hay thông tin nhạy cảm giữa projects.

## 6. Repository layout
- [Core](../core/README.md): harness/, roles/, workflows/, evaluation/, learning/, rules/ khi có nội dung.
- [Shared](../shared/README.md): skills/ (research, ideation, copywriting, visual, video, strategy, review, analytics), knowledge/ (domain/platform), templates/, tools/.
- [Projects](../projects/README.md): mỗi project có project.md, brands/<brand>/, strategy/, knowledge/, research/, content/, assets/, feedback/, skills/ nếu cần.
- Brand: brand.md, audience.md, editorial.md (voice/tone/vocabulary/style), visual.md, channels/, references/ khi có nội dung; split only when useful. Knowledge records follow [Knowledge Standard](../core/rules/knowledge-standard.md).
- docs/: architecture, roadmap, decisions; audit riêng ở project.
- apps/: chỉ tạo khi app được chốt.
Tạo thư mục khi có tài liệu thực; không tạo scaffold rỗng. Folder không phải ACL: public-safe Git only, dữ liệu restricted ở môi trường kiểm soát truy cập.

## 7. Extension and validation
Khởi tạo project → brand onboarding → chọn shared capabilities → bổ sung domain/project knowledge → calibration → operation. Không xây lại Core/Shared. Sau Phase 03, thử project thứ hai khác lĩnh vực (có thể dùng dữ liệu giả lập public-safe) để kiểm chứng isolation và reuse; không cần sửa Core chỉ để hard-code brand mới. Chỉ số đánh giá: first-draft acceptance, revision count, creator editing time, repeated errors, brand consistency, research reliability, visual fidelity, time to deliver và kết quả sau đăng theo mục tiêu. Chưa có baseline đo lường; không đặt mục tiêu số tùy tiện.

## 8. Design principles
Canonical principles: [Core](../core/README.md). Roadmap hiện hành: [6 Phase](roadmap.md). Chi tiết schema, tool adapters, skills, role contracts, rubrics, escalation và app design sẽ được xây ở các phase phù hợp; không được xem là đã nghiệm thu.
