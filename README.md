# TMS - Hệ thống Quản lý Đào tạo (ICTU)

## Thông tin dự án
- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian:** 12 tháng
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)

## Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu
- **NEED** → Milestone
- **FEAT** → Label `feature` + Epic issue
- **UC** → Issue với label `use-case`
- **SUPL** → Issue với label `non-functional`

### Trạng thái yêu cầu
| Cột Projects | Ý nghĩa |
|---|---|
| Backlog | Chưa ưu tiên |
| In Analysis | BA đang phân tích |
| Specified | Đã có acceptance criteria |
| In Development | Developer đang code |
| In Review | QA đang kiểm thử |
| Done | Đã hoàn thành |

## Traceability
- Mỗi UC issue liên kết với FEAT và NEED tương ứng.
- Mỗi Pull Request phải mention ít nhất một issue.
- Hoàn thiện tài liệu quản lý yêu cầu TMS.
