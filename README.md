# Content CR — Content Operating System

Hệ thống hỗ trợ Content Creator đa dự án: nghiên cứu, phát triển ý tưởng, viết bài, thiết kế, video và xây dựng kênh. Mục tiêu là giảm công sức chỉnh sửa, giữ bản sắc và nâng cao chất lượng, không phải mô phỏng quy trình coding.

**Multi-project · Skill-first · Harness-driven · Feedback-driven.** Hoạt động độc lập với ứng dụng; app là lớp hỗ trợ tùy nhu cầu.

## Bắt đầu
- [AGENTS.md](AGENTS.md): entrypoint cho Agent.
- [Kiến trúc nền tảng](docs/architecture.md): Core, Shared, Projects và Harness–Loop–Graph.
- [Roadmap 6 Phase](docs/roadmap.md): trạng thái và bước tiếp theo.
- [Decision Log](docs/decisions.md): quyết định đã chốt.
- [Core](core/README.md): nguyên tắc và cơ chế chung.
- [Shared](shared/README.md): thư viện tái sử dụng.
- [Projects](projects/README.md): chọn đúng dự án trước khi thực hiện.

## Hiện trạng
Phase 00 — Foundation & Architecture: APPROVED; tài liệu nền tảng đã triển khai.
Phase 01 — Project & Brand Knowledge: APPROVED / DOCUMENTED; [calibration open](docs/phase-01.md).
Phase 02 — Roles & Skill Library: APPROVED / BASELINE DOCUMENTED — [research & validation open](docs/phase-02.md).
Phase 03 — [Content Engine & Calibration](docs/phase-03.md): APPROVED / DOCUMENTED — calibration OPEN.
Phase 04 — [Channel Growth & Operations](docs/phase-04.md): APPROVED / DOCUMENTED — live research & operations OPEN.
Phase 05 — [Application & Automation](docs/phase-05.md): APPROVED DIRECTION / OPTIONAL / DEFERRED.
Dự án đầu tiên: [Hoàng Cầu](projects/hoang-cau/project.md), gồm hai brand. AUD-01 được bảo toàn trong phạm vi dự án. Knowledge, [Role Profiles](core/roles/README.md) và [Skill Library](shared/skills/README.md) baseline đã có; [Document-driven Engine](core/workflows/README.md) đã có; thực nghiệm, nghiên cứu sâu và vận hành thực tế tiếp tục cải thiện. Không cần ứng dụng để bắt đầu.

## Bảo mật
Repository hiện public. Chỉ lưu tài liệu được phép công khai. Không lưu hồ sơ bệnh nhân, ảnh/video chưa được phép, dữ liệu cá nhân, credentials, chiến lược nhạy cảm hoặc raw analytics. Thư mục project là phân tách logic, không phải ACL. Dữ liệu riêng cần kho kiểm soát truy cập; chưa chọn công cụ lưu trữ. Không đăng tải hoặc tự động hóa bên ngoài nếu chưa được cấp quyền.
