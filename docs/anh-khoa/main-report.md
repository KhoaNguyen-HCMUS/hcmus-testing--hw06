# HW06 – API Testing on EShop

**Mã số sinh viên:** 23127211.
**Họ và tên:** Nguyễn Lê Hồ Anh Khoa.
**Mã bài tập:** HW06-API.
**Ngày nộp:** 2026-08-23.
**Điểm tự đánh giá:** 100.

---

## Tổng quan

| Mục                          | Nội dung                                                                                                                                   |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Repository                   | https://github.com/yuran1811/hcmus-sw-testing--eshop-sut (branch `hw06/23127211`)                                                          |
| SUT                          | EShop — Node.js + Express + SQLite (`backend/`)                                                                                            |
| 3 API đã chọn                | **Pool A** — `POST /api/register` (FR-01) · **Pool B** — `POST/GET /api/cart` (FR-07) · **Pool C** — `GET/DELETE /api/admin/users` (FR-19) |
| Tổng test case               | **136** (125 AI + 11 HUMAN), đều ≥ 35/API theo yêu cầu mục 6.1                                                                             |
| Tool thực thi                | Postman collection + Newman CLI, header `X-Student-Id: 23127211` gắn qua pre-request script cấp collection                                 |
| Lần chạy chính thức gần nhất | 155 request, 215 assertion, **146 pass / 69 fail** (không sửa test để pass — 69 fail là bug thật, không phải lỗi test)                     |
| Bug tìm được (chính thức)    | **14** — đều có test case + Newman evidence + GitHub Issue thật                                                                            |
| CI/CD                        | GitHub Actions (`.github/workflows/api-tests.yml`) — 1 run all-pass, 1 run 1-fail có chủ đích                                              |

---

## 1. Phương pháp tiếp cận (AI-First Pipeline theo mục 6 đề bài)

Với mỗi API, AI **không** nhận một prompt hộp đen kiểu "hãy sinh test case cho API X". Quy trình thực tế đi qua 6 Agent Skill riêng biệt tại `.agents/skills/`, mỗi skill nhận đúng output đã qua người dùng duyệt của bước trước làm input (log nguyên văn từng bước nằm tại `ai-audit-report.md`):

1. **`api-test-generator`** — Generate. Nhận `api_specification.md` + endpoint mục tiêu, đi qua 5 bước có kiểm soát (Functional/happy-path → Domain Partition → State Transition → Security SEC-01..SEC-07 → Schema), không sinh ào một lượt — tránh trùng lặp và bỏ sót state/security như đề bài cảnh báo.
2. **`api-testcase-auditor`** — Audit + Extend. Gán nhãn **VALID / INVALID / INCOMPLETE** kèm lý do cho từng case AI sinh, sửa case sai, và bổ sung case AI bỏ sót (Extend, ≥5 case/API).
3. **`postman-newman-builder`** — Execute. Biến toàn bộ case đã audit thành 1 Postman collection thật, sinh `pm.test`, pre-request script gắn `X-Student-Id`, chạy Newman, xuất report HTML/JSON.
4. **`bug-reporting`** — Report bugs. Từ mỗi assertion fail thật (không phải từ curl thủ công), viết bug report chuẩn `.github/ISSUE_TEMPLATE/bug_report.md`, sau đó đẩy thật lên GitHub Issues qua `gh` CLI.
5. **`ai-audit-logger`** — chạy kèm mọi bước trên, không phải 1 bước riêng — ghi nguyên văn prompt + output vào `ai-audit-report.md` ngay sau mỗi lần gọi skill chính, phục vụ mục 9 (AI Audit Report bắt buộc).

**Nguyên tắc bắt buộc xuyên suốt (mục 6.4):** bug chỉ được công nhận nếu **phát hiện qua test case chạy thật bằng Postman + Newman** — không được tự `curl` rồi kết luận bug. Trong dự án, có 1 lần vi phạm nguyên tắc này (dùng curl thủ công để tìm bug) đã bị phát hiện và toàn bộ bug report liên quan phải viết lại theo đúng quy trình — xem chi tiết ở `ai-critique.md`.

---

## 2. API 1 — `POST /api/register` (Pool A, FR-01)

### 2.1 Generate (AI)

- **Tổng test case:** 50 (47 AI-generated + 3 HUMAN, xem mục Extend).
- **Phân bố theo Category:** DP 26 · SEC 9 · ST 7 · SCH 5 · FN 3.
- **Coverage theo yêu cầu mục 6.1:** domain partition trên `Họ Tên`/`Email`/`Mật khẩu`/`Xác nhận mật khẩu`; security SEC-01 (hash mật khẩu), SEC-04/05 (SQLi, wildcard CORS); schema response khớp `api_specification.md`.
- File: `tests/test-cases/TC_REGISTER.csv` / `.md`.

### 2.2 Audit (Human Review)

| AuditLabel            | Số case | Ghi chú                                                                                                                                                               |
| --------------------- | :-----: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| VALID                 |   17    | Case đúng ngay, giữ nguyên                                                                                                                                            |
| INCOMPLETE            |   28    | Đa số do `ExpectedResponse` chưa assert được cụ thể bằng máy (mô tả cảm tính) — phải bổ sung assert nội dung message, hoặc case phụ thuộc giả định spec chưa xác nhận |
| INVALID               |    3    | Case sai lớp tương đương / trùng case khác / sai kỳ vọng status                                                                                                       |
| (không audit — HUMAN) |    2    | Case Extend gốc, không qua vòng audit AI                                                                                                                              |

Ví dụ lỗi INCOMPLETE điển hình bị bắt: 1 case tự nhận **"AI hay bỏ sót: kiểm tra bcrypt 72-byte truncation"**; 1 mâu thuẫn tài liệu được phát hiện — `api_specification.md` body mẫu **không có** `confirmPassword` nhưng `README`/FR-01 lại yêu cầu, phải audit thủ công quyết định hướng đúng.

