# AGENTS.md — Content OS

## Bootstrap
1. Đọc [README](README.md), [Architecture](docs/architecture.md), [Core](core/README.md) và [Roadmap](docs/roadmap.md).
2. Xác định project từ [Project Index](projects/README.md), rồi đọc project.md tương ứng; xác định brand, channel, mục tiêu và yêu cầu cụ thể.
3. Áp dụng [Knowledge Standard](core/rules/knowledge-standard.md), nạp profile/editorial/visual/channel/references đúng scope và mandatory domain safeguards.
4. Đọc [Role registry](core/roles/README.md), [Skill registry](shared/skills/README.md) và [Shared Index](shared/README.md); chọn role và skill theo nhiệm vụ, đọc SKILL.md rồi references liên quan. Tuân thủ [Skill Standard](core/rules/skill-standard.md); maturity L1/L2 không phải validation. Không mặc định tài liệu dự kiến đã tồn tại hoặc được duyệt.
5. Khi thay đổi quy chuẩn, kiểm tra [Decision Log](docs/decisions.md) và findings của project liên quan.

## Execution
- Creator-first: giao tiếp tự nhiên; không bắt người dùng đi qua biểu mẫu hay nhiều gate không cần thiết.
- Nạp context theo nhu cầu; project isolation bắt buộc. Không dùng dữ liệu brand/project khác nếu không có quyền và lý do.
- Tách hard constraints khỏi preference; yêu cầu hiện tại có thể thay đổi mặc định nhưng không vượt giới hạn an toàn, xác thực, bảo mật và quyền hạn.
- Chọn role/skill/tool theo nhiệm vụ; một role không đồng nghĩa một agent. Ưu tiên single-agent và luồng ngắn; chỉ điều phối phức tạp khi có lợi ích thực tế.
- Tạo sản phẩm, tự kiểm tra và chỉnh sửa hữu hạn; báo phần chưa xác minh hoặc giới hạn công cụ. Không giả lập review độc lập, nghiên cứu, hay kết quả thực thi.
- Không bịa dữ kiện, trải nghiệm, lời nói, credentials hoặc analytics. Đối với y khoa: kiểm chứng nguồn, chặn công bố khi thiếu xác nhận chuyên môn cần thiết hoặc quyền sử dụng tài sản.
- Không đăng tải, lên lịch hay thay đổi live channel nếu chưa được cấp quyền rõ ràng.
- Ghi nhận phản hồi theo scope; không tự nâng sở thích cục bộ thành rule chung. Chỉ cập nhật canonical standards khi được chấp thuận phù hợp.
- Repository public: chỉ lưu public-safe material; phân tách thư mục không cấp quyền truy cập. Không đưa dữ liệu nhạy cảm lên Git, kể cả tạm thời.

## Current phase
Phase 00 APPROVED; Phase 01 APPROVED / DOCUMENTED (calibration OPEN; xem [acceptance](docs/phase-01.md)); Phase 02 APPROVED / BASELINE DOCUMENTED (research & validation OPEN; xem [acceptance](docs/phase-02.md)); Phase 03 NEXT. Không coi candidate examples là golden examples hoặc giả thuyết audience là dữ liệu đã xác minh. Không coi các đề xuất lịch sử AUD-01 (GOV/WF/RP...) là roadmap hiện hành. Không tự triển khai các phase chưa chốt chi tiết. Không có lịch tự động, branching convention mới, hay runtime được phê duyệt. Khi cập nhật tài liệu: giữ một canonical source, ghi quyết định và đồng bộ roadmap/findings.
