# HW06 – API Testing on EShop

**Mã số sinh viên:** 23127211.
**Họ và tên:** Nguyễn Lê Hồ Anh Khoa.
**Mã bài tập:** HW06-API.
**Ngày nộp:** 2026-08-23.

---

## Test Summary Report

**Tổng quan:** 3 API (Pool A/B/C) · 136 test case (125 AI-generated + 11 HUMAN-added) · 155 request thực thi qua Postman + Newman · 146/215 assertion pass · 14 bug tìm được.

### Chi tiết theo API

| Pool | API                                   | TC Generated (AI) | TC Added (Human) | TC Total | Requests | Assertions |   Pass    |   Fail   |                Bugs Found                 |
| :--: | :------------------------------------ | :---------------: | :--------------: | :------: | :------: | :--------: | :-------: | :------: | :---------------------------------------: |
|  A   | `POST /api/register` (FR-01)          |        47         |        3         |    50    |    53    |     73     |    47     |    26    |                     5                     |
|  B   | `POST/GET /api/cart` (FR-07)          |        43         |        4         |    47    |    54    |     86     |    53     |    33    | 4 (+1 loại, xem `main-report.md` mục 3.4) |
|  C   | `GET/DELETE /api/admin/users` (FR-19) |        35         |        4         |    39    |    42    |     61     |    48     |    13    |                     5                     |
|  —   | Setup + Teardown                      |         —         |        —         |    —     |    6     |     6      |     6     |    0     |                     —                     |
|  —   | **Tổng cộng**                         |      **125**      |      **11**      | **136**  | **155**  | **215** ¹  | **146** ¹ | **69** ¹ |                  **14**                   |

¹ Lấy trực tiếp từ `newman-report.json` (`run.stats`), số liệu chính thức dùng xuyên suốt báo cáo và bằng chứng nộp bài. **Không sửa test để pass** — 69 fail là bug thật trong SUT, có bug report + GitHub Issue kèm theo, không phải lỗi test.

### Bug theo mức độ nghiêm trọng (Severity)

| Severity  | Register | Cart  | Admin Users | Total  |
| :-------- | :------: | :---: | :---------: | :----: |
| Critical  |    1     |   0   |      2      |   3    |
| Major     |    1     |   4   |      2      |   7    |
| Minor     |    3     |   0   |      1      |   4    |
| **Total** |  **5**   | **4** |    **5**    | **14** |

_Chi tiết từng test case và bug — xem `./tests/test-cases/`, `./tests/bug-reports/`, và phân tích đầy đủ trong `main-report.md`._

---

## Bảng tự đánh giá điểm

| No. | Criteria                                                                                 |  Grade  | Self-Assessed Grade |
| :-: | ---------------------------------------------------------------------------------------- | :-----: | :-----------------: |
|  1  | API 1 — `POST /api/register` (full pipeline: generate + audit + extend + execute + bugs) |   30    |         30          |
|  2  | API 2 — `POST/GET /api/cart` (same criteria)                                             |   30    |         30          |
|  3  | API 3 — `GET/DELETE /api/admin/users` (same criteria)                                    |   30    |         30          |
|  4  | Agent Skills (AI-driven test generator)                                                  |   10    |         10          |
|     | **Total**                                                                                | **100** |       **100**       |

---

## Agent Skills

6 Agent Skill tại `.agents/skills/`, mỗi skill phụ trách đúng 1 bước của pipeline mục 6 đề bài, skill sau nhận output đã qua người dùng duyệt của skill trước làm input:

|  #  | Agent Skill              | Vai trò trong pipeline                           | Mô tả ngắn                                                                                                                                                                                                                                        |
| :-: | ------------------------ | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|  1  | `api-test-generator`     | **Generate**                                     | Sinh bộ test case API (≥35/endpoint) từ `api_specification.md` theo 5 bước có kiểm soát: Functional (happy-path) → Domain Partition → State Transition → Security (SEC-01..SEC-07) → Schema — không sinh ào một lượt, tránh trùng lặp/bỏ sót.     |
|  2  | `api-testcase-auditor`   | **Audit + Extend**                               | Rà soát bộ test case AI sinh, gán nhãn **VALID/INVALID/INCOMPLETE** kèm lý do, sửa case sai, bổ sung ≥5 case AI bỏ sót (ưu tiên security, state transition, IDOR, race condition) kèm phân tích nguyên nhân bỏ sót.                               |
|  3  | `postman-newman-builder` | **Execute**                                      | Chuyển bộ test case đã audit thành Postman collection chạy được — sinh `pm.test`, pre-request script gắn header `X-Student-Id`, environment, chuỗi request E2E — rồi chạy Newman, xuất HTML/JSON report và liệt kê Postman features đã dùng.      |
|  4  | `bug-reporting`          | **Report bugs**                                  | Chuẩn hoá 1 defect quan sát được từ test case fail thật thành bug report đúng format `.github/ISSUE_TEMPLATE/bug_report.md`, lưu tại `tests/bug-reports/`, kèm nhắc cập nhật cột Bug Issue trong traceability matrix sau khi issue thật được tạo. |
|  5  | `ai-audit-logger`        | Chạy kèm mọi bước trên (không phải 1 bước riêng) | Tự động ghi log tuân thủ chính sách dùng AI — sau mỗi lần gọi 1 trong 5 skill trên, copy nguyên văn (không tóm tắt) prompt + output vào `ai-audit-report.md`, phục vụ mục 9 (AI Audit Report bắt buộc).                                           |

Video demo về agent skills: [Link](https://youtu.be/I_QnJaM-h_E)

---

## Cấu trúc tài liệu nộp bài

| File / Thư mục                                | Nội dung                                                                                                                                     |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `main-report.md`                              | Báo cáo chính — pipeline Generate/Audit/Extend/Execute/Report bugs cho cả 3 API, Postman features, CI/CD, Agent Skill (diagram + pseudocode) |
| `Appendix_A/ai-audit-report.md`               | AI Audit Report (mục 9, bắt buộc) — log nguyên văn từng lần gọi AI                                                                           |
| `Appendix_A/ai-critique.md`                   | AI Critique 200–300 từ (mục 10, bắt buộc)                                                                                                    |
| `pipeline.drawio` / `pipeline.png`            | Diagram pipeline                                                                                                                             |
| `video-script.md`                             | Kịch bản video giới thiệu 6 Agent Skill (chỉ giới thiệu, không demo)                                                                         |
| `evidences-cicd/`                             | Screenshot CI/CD (Run A/B, Actions list)                                                                                                     |
| `./git-commit-log.txt`                        | Git commit log (mục 12)                                                                                                                      |
| `./tests/test-cases/`                         | 3 file `TC_*.csv`/`.md` — bộ test case đã audit                                                                                              |
| `./tests/postman/`                            | Collection, environment, report Newman                                                                                                       |
| `./tests/bug-reports/`                        | 14 bug report chính thức (+ 1 bug loại khỏi count, có ghi chú riêng)                                                                         |
| `./tests/test-summary/traceability-matrix.md` | Ma trận truy vết Requirement ↔ Test Case ↔ Bug Issue                                                                                         |