### 2.3 Extend (Human, ≥5 case AI bỏ sót)

| TC ID                   | Nội dung                                                                      | Vì sao AI bỏ sót                                                                                                                                                                                                            |
| ----------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TC-A-REGISTER-ST-006`  | 2 request đăng ký đồng thời 2 email khác nhau không được lẫn/trùng id tự sinh | AI generate theo prompt tuần tự từng field, không tự đặt câu hỏi "điều gì xảy ra khi 2 request chạm cùng lúc" nếu không có state machine tường minh trong spec                                                              |
| `TC-A-REGISTER-ST-007`  | Đăng ký lại bằng email của user **đã bị admin xoá** trước đó                  | Đòi hỏi kiến thức chéo API (liên kết với API 3 — admin xoá user) mà AI chỉ đọc đúng 1 endpoint tại một thời điểm không tự suy ra                                                                                            |
| `TC-A-REGISTER-SEC-009` | Response không lộ `X-Powered-By`, không mở CORS wildcard `*`                  | Phát hiện qua đọc code (`app.use(cors())` không cấu hình option) — AI chỉ audit theo `api_specification.md`, không tự đọc `backend/server.js`, nên bỏ sót toàn bộ lớp security header/CORS không được đặc tả nêu tường minh |

### 2.4 Execute + Report bugs

- Chạy trong `API1 - POST /api/register (Pool A, FR-01)`: **53 request, 73 assertion, 26 fail**.
- **5 bug chính thức**, đều có GitHub Issue thật:

| Bug ID           | Tiêu đề                                                            | Severity/Priority | Found by TC                          |                                    Issue                                    |
| ---------------- | ------------------------------------------------------------------ | :---------------: | ------------------------------------ | :-------------------------------------------------------------------------: |
| BUG-REGISTER-001 | Hầu như không validate input (rỗng, sai định dạng, trùng email...) |     Major/P1      | DP-001..021, SEC-001/006, ST-002/003 | [#325](https://github.com/yuran1811/hcmus-sw-testing--eshop-sut/issues/325) |
| BUG-REGISTER-002 | Mật khẩu lưu và trả về dạng **plaintext**, không hash              |    Critical/P0    | —                                    | [#326](https://github.com/yuran1811/hcmus-sw-testing--eshop-sut/issues/326) |
| BUG-REGISTER-003 | 500 khi `Content-Type: text/plain` kèm JSON body                   |     Minor/P2      | —                                    | [#327](https://github.com/yuran1811/hcmus-sw-testing--eshop-sut/issues/327) |
| BUG-REGISTER-004 | Response 500 lộ stack trace + đường dẫn tuyệt đối server           |     Minor/P2      | SEC-008                              | [#328](https://github.com/yuran1811/hcmus-sw-testing--eshop-sut/issues/328) |
| BUG-REGISTER-005 | Lộ `X-Powered-By`, CORS wildcard `*` trên mọi endpoint kể cả admin |     Minor/P2      | SEC-009                              | [#329](https://github.com/yuran1811/hcmus-sw-testing--eshop-sut/issues/329) |

Chi tiết đầy đủ: `tests/bug-reports/register/`.

### 2.5 Data-driven demo (Collection Runner + data file CSV)

Flag `-d` khiến Newman lặp lại **toàn bộ** collection theo từng dòng CSV, không phải chỉ 1 request trong đó. Nếu chạy `-d` trực tiếp lên collection audit 155-request, cả 155 request sẽ bị nhân theo số dòng CSV (155 × 7 ≈ 1085 lần thực thi), phá vỡ toàn bộ số liệu 155/215/146/69 đã dùng xuyên suốt báo cáo này. Giải pháp: dựng 1 collection nhỏ, riêng biệt, chỉ chứa đúng 1 request data-driven.

- **Case gom nhóm:** 7 case domain-partition mật khẩu **đã có sẵn, đã audit** trong `tests/test-cases/TC_REGISTER.csv` — `TC-A-REGISTER-DP-015`→`021` (biên độ dài 8 ký tự, thiếu chữ hoa/thường/số/ký tự đặc biệt, chuỗi toàn khoảng trắng).
- **Data file:** `tests/postman/data/register-password-dp.csv` (cột `tcId,password,expectedStatus,note`), giá trị lấy nguyên từ `RequestBody`/`ExpectedStatus` đã audit — không bịa dữ liệu mới.
- **Collection:** `tests/postman/collections/register-password-dp.postman_collection.json` — 1 request `POST /api/register`, body đọc `{{password}}` từ `pm.iterationData`, cùng pre-request script gắn `X-Student-Id` như collection chính (mục 11 đề bài).

```bash
newman run tests/postman/collections/register-password-dp.postman_collection.json \
  -e tests/postman/envs/local.postman_environment.json \
  -d tests/postman/data/register-password-dp.csv \
  --reporters cli,htmlextra,json \
  --reporter-htmlextra-export tests/postman/reports/register-password-dp-report.html \
  --reporter-json-export tests/postman/reports/register-password-dp-report.json \
  --timeout-request 10000 --verbose
