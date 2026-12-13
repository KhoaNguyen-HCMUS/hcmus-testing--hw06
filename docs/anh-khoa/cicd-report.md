# CI/CD Report — 23127211 HW06

## 1. Tổng quan pipeline

| Mục                       | Nội dung                                                                          |
| ------------------------- | --------------------------------------------------------------------------------- |
| Repository                | https://github.com/yuran1811/hcmus-sw-testing--eshop-sut (branch `hw06/23127211`) |
| File workflow             | `.github/workflows/api-tests.yml`                                                 |
| Trigger                   | `push` (mọi branch), `workflow_dispatch`                                          |
| Runner                    | ubuntu-latest                                                                     |
| Thời gian chạy trung bình | ~25–28 giây                                                                       |
| Công cụ                   | Newman 6.x, newman-reporter-htmlextra                                             |

## 2. Cấu hình pipeline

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

### Quyết định thiết kế

- **Dựng SUT trong job thay vì trỏ tới server ngoài** — nếu trỏ ra ngoài, khi test fail không phân biệt được lỗi nghiệp vụ hay lỗi mạng, và bằng chứng "one failing test" mất giá trị. Backend cũng không có deploy công khai nào để trỏ tới.
- **Không cần bước seed riêng** — `backend/database.js` tự `DROP TABLE` + tạo lại + seed dữ liệu mặc định (2 user, 5 sản phẩm, 4 coupon) mỗi lần `node server.js` khởi động, nên mỗi run CI luôn bắt đầu từ DB sạch, tái lập được.
- **Dùng collection `ci-smoke` riêng, KHÔNG dùng collection audit đầy đủ (`eshop-hw06.postman_collection.json`)** — collection đầy đủ (145 request, dùng cho bước Execute/Report bugs) có **69 assertion fail THẬT** vì SUT có nhiều bug thật (xem `tests/bug-reports/`). Nếu dùng collection đó cho CI, "run tất cả pass" sẽ không bao giờ đạt được mà không sửa code SUT (ngoài phạm vi bài). `ci-smoke` là tập con 7-8 request trên các luồng chính, đã xác nhận ổn định, dùng riêng để minh hoạ cơ chế pipeline.
- **`if: always()` ở bước upload artifact** — không có nó thì run fail (Run B) sẽ mất luôn report, đúng lúc report cần nhất để debug.
- **`STUDENT_ID` để trực tiếp trong `env:` của workflow, không dùng GitHub Secrets** — vì đây không phải thông tin nhạy cảm (chỉ là MSSV dùng cho header truy vết), khác với token/mật khẩu.

## 3. Run A — tất cả test pass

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

**Case bị loại khỏi run này:** toàn bộ 69 case fail thật trong collection audit đầy đủ (RBAC bypass, thiếu validate register/cart, v.v.) — xem chi tiết + bug report tương ứng trong `tests/bug-reports/`. Đây là các bug thật của SUT, không sửa expected để "cho qua".

## 4. Run B — một test fail có chủ đích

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

## 5. Git commit log

File đầy đủ: `git-commit-log.txt` (26 commit, xuất bằng `git log --pretty=format:"%h | %ad | %s" --date=format:"%Y-%m-%d %H:%M"`).

Các commit liên quan trực tiếp tới HW06 (mới nhất trước):

```
be59c8e | 2026-08-23 16:20 | ci: demo run with one intentionally failing test (real RBAC bug)
6b51375 | 2026-08-23 16:13 | ci: add newman pipeline for HW06 API tests (all-passing smoke suite)
3592fc2 | ... | docs: 📖 add bug reports
c581a84 | ... | test: ✅ update postman collection and reports
49e1bf5 | ... | test: ✅ adding missing tests
412f983 | ... | docs: 📖 add bug report
47748c1 | ... | docs: 📖 add postman report
e55b206 | ... | test: ✅ add postman collection and environment for testing
057399f | ... | chore: update list api
a64c87f | 2026-08-21 22:46 | test: ✅ audit test cases
52ebb65 | 2026-08-21 19:37 | test: ✅ add test cases for 3 APIs and ai audit report
bc0ea8d | 2026-08-18 22:00 | feat: ✨ add agent skills for API testing and CI/CD reporting
ecdb795 | 2026-08-18 19:14 | docs: 📖 add requirements and related docs
```

Ánh xạ đúng thứ tự pipeline đề bài mục 6: generate (`52ebb65`) → audit (`a64c87f`) → execute/Postman (`e55b206`, `47748c1`, `c581a84`) → report bugs (`412f983`, `3592fc2`) → CI/CD (`6b51375`, `be59c8e`).

## 6. Nhận xét — pipeline này bắt được gì, không bắt được gì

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

- Thêm 1 job riêng chạy thẳng collection audit đầy đủ (145 request) với `continue-on-error: true`, publish số liệu 69 fail vào Step Summary như "known issues dashboard" thay vì làm job chính đỏ.
- Thêm matrix chạy trên nhiều Node version (18, 20, 22) để phát hiện sớm vấn đề tương thích của `sqlite3` (native module).