```

**Kết quả chạy thật:**

|            |                                                                                 |
| ---------- | ------------------------------------------------------------------------------- |
| Iterations | **7/7** (đúng 7 dòng CSV → 7 iteration, xem mục "Iterations" trong report HTML) |
| Requests   | 7                                                                               |
| Assertions | 7, **6 fail**                                                                   |
| Report     | `tests/postman/reports/register-password-dp-report.html`, `.json`               |

| Iteration | TC ID                                       | Kỳ vọng | Thực tế | Kết quả |
| :-------: | ------------------------------------------- | :-----: | :-----: | :------ |
|     1     | TC-A-REGISTER-DP-015 (dưới 8 ký tự)         |   400   |   200   | ❌ fail |
|     2     | TC-A-REGISTER-DP-016 (đúng biên 8 ký tự)    |   200   |   200   | ✅ pass |
|     3     | TC-A-REGISTER-DP-017 (thiếu chữ hoa)        |   400   |   200   | ❌ fail |
|     4     | TC-A-REGISTER-DP-018 (thiếu chữ thường)     |   400   |   200   | ❌ fail |
|     5     | TC-A-REGISTER-DP-019 (thiếu chữ số)         |   400   |   200   | ❌ fail |
|     6     | TC-A-REGISTER-DP-020 (thiếu ký tự đặc biệt) |   400   |   200   | ❌ fail |
|     7     | TC-A-REGISTER-DP-021 (toàn khoảng trắng)    |   400   |   200   | ❌ fail |

6/7 fail cùng gốc với `BUG-REGISTER-001` (mục 2.4 — register hầu như không validate độ phức tạp mật khẩu), case pass duy nhất (`DP-016`) đúng bản chất là baseline hợp lệ chạm biên dưới. **Không phải bug mới, không tạo GitHub Issue riêng** — `TC-A-REGISTER-DP-015..021` đã nằm sẵn trong "Found by TC" của `BUG-REGISTER-001`. Chi tiết đầy đủ + bảng feature: `tests/postman/README.md` mục "Data-driven demo".

---

## 3. API 2 — `POST/GET /api/cart` (Pool B, FR-07)

### 3.1 Generate (AI)

- **Tổng test case:** 47 (43 AI-generated + 4 HUMAN).
- **Phân bố theo Category:** DP 23 · SEC 9 · ST 6 · SCH 5 · FN 4.
- File: `tests/test-cases/TC_CART.csv` / `.md`.

### 3.2 Audit (Human Review)

| AuditLabel            | Số case | Ghi chú                                                                                                                                                                                                                           |
| --------------------- | :-----: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| VALID                 |   34    | Đa số case DP/FN đúng ngay                                                                                                                                                                                                        |
| INCOMPLETE            |   11    | Nhiều nhất là hedge mơ hồ ("400 hoặc 404"), phụ thuộc schema response của `POST /api/cart` chưa được `api_specification.md` mô tả rõ (SCH-001), và 1 case race-condition tự nhận **không chạy được bằng Newman tuần tự mặc định** |
| (không audit — HUMAN) |    2    | Case Extend gốc                                                                                                                                                                                                                   |

Case đáng chú ý nhất trong audit: case bảo mật "giá giả mạo (price tampering)" tự ghi trong AuditReason là **"case bảo mật QUAN TRỌNG NHẤT của cả bộ"** nhưng ban đầu không tự assert được vì thiếu schema response đã chốt — audit phải ưu tiên xử lý case này trước khi đưa vào Newman chính thức.

### 3.3 Extend (Human, ≥5 case AI bỏ sót)

| TC ID               | Nội dung                                                                                        | Vì sao AI bỏ sót                                                                                                                                                                                                                                                     |
| ------------------- | ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TC-B-CART-ST-006`  | Sản phẩm đã có trong giỏ bị admin xoá khỏi hệ thống SAU KHI thêm — giỏ cũ không được lỗi 500    | Đòi hỏi liên kết trạng thái xuyên 2 API (Cart + Admin/Product) mà AI chỉ nhìn 1 endpoint tại một thời điểm                                                                                                                                                           |
| `TC-B-CART-DP-023`  | `price` gửi dạng chuỗi phân cách hàng nghìn kiểu Việt Nam (`"100.000"`) phải bị từ chối rõ ràng | AI generate domain partition theo kiểu dữ liệu chuẩn quốc tế (number/string thường), không tự nghĩ tới lỗi parse đặc thù locale VN                                                                                                                                   |
| `TC-B-CART-SEC-009` | Không lộ `X-Powered-By`, không mở CORS wildcard                                                 | Cùng nguyên nhân với REGISTER-SEC-009 — chỉ lộ ra khi đọc code, không phải đọc spec                                                                                                                                                                                  |
| `TC-B-CART-FN-004`  | Có API xoá 1 sản phẩm khỏi giỏ (`DELETE /api/cart/:id`)                                         | Phát hiện qua đọc code: `server.js` chỉ có `GET`/`POST /api/cart`, hoàn toàn không có route DELETE/PUT — đây là **thiếu chức năng (FR-07 gap)**, không phải input sai, nên nằm ngoài phạm vi tự nhiên của kỹ thuật domain-partition/state-transition mà AI được giao |

### 3.4 Execute + Report bugs

- Chạy trong `API2 - POST /api/cart (Pool B, FR-07)`: **54 request, 86 assertion, 33 fail**.
- **4 bug chính thức** (1 bug thứ 5 — `BUG-CART-004` — bị loại khỏi danh sách chính thức, xem ghi chú bên dưới):

| Bug ID       | Tiêu đề                                                                        | Severity/Priority | Found by TC          |                                    Issue                                    |
| ------------ | ------------------------------------------------------------------------------ | :---------------: | -------------------- | :-------------------------------------------------------------------------: |
| BUG-CART-001 | Hầu như không validate input, chấp nhận giá client gửi không đối chiếu DB      |     Major/P1      | DP-002..023, SEC-005 | [#321](https://github.com/yuran1811/hcmus-sw-testing--eshop-sut/issues/321) |
| BUG-CART-002 | Thêm cùng sản phẩm KHÔNG cộng dồn số lượng — luôn tạo dòng mới (vi phạm FR-07) |     Major/P1      | ST-002               | [#322](https://github.com/yuran1811/hcmus-sw-testing--eshop-sut/issues/322) |
| BUG-CART-003 | Giá không đối chiếu DB — server tin hoàn toàn giá client gửi                   |     Major/P1      | DP-012               | [#323](https://github.com/yuran1811/hcmus-sw-testing--eshop-sut/issues/323) |
| BUG-CART-005 | Không có API nào để xoá/cập nhật số lượng sản phẩm trong giỏ                   |     Major/P2      | FN-004               | [#324](https://github.com/yuran1811/hcmus-sw-testing--eshop-sut/issues/324) |

**Ghi chú minh bạch — `BUG-CART-004`** (giỏ hàng lưu in-memory, mất khi restart server): đây là quan sát **có thật** từ đọc code (`userCarts = {}` không ghi xuống DB), nhưng **không xác nhận được qua 1 lần chạy Newman tự động** (đòi hỏi restart backend giữa chừng, ngoài khả năng của 1 collection run tuần tự). Được giữ lại trong `tests/bug-reports/cart/BUG-CART-004.md` như tài liệu tham khảo, có banner cảnh báo rõ, nhưng **không** tính vào 14 bug chính thức và **không** tạo GitHub Issue cho case này — vì gắn nhãn `found-by:test-case` cho một bug không qua test case sẽ sai với chính nguyên tắc mục 6.4.

---

## 4. API 3 — `GET/DELETE /api/admin/users` (Pool C, FR-19)

### 4.1 Generate (AI)

- **Tổng test case:** 39 (35 AI-generated + 4 HUMAN).
- **Phân bố theo Category:** SEC 12 · DP 11 · ST 7 · SCH 6 · FN 3 — API duy nhất mà **security là category nhiều nhất**, hợp lý vì đây là endpoint admin nhạy cảm nhất (RBAC, IDOR, token giả mạo).
- File: `tests/test-cases/TC_ADMIN_USERS.csv` / `.md`.

### 4.2 Audit (Human Review)

| AuditLabel            | Số case | Ghi chú                                                                                              |
| --------------------- | :-----: | ---------------------------------------------------------------------------------------------------- |
| VALID                 |   33    | —                                                                                                    |
| INCOMPLETE            |    3    | Case liên quan mã lỗi HTTP mơ hồ (404 vs 405) được sửa lại đúng theo thiết kế route thật của Express |
| INVALID               |    1    | Kỳ vọng sai (case tự loại 404/405 không có cơ sở kỹ thuật)                                           |
| (không audit — HUMAN) |    2    | Case Extend gốc                                                                                      |

Ghi nhận đáng chú ý: 1 case tự phát hiện `DELETE /api/admin/users/:id` **luôn trả 200 `{message:'User deleted'}` dù không xoá được gì** (không kiểm tra `this.changes`) — chính là gốc của `BUG-ADMUSER-004` bên dưới, nhưng ghi rõ **"cần audit chạy thật"** trước khi kết luận, không kết luận vội từ đọc code.

### 4.3 Extend (Human, ≥5 case AI bỏ sót)

| TC ID                  | Nội dung                                                                                                      | Vì sao AI bỏ sót                                                                                                                                                                               |
| ---------------------- | ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TC-C-ADMUSER-ST-006`  | Admin gọi DELETE nhắm **chính tài khoản đang đăng nhập** phải bị chặn                                         | Đây là 1 dạng state-transition đặc biệt (actor == target) mà kỹ thuật domain-partition thông thường không tự phân vùng ra — cần tư duy nghiệp vụ "self-referential action" cụ thể của hệ thống |
| `TC-C-ADMUSER-SEC-011` | Token của admin **đã bị hạ quyền xuống `user`** (token cũ chưa hết hạn) không còn dùng được                   | Đòi hỏi mô phỏng một kịch bản 2 bước xuyên thời gian (đổi role rồi mới test lại token cũ) — vượt phạm vi 1 request đơn lẻ mà AI thường generate                                                |
| `TC-C-ADMUSER-ST-007`  | `DELETE .../:id` với id không tồn tại phải báo lỗi rõ, không được nói "deleted" thành công                    | Phát hiện qua đọc code — chính là bug đã nêu ở mục Audit, cần Extend thành test case chính thức để đưa vào Newman                                                                              |
| `TC-C-ADMUSER-SEC-012` | Không lộ `X-Powered-By`/CORS wildcard trên endpoint admin — ưu tiên cao nhất vì đây là endpoint nhạy cảm nhất | Cùng nguyên nhân với 2 API kia, nhưng ưu tiên cao hơn vì phạm vi rủi ro lớn hơn (dữ liệu toàn bộ user)                                                                                         |

### 4.4 Execute + Report bugs

- Chạy trong `API3 - GET /api/admin/users (Pool C, FR-19)`: **42 request, 61 assertion, 13 fail**.
- **5 bug chính thức**:

| Bug ID          | Tiêu đề                                                                                              | Severity/Priority | Found by TC         |                                    Issue                                    |
| --------------- | ---------------------------------------------------------------------------------------------------- | :---------------: | ------------------- | :-------------------------------------------------------------------------: |
| BUG-ADMUSER-001 | `GET /api/admin/users` không kiểm tra role, user thường vẫn xem được toàn bộ danh sách (RBAC bypass) |    Critical/P0    | SEC-004, SCH-003    | [#316](https://github.com/yuran1811/hcmus-sw-testing--eshop-sut/issues/316) |
| BUG-ADMUSER-002 | Admin có thể tự xoá chính tài khoản đang đăng nhập                                                   |    Critical/P0    | ST-006              | [#317](https://github.com/yuran1811/hcmus-sw-testing--eshop-sut/issues/317) |
| BUG-ADMUSER-003 | `GET /api/admin/users` trả `name: null` cho user tạo bởi dữ liệu không hợp lệ                        |     Major/P2      | SCH-001             | [#318](https://github.com/yuran1811/hcmus-sw-testing--eshop-sut/issues/318) |
| BUG-ADMUSER-004 | `DELETE .../:id` báo "xoá thành công" ngay cả khi id không tồn tại                                   |     Major/P2      | ST-007              | [#319](https://github.com/yuran1811/hcmus-sw-testing--eshop-sut/issues/319) |
| BUG-ADMUSER-005 | Token không hợp lệ trả về 403 thay vì 401                                                            |     Minor/P3      | SEC-002/003/005/006 | [#320](https://github.com/yuran1811/hcmus-sw-testing--eshop-sut/issues/320) |

Chi tiết đầy đủ: `tests/bug-reports/admuser/`.

---

## 5. Tổng hợp toàn bộ 3 API

### 5.1 Test case & thực thi

| API (Pool)             | TC Designed |  AI / HUMAN  | Requests | Assertions |   Fail   |  Bugs (chính thức)   |
| :--------------------- | :---------: | :----------: | :------: | :--------: | :------: | :------------------: |
| Register (A, FR-01)    |     50      |    47 / 3    |    53    |     73     |    26    |          5           |
| Cart (B, FR-07)        |     47      |    43 / 4    |    54    |     86     |    33    | 4 (+1 loại, xem 3.4) |
| Admin Users (C, FR-19) |     39      |    35 / 4    |    42    |     61     |    13    |          5           |
| Setup + Teardown       |      —      |      —       |    6     |     6      |    0     |          —           |
| **Tổng cộng**          |   **136**   | **125 / 11** | **155**  | **215** ¹  | **69** ¹ |        **14**        |

¹ Số liệu chính thức lấy trực tiếp từ `newman-report.json` (`run.stats`), là con số dùng xuyên suốt báo cáo và bằng chứng nộp bài.

### 5.2 Toàn bộ 11 case Extend (mục 6.3 đề bài — Human thêm case AI bỏ sót)

|  #  | TC ID                 | API      | Category | Root cause AI bỏ sót (nhóm)                                                                              |
| :-: | --------------------- | -------- | :------: | -------------------------------------------------------------------------------------------------------- |
|  1  | TC-A-REGISTER-ST-006  | Register |    ST    | Concurrency — AI không tự đặt câu hỏi về 2 request đồng thời nếu spec không nêu state machine tường minh |
|  2  | TC-A-REGISTER-ST-007  | Register |    ST    | Liên kết chéo API (Register ↔ Admin) — AI chỉ đọc 1 endpoint tại một thời điểm                           |
|  3  | TC-A-REGISTER-SEC-009 | Register |   SEC    | Chỉ lộ ra khi đọc code (`server.js`), không có trong `api_specification.md`                              |
|  4  | TC-B-CART-ST-006      | Cart     |    ST    | Liên kết chéo API (Cart ↔ Admin/Product)                                                                 |
|  5  | TC-B-CART-DP-023      | Cart     |    DP    | Đặc thù locale VN (dấu phân cách hàng nghìn) — AI generate domain partition theo chuẩn quốc tế           |
|  6  | TC-B-CART-SEC-009     | Cart     |   SEC    | Chỉ lộ ra khi đọc code                                                                                   |
|  7  | TC-B-CART-FN-004      | Cart     |    FN    | Thiếu chức năng (route DELETE không tồn tại) — nằm ngoài phạm vi domain-partition/state-transition       |
|  8  | TC-C-ADMUSER-ST-006   | Admin    |    ST    | Self-referential action (actor == target) — AI không tự phân vùng lớp case này                           |
|  9  | TC-C-ADMUSER-SEC-011  | Admin    |   SEC    | Kịch bản 2 bước xuyên thời gian (đổi role rồi test lại token cũ)                                         |
| 10  | TC-C-ADMUSER-ST-007   | Admin    |    ST    | Chỉ lộ ra khi đọc code                                                                                   |
| 11  | TC-C-ADMUSER-SEC-012  | Admin    |   SEC    | Chỉ lộ ra khi đọc code, ưu tiên cao nhất vì endpoint nhạy cảm nhất                                       |

**Nhận xét chung (đối chiếu với `ai-critique.md`):** 4/11 case (nhóm SEC-009/009/012 + nguồn gốc chung) chỉ lộ ra khi **đọc trực tiếp source code** (`backend/server.js`) — nằm hoàn toàn ngoài phạm vi mà `api-test-generator` được giao (chỉ nhận `api_specification.md`, không đọc source). 3/11 case đòi hỏi **liên kết trạng thái xuyên nhiều API** (Register↔Admin, Cart↔Admin/Product) mà kỹ thuật domain-partition/state-transition áp dụng cho 1 endpoint đơn lẻ không tự sinh ra được. Đây là 2 nhóm nguyên nhân chính, nhất quán với nhận định ở mục 6.2.

### 5.3 Bug theo mức độ nghiêm trọng

| Severity | Register | Cart  | Admin |  Tổng  |
| :------- | :------: | :---: | :---: | :----: |
| Critical |    1     |   0   |   2   |   3    |
| Major    |    1     |   4   |   2   |   7    |
| Minor    |    3     |   0   |   1   |   4    |
| **Tổng** |  **5**   | **4** | **5** | **14** |

### 5.4 Postman features đã dùng

Danh sách đầy đủ + bằng chứng: `tests/postman/README.md`. Tóm tắt các feature chính:

- **Collection** — 1 collection duy nhất cho cả 3 API, 155 request (`collections/eshop-hw06.postman_collection.json`).
- **Folder nhiều cấp** — API → Category (FN/DP/ST/SEC/SCH) → request; 3 case cross-endpoint tách riêng thành folder `XT - ...`.
- **Environment + Environment variable** — `local`/`ci` tách biệt (`baseUrl`, `studentId`), đổi môi trường không phải sửa request.
- **Collection variable** — `adminToken`, `tokenUserA`, `tokenUserB`, `regSharedEmail`... sinh lúc chạy, dùng lại xuyên suốt.
- **Data file (CSV) + Collection Runner (data-driven)** — collection riêng minh hoạ đúng feature này (7/7 iteration, chi tiết đầy đủ ở mục 2.5).
- **Pre-request script cấp collection** — gắn `X-Student-Id` cho toàn bộ request + `console.log` làm bằng chứng (mục 11 đề bài).
- **Tests script (`pm.test`)** — toàn bộ assertion, đặt tên kèm `TC_ID` để truy vết ngược.
- **Dynamic variable (`{{$timestamp}}`)** — email luôn động, tránh vi phạm unique constraint khi chạy lại.
- **`pm.sendRequest`** — mô phỏng race condition (2 case `ST-004`) và gọi request phụ để xác minh trạng thái.
- **Chuỗi E2E nhiều request phụ thuộc biến** — 3 case Extend cross-endpoint viết thành chuỗi 2-3 request tuần tự.
- **Newman CLI + `newman-reporter-htmlextra` + JSON reporter** — chạy headless, xuất report dùng thẳng trong CI/CD.

---

## 6. CI/CD (mục 6 — tích hợp pipeline)

### 6.1 Tổng quan pipeline

| Mục                       | Nội dung                                                                          |
| ------------------------- | --------------------------------------------------------------------------------- |
| Repository                | https://github.com/yuran1811/hcmus-sw-testing--eshop-sut (branch `hw06/23127211`) |
| File workflow             | `.github/workflows/api-tests.yml`                                                 |
| Trigger                   | `push` (mọi branch), `workflow_dispatch`                                          |
| Runner                    | ubuntu-latest                                                                     |
| Thời gian chạy trung bình | ~25–28 giây                                                                       |
| Công cụ                   | Newman 6.x, newman-reporter-htmlextra                                             |

### 6.2 Cấu hình pipeline

```yaml
- name: Install backend dependencies
  working-directory: backend
  run: npm install

- name: Start backend in background
  working-directory: backend
  run: |
    nohup node server.js > server.log 2>&1 &
    echo $! > server.pid

- name: Wait for backend to be healthy
  run: |
    for i in $(seq 1 30); do
      if curl -sf "$BASE_URL/api/products" > /dev/null 2>&1; then
        echo "Backend san sang sau ${i}s"; exit 0
      fi
      sleep 1
    done
    exit 1

- name: Run Newman - CI smoke suite
  run: |
    newman run tests/postman/collections/ci-smoke.postman_collection.json \
      -e tests/postman/envs/ci.postman_environment.json \
      --env-var "baseUrl=$BASE_URL" \
      --env-var "studentId=$STUDENT_ID" \
      --reporters cli,htmlextra,json \
      --reporter-htmlextra-export tests/postman/reports/ci-smoke-report.html \
      --reporter-json-export tests/postman/reports/ci-smoke-report.json \
      --timeout-request 10000 --verbose
```

| Bước                       | Mục đích                                                                                                                 |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Checkout                   | Lấy code SUT (`backend/`) và collection (`tests/postman/`)                                                               |
| Setup Node                 | Môi trường chạy backend và Newman                                                                                        |
| Install backend deps       | `npm install` trong `backend/` (Express, sqlite3, jsonwebtoken...)                                                       |
| Start backend (background) | Dựng SUT tại `localhost:3000` ngay trong job — `database.js` tự DROP+reseed mỗi lần khởi động, không cần bước seed riêng |
| Wait for healthy           | Vòng lặp `curl` 30s vào `GET /api/products`, tránh Newman chạy khi backend chưa sẵn sàng                                 |
| Run Newman                 | Chạy collection `ci-smoke` + environment `ci`                                                                            |
| Upload artifact            | Lưu report HTML/JSON, `if: always()` để giữ cả khi có test fail                                                          |

**Quyết định thiết kế:**

- **Dựng SUT trong job thay vì trỏ tới server ngoài** — nếu trỏ ra ngoài, khi test fail không phân biệt được lỗi nghiệp vụ hay lỗi mạng, và bằng chứng "one failing test" mất giá trị. Backend cũng không có deploy công khai nào để trỏ tới.
- **Không cần bước seed riêng** — `backend/database.js` tự `DROP TABLE` + tạo lại + seed dữ liệu mặc định (2 user, 5 sản phẩm, 4 coupon) mỗi lần `node server.js` khởi động, nên mỗi run CI luôn bắt đầu từ DB sạch, tái lập được.
- **Dùng collection `ci-smoke` riêng, KHÔNG dùng collection audit đầy đủ (`eshop-hw06.postman_collection.json`)** — collection đầy đủ (155 request, dùng cho bước Execute/Report bugs) có **69 assertion fail THẬT** vì SUT có nhiều bug thật (xem mục 2-4). Nếu dùng collection đó cho CI, "run tất cả pass" sẽ không bao giờ đạt được mà không sửa code SUT (ngoài phạm vi bài). `ci-smoke` là tập con 7-8 request trên các luồng chính, đã xác nhận ổn định, dùng riêng để minh hoạ cơ chế pipeline.
- **`if: always()` ở bước upload artifact** — không có nó thì run fail (Run B) sẽ mất luôn report, đúng lúc report cần nhất để debug.
- **`STUDENT_ID` để trực tiếp trong `env:` của workflow, không dùng GitHub Secrets** — vì đây không phải thông tin nhạy cảm (chỉ là MSSV dùng cho header truy vết), khác với token/mật khẩu.

### 6.3 Run A — tất cả test pass

| Mục       | Nội dung                                                                           |
| --------- | ---------------------------------------------------------------------------------- |
| Commit    | `6b51375` — "ci: add newman pipeline for HW06 API tests (all-passing smoke suite)" |
| Link run  | https://github.com/yuran1811/hcmus-sw-testing--eshop-sut/actions/runs/32630608484  |
| Kết quả   | 7 requests, 7 assertions, **0 failed**                                             |
| Thời gian | 28s (job "api-tests": 19s)                                                         |
| Artifact  | `newman-ci-report-6` (trong trang run, mục Artifacts)                              |

**Screenshot:**

Trang tổng quan run, trạng thái Success:

![Run A - overview](evidences-cicd/ci-run-a-overview.png)

Trang đầy đủ (annotation + artifact `newman-ci-report-6`):

![Run A - full page](evidences-cicd/ci-run-a-full.png)

Log Newman thật (lấy qua `gh run view --log`, trang web yêu cầu đăng nhập mới xem log chi tiết được), summary table 0 failed toàn bộ dòng:

![Run A - Newman log](evidences-cicd/ci-run-a-log.png)

**Case bị loại khỏi run này:** toàn bộ 69 case fail thật trong collection audit đầy đủ (RBAC bypass, thiếu validate register/cart, v.v.) — xem chi tiết + bug report tương ứng ở mục 2-4 và `tests/bug-reports/`. Đây là các bug thật của SUT, không sửa expected để "cho qua".

### 6.4 Run B — một test fail có chủ đích

| Mục          | Nội dung                                                                                                                                                                                                                                                                                               |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Commit       | `be59c8e` — "ci: demo run with one intentionally failing test (real RBAC bug)"                                                                                                                                                                                                                         |
| Link run     | https://github.com/yuran1811/hcmus-sw-testing--eshop-sut/actions/runs/32630748529                                                                                                                                                                                                                      |
| Cách tạo lỗi | **Không sửa assertion giả, không sửa code SUT.** Thêm 1 request MỚI vào `ci-smoke`: `GET /api/admin/users` bằng token **user thường**, kỳ vọng `403` theo SEC-03. Đây là bug thật đã ghi nhận ở `tests/bug-reports/admuser/BUG-ADMUSER-001.md` (RBAC bypass) — không cần sửa/revert code SUT sau demo. |
| Test fail    | `GET /api/admin/users - user thuong KHONG duoc phep xem (BUG-ADMUSER-001)`                                                                                                                                                                                                                             |
| Kết quả      | 8 assertions, **1 failed**                                                                                                                                                                                                                                                                             |

**Đoạn log lỗi (thật, lấy qua `gh run view --log`):**

```
#  failure         detail
1. AssertionError  RBAC: [BUG-ADMUSER-001] User thuong goi API admin phai bi 403 (KHONG phai 200)
                    expected response to have status code 403 but got 200
                    at assertion:0 in test-script
                    inside "GET /api/admin/users - user thuong KHONG duoc phep xem (BUG-ADMUSER-001)"
##[error]Process completed with exit code 1.
```

**Screenshot:**

Trạng thái Failure, "1 error and 1 warning", "Process completed with exit code 1":

![Run B - overview](evidences-cicd/ci-run-b-overview.png)

Trang đầy đủ, thấy cả annotation lỗi và artifact `newman-ci-report-7`:

![Run B - full page](evidences-cicd/ci-run-b-full.png)

Log Newman thật, thấy rõ request fail + assertion error + expected/actual:

![Run B - Newman log](evidences-cicd/ci-run-b-log.png)

Tab Actions liệt kê cả 2 run (1 xanh Run A, 1 đỏ Run B), cùng branch `hw06/23127211`:

![Actions - danh sách 2 run](evidences-cicd/ci-actions-list.png)

Pipeline đã chặn đúng thứ cần chặn — job trả `exit code 1`, annotation đỏ hiển thị ngay trên trang Summary, không cần mở log chi tiết cũng biết có lỗi.

### 6.5 Nhận xét — pipeline này bắt được gì, không bắt được gì

**Bắt được:**

- Lỗi phân quyền cơ bản (RBAC/AuthZ) — chính minh chứng Run B: user thường gọi được API admin, pipeline fail ngay và rõ ràng (exit code 1 + annotation đỏ).
- Nếu mở rộng `ci-smoke` thêm case, sẽ bắt được: regression chức năng (đổi logic validate → DP fail), sai lệch schema (thêm/xoá field response → Contract fail).
- Lỗi kết nối/khởi động SUT thật (nếu backend crash khi start, bước "Wait for backend to be healthy" fail rõ ràng trong 30s, không để Newman chạy vào khoảng trống).

**Không bắt được:**

- Race condition / lỗi đồng thời — Newman chạy tuần tự, `pm.sendRequest` trong collection audit đầy đủ chỉ mô phỏng gần đúng, không phải concurrency thật ở mức OS.
- Suy giảm hiệu năng — chỉ log response time từng request, không có ngưỡng p95 hay tải thật (load test).
- Phần lớn 69 bug thật đã tìm được (no-validation ở register/cart, plaintext password, mass CORS...) — vì `ci-smoke` chỉ là tập con nhỏ minh hoạ cơ chế; muốn CI bắt được TOÀN BỘ 69 lỗi này cần chạy thẳng collection audit đầy đủ trong CI, nhưng khi đó pipeline sẽ LUÔN đỏ cho tới khi SUT được sửa — nằm ngoài phạm vi bài (không yêu cầu sửa code SUT).
- Lỗi phụ thuộc dữ liệu production — pipeline luôn chạy trên DB seed sạch (do `database.js` tự reset mỗi lần start), không phản ánh được lỗi chỉ xảy ra với dữ liệu tích luỹ lâu dài.

**Cải tiến nếu có thêm thời gian:**

- Thêm 1 job riêng chạy thẳng collection audit đầy đủ (155 request) với `continue-on-error: true`, publish số liệu 69 fail vào Step Summary như "known issues dashboard" thay vì làm job chính đỏ.
- Thêm matrix chạy trên nhiều Node version (18, 20, 22) để phát hiện sớm vấn đề tương thích của `sqlite3` (native module).

---

## 7. Agent Skill — AI-driven API Test Generator (Create level, G9.5)

### 7.1 Diagram

![AI Test Generator Pipeline](pipeline.png)

### 7.2 Pseudocode

```
FUNCTION generate_api_test_suite(api_specification, config):
    # config = { endpoint, student_id, environment, target_min_tc = 35 }

    # Bước 1 — Contract Parser (LLM)
    contract = LLM_parse(api_specification, config.endpoint)
        # tách: params (type, constraint), request/response schema,
        #       state machine (nếu có), danh sách SEC-01..SEC-07 liên quan

    WHILE contract.missing_info:
        answer = ASK_USER("Spec thiếu: " + contract.missing_info)
        contract = LLM_parse_update(contract, answer)   # bổ sung, không bịa field

    # Bước 2 — sinh song song 5 nhóm case (LLM), mỗi nhóm 1 kỹ thuật riêng
    cases = []
    cases += LLM_generate_functional(contract)          # 2a. happy path
    cases += LLM_generate_domain_partition(contract)     # 2b. EP mỗi param
    cases += LLM_generate_state_transition(contract)     # 2c. nếu có state machine
    cases += LLM_generate_security(contract, SEC_LIST)   # 2d. SEC-01..SEC-07
    cases += LLM_generate_schema(contract)                # 2e. response shape

    # Bước 3 — lọc trùng (deterministic, KHÔNG dùng LLM)
    cases = dedupe(cases, key = (endpoint, param_changed, equivalence_class, expected_status))

    # Bước 4 — gán ID + inject bằng chứng bắt buộc (deterministic)
    FOR case IN cases:
        case.id = f"TC-{config.pool}-{config.feature}-{case.category}-{next_seq():03d}"
        case.headers["X-Student-Id"] = config.student_id   # mục 11 đề bài

    # Bước 5 — control gate: đủ điều kiện coverage chưa?
    WHILE count(cases) < config.target_min_tc
       OR NOT covers(cases, ["DP", "ST", "SEC", "SCH"]):
        gap = find_missing_partition(contract, cases)
        cases += LLM_generate_targeted(contract, gap)      # quay lại đúng phần thiếu
        cases = dedupe(cases, same_key_as_above)

    # Output — con người audit các bước này tiếp theo, KHÔNG tự động hoá
    RETURN {
        markdown_table   : render_md(cases),     # TC_[API].md
        csv_table        : render_csv(cases),    # TC_[API].csv
        coverage_report  : summarize(cases, contract),
        assumptions_list : collect_notes(cases)  # mọi giả định khi spec mơ hồ, để human audit quyết định
    }
```

**Đối chiếu với thực tế đã chạy trong dự án:** đúng luồng trên, khối LLM (tím) = `api-test-generator` skill (bước 1-2), khối deterministic (xanh lá) = dedupe + gán `TC_ID`/header trong cùng skill, output đúng 4 loại (bảng 5.1 phía trên là kết quả thật của `Coverage Report`). Vòng lặp control-gate ở bước 5 chính là lý do 3 API đều đạt ≥35 case (50/47/39) thay vì chỉ 35 tối thiểu — mỗi lần audit phát hiện thiếu category nào, quy trình quay lại đúng bước sinh case của category đó.

---

## 8. Con người Verify ở đâu

Verify không nằm ở 1 bước cuối, mà xuyên suốt từng mắt xích — mỗi lần AI lệch khỏi đúng vai trò của nó đều bị bắt bằng cách đối chiếu **output thật** với chỉ dẫn của skill đó:

- **Ở Audit:** con người tự tay đọc lại từng case AI sinh, gán nhãn INCOMPLETE cho 28/50 case Register và 11/47 case Cart — phần lớn vì `ExpectedResponse` chỉ mô tả cảm tính, không assert được bằng máy; INVALID cho 3+1 case vì sai lớp tương đương hoặc kỳ vọng HTTP code không có cơ sở kỹ thuật.
- **Ở Extend:** 4/11 case Extend chỉ lộ ra khi con người **chủ động đọc source code** (`backend/server.js`) — vượt phạm vi mà `api-test-generator` được giao (chỉ nhận đặc tả, không đọc source).
- **Ở Execute:** phát hiện và chặn đứng 1 lần AI đi tắt — dùng `curl` thủ công tìm bug thay vì chạy qua Postman collection như mục 6.4 yêu cầu — toàn bộ bug report liên quan phải viết lại theo đúng test case + Newman evidence (chi tiết ở `ai-critique.md`).
- **Ở Report bugs:** `BUG-CART-004` (giỏ hàng in-memory) được giữ lại như quan sát có thật nhưng **chủ động loại khỏi danh sách 14 bug chính thức** và không tạo GitHub Issue, vì không thể xác nhận qua 1 lần chạy Newman tự động — tránh gắn nhãn `found-by:test-case` sai sự thật.

---

## 9. Phụ lục

- **AI Audit Report (mục 9, bắt buộc):** `Appendix_A/ai-audit-report.md` — log nguyên văn từng lần gọi AI (tool/thời gian/prompt/output), đúng format tool/date/prompt/output theo yêu cầu.
- **AI Critique (mục 10, 200–300 từ):** `Appendix_A/ai-critique.md`.
- **Git Commit Log (mục 12):** `git-log.md`
- **CI/CD Report:** nội dung đầy đủ đã nhúng ở mục 6 (bản gốc tách riêng: `cicd-report.md`).
- **Bug reports đầy đủ:** `tests/bug-reports/{register,cart,admuser}/`.
- **Traceability Matrix:** `tests/test-summary/traceability-matrix.md`.
- **Test run log:** `tests/test-runs/sprint-1-test-run.md`.
