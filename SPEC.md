# Tỷ Phú Tí Hon: Build Specification for the Coding Agent

A financial-education web app for children (8–12) and their parents. Children practice earning, saving and spending with **virtual money only**, under parental supervision.

> **Ngôn ngữ / Language:** English text is for the coding agent. Blocks marked 🇻🇳 are Vietnamese explanations for the team. If they ever differ, the English text wins. / Phần tiếng Anh dành cho agent; các khối 🇻🇳 là bản tiếng Việt để cả nhóm hiểu. Nếu hai bên khác nhau thì lấy bản tiếng Anh.

## 0. How to use this file

1. Put this file at the repo root as `SPEC.md`.
2. Put the interactive mockup at `mockup/Tỷ_Phú_Tí_Hon.html`. It is the **visual and copy source of truth**: layout, colors, fonts, Vietnamese labels, screen flow.
   If the mockup and this spec disagree, **this spec wins**. Known case: the mockup's Savings Goals texts mention a “real reward” decided by parents. Do not use that wording; use the texts in section 5.5, because virtual money can never be converted into real money.
3. Paste this kickoff prompt into the agent:

> Read `SPEC.md` and open `mockup/Tỷ_Phú_Tí_Hon.html` in a browser. Build the product phase by phase as described in section 12. Do **Phase 0 only**, run its checks, then stop and summarize what you did and what you need from me. Do not start the next phase until I say so. Follow section 5 (business rules) exactly, enforce them on the server, and ask me if anything is ambiguous instead of guessing.

> **🇻🇳 Tiếng Việt**
>
> 1. Đặt file này ở thư mục gốc của repo với tên `SPEC.md`.
> 2. Đặt mockup tương tác tại `mockup/Tỷ_Phú_Tí_Hon.html`. Đây là **nguồn chuẩn về giao diện và chữ**: bố cục, màu, font, nhãn tiếng Việt, luồng màn hình. Nếu mockup và spec khác nhau thì **spec thắng**. Trường hợp đã biết: chữ ở Mục tiêu tiết kiệm trong mockup nhắc tới "phần thưởng thật" do bố mẹ quyết định. Đừng dùng chữ đó, hãy dùng chữ ở mục 5.5, vì tiền ảo không bao giờ đổi được ra tiền thật.
> 3. Dán lời nhắc khởi động (tiếng Anh ở trên) vào agent. Ý nghĩa: đọc `SPEC.md` và mở mockup; làm từng phase theo mục 12; **chỉ làm Phase 0**, chạy kiểm tra rồi dừng để báo cáo; không tự làm phase tiếp; làm đúng mục 5, kiểm tra luật ở server; có chỗ mơ hồ thì hỏi lại, không đoán.

## 1. Product summary

- Two roles: **Parent** (Phụ huynh) and **Child** (Trẻ em).
- Core idea: **Learn → Unlock → Practice**. The child completes short lessons; each lesson unlocks features.
- Six core modules: Family Account, Financial Education, Task Board, Virtual Wallet, Savings Goals, Wish Requests (Vietnamese label “Yêu cầu mua sắm”).
- **Out of scope:** real money, payments, real purchases, subscriptions/Premium, AI features, email/SMS notifications.
- All UI text is **Vietnamese**. Code, comments, commit messages and README are in English.

> **🇻🇳 Tiếng Việt**
>
> - Hai vai trò: **Phụ huynh** và **Trẻ em**.
> - Ý tưởng cốt lõi: **Học → Mở khóa → Thực hành**. Bé học các bài ngắn, mỗi bài mở khóa một số tính năng.
> - Sáu mô-đun chính: Tài khoản gia đình, Giáo dục tài chính, Bảng nhiệm vụ, Ví tiền ảo, Mục tiêu tiết kiệm, Yêu cầu mua sắm (Wish Requests).
> - **Ngoài phạm vi:** tiền thật, thanh toán, mua hàng thật, gói đăng ký/Premium, tính năng AI, thông báo email/SMS.
> - Toàn bộ giao diện bằng **tiếng Việt**. Code, chú thích, commit và README bằng tiếng Anh.

## 2. Tech stack (matches the team's report)

| Layer | Choice |
| --- | --- |
| Frontend | React 18 + TypeScript + Vite, Tailwind CSS, React Router, TanStack Query |
| Backend | Java 21, Spring Boot 3, Spring Web, Spring Security (JWT), Spring Data JPA, Bean Validation |
| Database | SQL Server (Docker for dev). Keep SQL **portable** (no SQL Server-only features) so the DB can be switched to PostgreSQL for cheap hosting if needed |
| Migrations | Flyway |
| Tests | JUnit 5 + Testcontainers (backend), Vitest + Testing Library (frontend), Playwright (end-to-end) |
| Dev/Deploy | Docker Compose for local; each service has its own Dockerfile |

Make the DB connection, JWT secret and CORS origins configurable by environment variables. Provide `.env.example`. Never commit secrets.

> **🇻🇳 Tiếng Việt**
>
> | Tầng | Lựa chọn |
> | --- | --- |
> | Giao diện | React 18 + TypeScript + Vite, Tailwind CSS, React Router, TanStack Query |
> | Backend | Java 21, Spring Boot 3, Spring Web, Spring Security (JWT), Spring Data JPA, Bean Validation |
> | Cơ sở dữ liệu | SQL Server (chạy bằng Docker khi phát triển). Giữ SQL **portable** (không dùng tính năng riêng của SQL Server) để có thể đổi sang PostgreSQL khi cần hosting rẻ |
> | Migration | Flyway |
> | Kiểm thử | JUnit 5 + Testcontainers (backend), Vitest + Testing Library (frontend), Playwright (end-to-end) |
> | Chạy và deploy | Docker Compose cho máy cá nhân; mỗi dịch vụ có Dockerfile riêng |
>
> Kết nối DB, JWT secret và danh sách CORS phải cấu hình qua biến môi trường. Có file `.env.example`. Không bao giờ commit bí mật. Công nghệ này khớp với phần phân công của CTO trong báo cáo.

## 3. Repository layout

```
/mockup/Tỷ_Phú_Tí_Hon.html
/backend        Spring Boot app (package com.typhutihon)
/frontend       React app
/e2e            Playwright tests
/docker-compose.yml
/SPEC.md
/README.md      how to run, test, deploy, demo accounts
```

> **🇻🇳 Tiếng Việt**
>
> Cấu trúc thư mục như khối code ở trên: `mockup/` chứa mockup, `backend/` là ứng dụng Spring Boot, `frontend/` là ứng dụng React, `e2e/` là kiểm thử Playwright, cùng `docker-compose.yml`, `SPEC.md` và `README.md` (cách chạy, kiểm thử, deploy, tài khoản demo).

## 4. Roles and authentication

- **Parent** registers with email + password, logs in with email + password. A family is created on registration and gets a short **family code**.
- **Child** profiles are created by the parent: display name, age, grade, **username**, **4-digit PIN**, avatar.
- **Child login** is at its own page: family code + username + PIN. Rate-limit failed attempts.
- Passwords and PINs are hashed (BCrypt). JWT access tokens; the role is in the token.
- A parent can only access their own family. A child can only access their own data.

> **🇻🇳 Tiếng Việt**
>
> - **Phụ huynh** đăng ký bằng email + mật khẩu và đăng nhập bằng chính email + mật khẩu đó. Khi đăng ký, hệ thống tạo một gia đình kèm **mã gia đình** ngắn.
> - **Hồ sơ bé** do phụ huynh tạo: tên hiển thị, tuổi, lớp, **tên đăng nhập**, **mã PIN 4 số**, ảnh đại diện.
> - **Bé đăng nhập** ở một trang riêng bằng: mã gia đình + tên đăng nhập + PIN. Giới hạn số lần nhập sai.
> - Mật khẩu và PIN được băm (BCrypt). Dùng JWT; vai trò nằm trong token.
> - Phụ huynh chỉ truy cập được gia đình của mình. Bé chỉ truy cập được dữ liệu của chính bé.

## 5. Business rules (source of truth)

### 5.1 Money
- Currency is **virtual dong, “VNĐ ảo”**. Store money as integer VND (`long`). Never use floating point.
- Every amount shown to the user has the suffix **“VNĐ ảo”** (or “ảo” on small buttons). No screen may suggest real money.
- Task reward input is in **thousands**: typing `20` means 20.000 VNĐ ảo.
- Balance is **computed from an append-only ledger** (`wallet_transaction`). Never store a mutable balance.
- Every money-changing operation runs in one database transaction and must be safe against double clicks (idempotent or row-locked).

### 5.2 Lessons and unlocking
Four lessons, opened **in order**:

1. `money` What Is Money? (“Tiền là gì?”)
2. `needs` Needs vs. Wants (“Cần và Muốn”)
3. `saving` Saving Money (“Tiết kiệm tiền”)
4. `spending` Smart Spending (“Chi tiêu thông minh”)

A lesson is opened if it is the first one or the previous lesson is completed. A lesson is **completed when the child answers its question correctly**. A wrong answer shows an explanation and allows trying again (unlimited attempts; count attempts).

| Required lessons completed | Unlocked feature |
| --- | --- |
| `money` | Tasks (child side) and Virtual Wallet |
| `needs` **and** `saving` | Savings Goals |
| `spending` | Shop and Wish Requests (child side) |

- The parent side and the Family Account are **never locked**. Parents can create tasks and review requests at any time.
- Enforce locks **on the server**: locked child endpoints return `403` with `{ "code": "FEATURE_LOCKED", "requiredLessons": ["money"] }`. The UI also shows locks, but the server is authoritative.
- Child menu: a lock icon next to locked items. Opening a locked feature shows the **locked screen**: title “Tính năng đang bị khóa”, text `Hãy học xong "<tên bài>" để mở khóa <tính năng>.`, button “Đến bài học”.
- Child Home shows a lesson strip: `Bài học tài chính · N/4 bài`, button “Học ngay”.
- Unlock notice after a correct answer: “Đã mở khóa: …” (see mockup for exact wording). If only one of two required lessons is done, say which lesson is still needed.

### 5.3 Tasks
- Parent creates a task: title, reward (thousands of VNĐ ảo), child.
- Status flow: `ASSIGNED` (“Chưa hoàn thành”) → child submits → `SUBMITTED` (“Chờ xác nhận”) → parent confirms → `CONFIRMED` (“Đã hoàn thành”). Parent may also reject a submission, which returns it to `ASSIGNED`.
- The child can submit only when Tasks is unlocked (server-enforced).
- On confirm: append a `TASK_REWARD` ledger row (+reward), description `Thưởng: <task title>`, and show the toast `+20.000 VNĐ ảo vào ví của Minh`.

### 5.4 Virtual Wallet
- Shows the current balance and history, newest first, with signed amounts.
- Transaction types: `TASK_REWARD`, `ALLOWANCE`, `GOAL_DEPOSIT`, `PURCHASE`, `ADJUSTMENT`.
- “Total rewards given” (parent dashboard) = sum of `TASK_REWARD`.

### 5.5 Savings Goals
- Child creates a goal: name + target amount (VNĐ ảo).
- Button “Gửi thêm 10.000 ảo” moves 10.000 from the wallet into the goal: it appends a `GOAL_DEPOSIT` ledger row (−10.000) and increases the goal's saved amount. It is disabled if the balance is below 10.000 or the goal is complete.
- Goal progress = saved / target. When saved ≥ target, show “Chúc mừng! Bạn đã đạt mục tiêu.” and mark it achieved. No money leaves the system.
- The Goals page shows the note: “Đây là tiền ảo dùng để luyện tập thói quen tiết kiệm.”
- See open decision 14.1 for what happens after a goal is achieved.

### 5.6 Wish Requests (“Yêu cầu mua sắm”)
- The child picks an item from the Shop (item name + price) and sends a request. Status `PENDING` (“Chờ duyệt”).
- Parent approves or rejects (with an optional note). A rejected item can be re-sent (“Gửi lại yêu cầu”).
- **Approve** is allowed only if the child's balance ≥ price. If not, the Approve button is disabled with the notice “Có yêu cầu vượt quá số dư của con nên chưa thể duyệt.” On approve, append a `PURCHASE` ledger row (−price), description `Mua: <item>`.
- Child sees statuses: “Chờ duyệt”, “Đã duyệt”, “Đã từ chối”. The parent sees a red badge with the number of pending requests next to “Yêu cầu mua sắm”.
- The platform never places orders or processes payments.

> **🇻🇳 Tiếng Việt**
>
> **5.1 Tiền**
> - Đơn vị là **đồng ảo, "VNĐ ảo"**. Lưu tiền bằng số nguyên VND (`long`), không dùng số thực.
> - Mọi số tiền hiển thị đều có hậu tố **"VNĐ ảo"** (hoặc "ảo" trên nút nhỏ). Không màn hình nào được gợi ý đó là tiền thật.
> - Phần thưởng nhiệm vụ nhập theo **nghìn**: gõ `20` nghĩa là 20.000 VNĐ ảo.
> - Số dư **được tính từ sổ cái chỉ thêm, không sửa** (`wallet_transaction`). Không lưu số dư có thể sửa trực tiếp.
> - Mọi thao tác đổi tiền chạy trong một transaction của cơ sở dữ liệu và phải an toàn khi bấm hai lần (idempotent hoặc khóa dòng).
>
> **5.2 Bài học và mở khóa**
>
> Có bốn bài, mở **theo thứ tự**: 1) Tiền là gì? 2) Cần và Muốn 3) Tiết kiệm tiền 4) Chi tiêu thông minh.
>
> Một bài được mở khi nó là bài đầu hoặc bài trước đã hoàn thành. Một bài **hoàn thành khi bé trả lời đúng** câu hỏi của bài. Trả lời sai thì hiện giải thích và cho thử lại (không giới hạn số lần; có đếm số lần thử).
>
> | Bài cần hoàn thành | Tính năng được mở khóa |
> | --- | --- |
> | `money` | Nhiệm vụ (phía bé) và Ví tiền ảo |
> | `needs` **và** `saving` | Mục tiêu tiết kiệm |
> | `spending` | Cửa hàng và Yêu cầu mua sắm (phía bé) |
>
> - Phía phụ huynh và Tài khoản gia đình **không bao giờ bị khóa**. Phụ huynh tạo nhiệm vụ và duyệt yêu cầu bất cứ lúc nào.
> - Kiểm tra khóa **ở server**: các API bị khóa của bé trả về `403` kèm `FEATURE_LOCKED` và danh sách bài còn thiếu. Giao diện cũng hiển thị khóa, nhưng server mới là nơi quyết định.
> - Menu của bé: có biểu tượng ổ khóa cạnh mục bị khóa. Mở mục bị khóa sẽ ra **màn hình khóa**: tiêu đề "Tính năng đang bị khóa", dòng chữ yêu cầu học xong bài nào, nút "Đến bài học".
> - Trang chủ của bé có dải bài học: `Bài học tài chính · N/4 bài`, nút "Học ngay".
> - Thông báo sau khi trả lời đúng: "Đã mở khóa: …" (xem mockup để lấy chữ chính xác). Nếu mới xong một trong hai bài cần thiết thì nói rõ bài nào còn thiếu.
>
> **5.3 Nhiệm vụ**
> - Phụ huynh tạo nhiệm vụ: tên, phần thưởng (nghìn VNĐ ảo), bé nhận.
> - Luồng trạng thái: `ASSIGNED` ("Chưa hoàn thành") → bé gửi → `SUBMITTED` ("Chờ xác nhận") → phụ huynh xác nhận → `CONFIRMED` ("Đã hoàn thành"). Phụ huynh cũng có thể từ chối, nhiệm vụ quay về `ASSIGNED`.
> - Bé chỉ gửi được khi mục Nhiệm vụ đã mở khóa (server kiểm tra).
> - Khi xác nhận: thêm một dòng sổ cái `TASK_REWARD` (+phần thưởng), mô tả `Thưởng: <tên nhiệm vụ>`, và hiện thông báo `+20.000 VNĐ ảo vào ví của Minh`.
>
> **5.4 Ví tiền ảo**
> - Hiện số dư hiện tại và lịch sử, mới nhất ở trên, số tiền có dấu.
> - Loại giao dịch: `TASK_REWARD`, `ALLOWANCE`, `GOAL_DEPOSIT`, `PURCHASE`, `ADJUSTMENT`.
> - "Tổng thưởng đã trao" (trang phụ huynh) = tổng các dòng `TASK_REWARD`.
>
> **5.5 Mục tiêu tiết kiệm**
> - Bé tạo mục tiêu: tên + số tiền cần đạt (VNĐ ảo).
> - Nút "Gửi thêm 10.000 ảo" chuyển 10.000 từ ví vào mục tiêu: thêm dòng sổ cái `GOAL_DEPOSIT` (−10.000) và tăng số đã tiết kiệm. Nút bị tắt nếu số dư dưới 10.000 hoặc mục tiêu đã đủ.
> - Tiến độ = đã tiết kiệm / mục tiêu. Khi đã tiết kiệm ≥ mục tiêu thì hiện "Chúc mừng! Bạn đã đạt mục tiêu." và đánh dấu đã đạt. Không có tiền nào ra khỏi hệ thống.
> - Trang Mục tiêu tiết kiệm hiện ghi chú: "Đây là tiền ảo dùng để luyện tập thói quen tiết kiệm."
> - Việc xảy ra sau khi đạt mục tiêu: xem quyết định mở 14.1.
>
> **5.6 Yêu cầu mua sắm (Wish Requests)**
> - Bé chọn một món trong Cửa hàng (tên + giá) và gửi yêu cầu. Trạng thái `PENDING` ("Chờ duyệt").
> - Phụ huynh duyệt hoặc từ chối (có thể kèm ghi chú). Món bị từ chối có thể gửi lại ("Gửi lại yêu cầu").
> - **Duyệt** chỉ được khi số dư của bé ≥ giá. Nếu không đủ, nút Duyệt bị tắt kèm dòng "Có yêu cầu vượt quá số dư của con nên chưa thể duyệt." Khi duyệt, thêm dòng sổ cái `PURCHASE` (−giá), mô tả `Mua: <tên món>`.
> - Bé thấy các trạng thái: "Chờ duyệt", "Đã duyệt", "Đã từ chối". Phụ huynh thấy huy hiệu đỏ ghi số yêu cầu đang chờ cạnh mục "Yêu cầu mua sắm".
> - Nền tảng không bao giờ đặt hàng hay xử lý thanh toán.

## 6. Data model (logical; use Flyway migrations)

- `family(id, name, code, created_at)`
- `app_user(id, family_id, role, display_name, email, username, password_hash, avatar, created_at)`: `email` for parents; `username` for children (unique per family)
- `child_profile(user_id, age, grade)`
- `lesson(code, order_index, title_vi, title_en, content_json, quiz_json)`
- `feature_unlock_rule(feature, lesson_code)`: a feature is unlocked when **all** its lessons are completed
- `lesson_progress(child_id, lesson_code, attempts, completed_at)`
- `task(id, family_id, child_id, title, reward_vnd, status, created_at, submitted_at, confirmed_at)`
- `wallet_transaction(id, child_id, type, amount_vnd, description, ref_type, ref_id, created_at)`, append-only
- `savings_goal(id, child_id, name, target_vnd, opening_saved_vnd, icon, status, created_at)`: saved = `opening_saved_vnd` + sum of its deposits
- `shop_item(id, name, price_vnd, icon)`
- `wish_request(id, child_id, item_name, price_vnd, status, parent_note, created_at, decided_at)`

Add indexes on foreign keys and `(child_id, created_at)` for the ledger. Use optimistic locking or row locks around balance-changing operations.

> **🇻🇳 Tiếng Việt**
>
> - `family`: gia đình (có mã gia đình).
> - `app_user`: người dùng; `email` dùng cho phụ huynh, `username` dùng cho bé (duy nhất trong mỗi gia đình).
> - `child_profile`: tuổi, lớp của bé.
> - `lesson`: bài học (thứ tự, tên Việt/Anh, nội dung và câu đố dạng JSON).
> - `feature_unlock_rule`: tính năng nào cần bài nào; một tính năng mở khi **tất cả** bài của nó hoàn thành.
> - `lesson_progress`: tiến độ học (số lần thử, thời điểm hoàn thành).
> - `task`: nhiệm vụ (tên, phần thưởng, trạng thái, các mốc thời gian).
> - `wallet_transaction`: sổ cái ví, **chỉ thêm, không sửa**.
> - `savings_goal`: mục tiêu; số đã tiết kiệm = `opening_saved_vnd` (chỉ dùng cho dữ liệu mẫu) + tổng các lần gửi.
> - `shop_item`: món trong cửa hàng.
> - `wish_request`: yêu cầu mua sắm (trạng thái, ghi chú của phụ huynh).
>
> Thêm chỉ mục cho các khóa ngoại và cho `(child_id, created_at)` của sổ cái. Dùng khóa lạc quan hoặc khóa dòng quanh các thao tác đổi số dư.

## 7. REST API (prefix `/api`)

- Auth: `POST /auth/register-parent`, `POST /auth/login`, `POST /auth/child-login`, `GET /me`
- Children (parent): `GET/POST /children`, `PUT /children/{id}`
- Lessons (child): `GET /lessons` (with open/completed state), `GET /lessons/{code}`, `POST /lessons/{code}/answer` returns `{ correct, explanation, newlyUnlocked: [] }`
- Unlocks: `GET /me/unlocks` returns each feature with `unlocked` and `requiredLessons`
- Tasks: `GET/POST /tasks`, `POST /tasks/{id}/submit`, `/confirm`, `/reject`
- Wallet: `GET /wallet` (balance + history)
- Goals: `GET/POST /goals`, `POST /goals/{id}/deposit`
- Shop and requests: `GET /shop/items`, `GET/POST /wishes`, `POST /wishes/{id}/approve`, `/reject`
- Parent dashboard: `GET /parent/dashboard` (children count, total rewards, active goals, recent tasks, pending requests)

Return consistent error bodies `{ code, message }`. Validate all input.

> **🇻🇳 Tiếng Việt**
>
> - Xác thực: đăng ký phụ huynh, đăng nhập, đăng nhập của bé, `GET /me`.
> - Hồ sơ bé (phụ huynh): xem, tạo, sửa.
> - Bài học (bé): danh sách kèm trạng thái mở/hoàn thành, chi tiết bài, và `POST /lessons/{code}/answer` trả về đúng/sai, giải thích và danh sách tính năng vừa mở.
> - Mở khóa: `GET /me/unlocks` trả về từng tính năng đã mở chưa và bài còn thiếu.
> - Nhiệm vụ: xem, tạo, gửi, xác nhận, từ chối.
> - Ví: số dư + lịch sử.
> - Mục tiêu: xem, tạo, gửi tiền vào mục tiêu.
> - Cửa hàng và yêu cầu: danh sách món, danh sách và tạo yêu cầu, duyệt, từ chối.
> - Trang tổng quan phụ huynh: số bé, tổng thưởng, mục tiêu đang chạy, nhiệm vụ gần đây, yêu cầu đang chờ.
>
> Trả về lỗi theo một định dạng thống nhất `{ code, message }`. Kiểm tra dữ liệu đầu vào ở mọi API.

## 8. Screens and routes

Replicate the mockup's layout and copy. The mockup shows both roles side by side for demo purposes; the real app shows **one role per session**, desktop-first (≥1360 px) and usable on tablet/phone.

**Child:** Trang chủ (greeting, lesson strip, wallet and goal card, today's tasks, goal tiles, quick tiles), Nhiệm vụ, Ví tiền ảo, Mục tiêu tiết kiệm, Cửa hàng, Yêu cầu mua sắm, plus Bài học tài chính (list → lesson → quiz). Lessons are reached from the Home strip and from locked screens.

**Parent:** Trang chủ (3 stat cards, child list, recent tasks, wish requests table), Quản lý con, Nhiệm vụ (list + “Giao nhiệm vụ mới” form), Phần thưởng, Yêu cầu mua sắm (Duyệt / Từ chối), Báo cáo, Cài đặt. Follow the mockup for Phần thưởng, Báo cáo and Cài đặt; keep them simple.

Design tokens (colors, fonts, radius, shadows) must be **extracted from the mockup's CSS**, not invented. Provide empty, loading and error states for every list.

> **🇻🇳 Tiếng Việt**
>
> Làm giống bố cục và chữ trong mockup. Mockup hiển thị hai vai trò cạnh nhau chỉ để demo; **ứng dụng thật chỉ hiện một vai trò mỗi phiên**, ưu tiên màn hình rộng (từ 1360 px) và vẫn dùng được trên tablet và điện thoại.
>
> **Bé:** Trang chủ (lời chào, dải bài học, thẻ ví và mục tiêu, nhiệm vụ hôm nay, các ô mục tiêu, các lối tắt), Nhiệm vụ, Ví tiền ảo, Mục tiêu tiết kiệm, Cửa hàng, Yêu cầu mua sắm, cộng với Bài học tài chính (danh sách → bài học → câu đố). Vào bài học từ dải ở Trang chủ và từ các màn hình bị khóa.
>
> **Phụ huynh:** Trang chủ (3 thẻ thống kê, danh sách con, nhiệm vụ gần đây, bảng yêu cầu mua sắm), Quản lý con, Nhiệm vụ (danh sách + form "Giao nhiệm vụ mới"), Phần thưởng, Yêu cầu mua sắm (Duyệt / Từ chối), Báo cáo, Cài đặt. Phần thưởng, Báo cáo và Cài đặt làm theo mockup, giữ đơn giản.
>
> Màu, font, bo góc, đổ bóng phải **lấy từ CSS của mockup**, không tự nghĩ ra. Mọi danh sách đều có trạng thái trống, đang tải và lỗi.

## 9. Lesson content (seed data, Vietnamese)

Each lesson has a short explanation (two columns with items, plus a tip) and **one** multiple-choice question.

**1. Tiền là gì? / What Is Money?** (unlocks Tasks and Virtual Wallet)
- Mô tả: Hiểu tiền là gì và vì sao chúng ta cần đến tiền.
- Cột “Tiền dùng để”: Mua đồ cần thiết; Trao đổi hàng hóa; Để dành cho tương lai.
- Cột “Tiền đến từ đâu?”: Làm việc, làm nhiệm vụ; Tiền thưởng; Tiền tiêu vặt.
- Ghi nhớ: Tiền kiếm được nhờ nỗ lực. Hoàn thành nhiệm vụ thì phần thưởng mới vào ví!
- Câu hỏi: Trong Tỷ Phú Tí Hon, làm thế nào để nhận tiền thưởng vào ví?
  - A: Hoàn thành nhiệm vụ và chờ bố mẹ xác nhận (**đúng**)
  - B: Chờ tiền tự động rơi vào ví
- Đúng: Chính xác! Làm xong nhiệm vụ, bố mẹ xác nhận thì thưởng mới vào ví.
- Sai: Chưa đúng. Tiền thưởng chỉ có khi bạn hoàn thành nhiệm vụ nhé!

**2. Cần và Muốn / Needs vs. Wants** (with lesson 3, unlocks Savings Goals)
- Mô tả: Phân biệt thứ cần có và thứ chỉ muốn có.
- Cột “Needs”: Thức ăn; Nước uống; Đồ dùng học tập cần thiết.
- Cột “Wants”: Đồ chơi mới; Trò chơi điện tử.
- Ghi nhớ: Hỏi mình trước khi mua: “Nếu thiếu món này, mình có còn sống và học tập tốt không?”
- Câu hỏi: Bạn đã có một chiếc balô vẫn sử dụng tốt, nhưng thấy một chiếc balô mới rất đẹp. Mua chiếc balô mới thuộc trường hợp nào?
  - A: Need (Thứ cần có)
  - B: Want (Thứ muốn có) (**đúng**)
- Đúng: Chính xác! Vì balô cũ vẫn dùng tốt nên mua mới chỉ là mong muốn.
- Sai: Chưa đúng rồi. Mua thêm khi đã có balô tốt là mong muốn nhé!

**3. Tiết kiệm tiền / Saving Money** (with lesson 2, unlocks Savings Goals)
- Mô tả: Để dành từng chút một cho mục tiêu của bạn.
- Cột “Nên làm”: Đặt mục tiêu rõ ràng; Để dành một phần mỗi lần nhận tiền; Chờ đủ tiền rồi mới mua.
- Cột “Nên tránh”: Tiêu hết ngay khi có tiền; Mua theo cảm hứng.
- Ghi nhớ: Mục tiêu 500.000 chia ra từng phần nhỏ sẽ dễ đạt hơn nhiều!
- Câu hỏi: Bạn muốn mua món đồ giá 500.000 và mỗi tuần nhận 100.000. Cách nào tốt nhất?
  - A: Tiêu hết 100.000 mỗi tuần vào đồ ăn vặt
  - B: Để dành một phần mỗi tuần cho đến khi đủ tiền (**đúng**)
- Đúng: Chính xác! Để dành đều đặn là cách nhanh nhất tới mục tiêu.
- Sai: Chưa đúng. Tiêu hết ngay thì sẽ không bao giờ đủ tiền nhé!

**4. Chi tiêu thông minh / Smart Spending** (unlocks Shop and Wish Requests)
- Mô tả: Chi tiêu khôn ngoan, mua đúng thứ đáng mua.
- Cột “Hãy tự hỏi”: Mình có thật sự cần không?; Giá có hợp lý không?; Mình đã đủ tiền chưa?
- Cột “Hãy nhớ”: Xin phép bố mẹ trước; So sánh trước khi chọn.
- Ghi nhớ: Mua ít nhưng đúng thứ cần còn hơn mua nhiều rồi hối tiếc.
- Câu hỏi: Trước khi gửi yêu cầu mua một món đồ, bạn nên làm gì?
  - A: Gửi ngay khi thấy thích
  - B: Nghĩ xem có cần và đủ tiền không, rồi mới xin bố mẹ (**đúng**)
- Đúng: Chính xác! Cân nhắc kỹ rồi mới xin bố mẹ là chi tiêu thông minh.
- Sai: Chưa đúng. Hãy cân nhắc trước khi xin mua nhé!

> **🇻🇳 Tiếng Việt**
>
> Nội dung bài học ở trên đã viết sẵn bằng tiếng Việt nên không cần dịch lại. Mỗi bài gồm một phần giải thích ngắn (hai cột kèm lời nhắc ghi nhớ) và **một** câu hỏi trắc nghiệm; đáp án đúng được đánh dấu **đúng**. Đoạn "Đúng" là lời phản hồi khi trả lời đúng, đoạn "Sai" là lời phản hồi khi trả lời sai.

## 10. Demo seed data

Seed a demo family so the app matches the mockup on first run:

- Parent: **Chị Lan**. Child: **Minh**, 8 tuổi, lớp 3. Provide demo logins in the README.
- Lesson progress: **none completed** (all features start locked).
- Wallet balance **150.000**. Total rewards given **1.250.000**. Seed earlier ledger rows (including an opening adjustment if needed) so both numbers are true. The latest history rows: Thưởng: Giúp mẹ nấu ăn +30.000; Thưởng: Dọn dẹp phòng ngủ +20.000; Tiền tiêu vặt hằng tuần +100.000.
- Tasks: Dọn dẹp phòng ngủ (20) `CONFIRMED`; Giúp mẹ nấu ăn (30) `CONFIRMED`; Tưới cây (15) `ASSIGNED`.
- Goals: Mua xe đồ chơi 300.000 / 500.000; Mua tai nghe 100.000 / 1.000.000.
- Shop: Bộ lego 120.000; Xe đồ chơi 500.000; Tai nghe 350.000; Áo thun 150.000; Truyện tranh 45.000; Bộ bút màu 60.000.
- Wish requests: Bộ lego `PENDING`; Tai nghe `APPROVED`; Áo thun `REJECTED`.
- Provide a command or endpoint (dev profile only) to **reset the demo data** quickly.

> **🇻🇳 Tiếng Việt**
>
> Nạp sẵn một gia đình demo để ứng dụng khớp mockup ngay lần chạy đầu:
> - Phụ huynh **Chị Lan**; bé **Minh**, 8 tuổi, lớp 3. README có tài khoản đăng nhập demo.
> - Tiến độ bài học: **chưa bài nào hoàn thành** (mọi tính năng bắt đầu ở trạng thái khóa).
> - Số dư ví **150.000**; tổng thưởng đã trao **1.250.000**. Nạp thêm các dòng sổ cái cũ (kể cả một dòng điều chỉnh đầu kỳ nếu cần) để cả hai con số đều đúng. Ba dòng lịch sử mới nhất: Thưởng: Giúp mẹ nấu ăn +30.000; Thưởng: Dọn dẹp phòng ngủ +20.000; Tiền tiêu vặt hằng tuần +100.000.
> - Nhiệm vụ: Dọn dẹp phòng ngủ (20) đã xác nhận; Giúp mẹ nấu ăn (30) đã xác nhận; Tưới cây (15) chưa hoàn thành.
> - Mục tiêu: Mua xe đồ chơi 300.000 / 500.000; Mua tai nghe 100.000 / 1.000.000.
> - Cửa hàng: Bộ lego 120.000; Xe đồ chơi 500.000; Tai nghe 350.000; Áo thun 150.000; Truyện tranh 45.000; Bộ bút màu 60.000.
> - Yêu cầu mua sắm: Bộ lego đang chờ duyệt; Tai nghe đã duyệt; Áo thun đã từ chối.
> - Có một lệnh hoặc endpoint (chỉ ở profile dev) để **đặt lại dữ liệu demo** nhanh.

## 11. Acceptance tests (write them as Playwright scenarios)

Starting from the seed, with the child's balance at 150.000:

1. Child opens “Nhiệm vụ”: sees the locked screen. Wallet, Goals, Shop, Requests are locked too.
2. Child answers lesson 1 wrongly: sees feedback and can retry. Answers correctly: “Đã mở khóa: Nhiệm vụ kiếm tiền và Ví tiền ảo”. Tasks and Wallet are open; Goals and Shop are still locked. Lesson 2 is now open, lessons 3 and 4 are not.
3. Parent creates the task `Đọc sách 20 phút` with reward `20`. Child submits it: status “Chờ xác nhận”. Parent confirms: **balance 170.000**, total rewards given **1.270.000**.
4. Child completes lesson 2: Goals still locked. Completes lesson 3: Goals unlocked.
5. Child creates the goal `Mua bộ bút màu` with target `200000` and sends 10.000 twice: goal shows **20.000 / 200.000 (10%)**, balance **150.000**, 3 goals in total.
6. Child completes lesson 4: Shop and Requests unlocked.
7. Child sends a request for `Truyện tranh` (45.000). Parent's badge shows 2 pending requests.
8. Parent approves Truyện tranh: balance **105.000** and a history row `Mua: Truyện tranh` −45.000. Parent rejects Bộ lego (its Approve button is disabled because 120.000 > 105.000).
9. API tests: every locked endpoint returns `403 FEATURE_LOCKED` before the lesson is completed; a child cannot read another family's data; confirming the same task twice adds the reward once; two simultaneous approvals cannot take the balance below zero.

Unit-test the ledger balance and the unlock rules separately.

> **🇻🇳 Tiếng Việt**
>
> Viết thành các kịch bản Playwright. Bắt đầu từ dữ liệu mẫu, số dư của bé là 150.000:
>
> 1. Bé mở "Nhiệm vụ": thấy màn hình khóa. Ví, Mục tiêu, Cửa hàng, Yêu cầu cũng đang khóa.
> 2. Bé trả lời sai bài 1: thấy phản hồi và thử lại được. Trả lời đúng: hiện "Đã mở khóa: Nhiệm vụ kiếm tiền và Ví tiền ảo". Nhiệm vụ và Ví đã mở; Mục tiêu và Cửa hàng vẫn khóa. Bài 2 đã mở, bài 3 và 4 chưa.
> 3. Phụ huynh tạo nhiệm vụ `Đọc sách 20 phút` với phần thưởng `20`. Bé gửi: trạng thái "Chờ xác nhận". Phụ huynh xác nhận: **số dư 170.000**, tổng thưởng đã trao **1.270.000**.
> 4. Bé hoàn thành bài 2: Mục tiêu vẫn khóa. Hoàn thành bài 3: Mục tiêu mở.
> 5. Bé tạo mục tiêu `Mua bộ bút màu` với số tiền `200000` và gửi 10.000 hai lần: mục tiêu hiện **20.000 / 200.000 (10%)**, số dư **150.000**, tổng cộng 3 mục tiêu.
> 6. Bé hoàn thành bài 4: Cửa hàng và Yêu cầu mua sắm mở.
> 7. Bé gửi yêu cầu `Truyện tranh` (45.000). Huy hiệu bên phụ huynh hiện 2 yêu cầu đang chờ.
> 8. Phụ huynh duyệt Truyện tranh: số dư **105.000** và có dòng lịch sử `Mua: Truyện tranh` −45.000. Phụ huynh từ chối Bộ lego (nút Duyệt bị tắt vì 120.000 > 105.000).
> 9. Kiểm thử API: mọi endpoint bị khóa trả về `403 FEATURE_LOCKED` trước khi hoàn thành bài; bé không đọc được dữ liệu gia đình khác; xác nhận cùng một nhiệm vụ hai lần chỉ cộng thưởng một lần; hai lần duyệt đồng thời không thể làm số dư xuống dưới 0.
>
> Kiểm thử đơn vị (unit test) riêng cho phần tính số dư và luật mở khóa.

## 12. Build phases

Stop after each phase, run all tests, and summarize. Do not continue without approval.

- **Phase 0: Setup.** Repo layout, Docker Compose (SQL Server, backend, frontend), Flyway baseline, health endpoint, linting, CI-ready scripts, README skeleton, `.env.example`. *Done when:* `docker compose up` shows a blank frontend talking to the backend health endpoint.
- **Phase 1: Auth, family, shell.** Parent register/login, child profile creation and child login, role-based routing, the layout shell and design tokens from the mockup (sidebars, header, cards). *Done when:* both roles log in and see an empty shell in the mockup style.
- **Phase 2: Lessons and unlocking.** Lesson seed, answer endpoint, unlock engine, `GET /me/unlocks`, locked screens, lesson/quiz screens, Home strip. *Done when:* acceptance steps 1–2 and 4 pass.
- **Phase 3: Tasks and wallet.** Task CRUD and status flow, ledger, wallet screen, parent confirm. *Done when:* step 3 passes.
- **Phase 4: Savings Goals.** *Done when:* step 5 passes.
- **Phase 5: Shop and Wish Requests.** *Done when:* steps 6–8 pass.
- **Phase 6: Parent pages and polish.** Parent Home, Quản lý con, Phần thưởng, Báo cáo, Cài đặt, empty/error states, responsive pass, accessibility pass. *Done when:* all screens in section 8 exist.
- **Phase 7: Deploy and demo.** Deployment instructions, demo seed and reset, README demo script. *Done when:* a public URL works with the demo accounts and the full acceptance suite passes against it.

> **🇻🇳 Tiếng Việt**
>
> Sau mỗi phase, dừng lại, chạy toàn bộ test và tóm tắt. Không làm tiếp nếu chưa được duyệt.
>
> - **Phase 0: Khởi tạo.** Cấu trúc repo, Docker Compose (SQL Server, backend, frontend), Flyway nền, endpoint kiểm tra sống, linting, script cho CI, khung README, `.env.example`. *Xong khi:* `docker compose up` hiện giao diện trống nói chuyện được với backend.
> - **Phase 1: Đăng nhập, gia đình, khung giao diện.** Đăng ký/đăng nhập phụ huynh, tạo hồ sơ bé và bé đăng nhập, điều hướng theo vai trò, khung giao diện và design token lấy từ mockup (thanh bên, tiêu đề, thẻ). *Xong khi:* cả hai vai trò đăng nhập được và thấy khung trống đúng kiểu mockup.
> - **Phase 2: Bài học và mở khóa.** Dữ liệu bài học, API trả lời, bộ máy mở khóa, `GET /me/unlocks`, màn hình khóa, màn hình bài học/câu đố, dải ở Trang chủ. *Xong khi:* các bước nghiệm thu 1–2 và 4 đạt.
> - **Phase 3: Nhiệm vụ và ví.** CRUD nhiệm vụ, luồng trạng thái, sổ cái, màn hình ví, phụ huynh xác nhận. *Xong khi:* bước 3 đạt.
> - **Phase 4: Mục tiêu tiết kiệm.** *Xong khi:* bước 5 đạt.
> - **Phase 5: Cửa hàng và yêu cầu mua sắm.** *Xong khi:* các bước 6–8 đạt.
> - **Phase 6: Trang phụ huynh và hoàn thiện.** Trang chủ phụ huynh, Quản lý con, Phần thưởng, Báo cáo, Cài đặt, trạng thái trống/lỗi, rà soát responsive và khả năng truy cập. *Xong khi:* có đủ mọi màn hình ở mục 8.
> - **Phase 7: Deploy và demo.** Hướng dẫn deploy, dữ liệu demo và cách đặt lại, kịch bản demo trong README. *Xong khi:* có link công khai chạy được với tài khoản demo và bộ kiểm thử nghiệm thu đạt trên link đó.

## 13. Quality and security standards

- Keep business rules in one service layer on the backend; controllers stay thin.
- All user-visible strings live in one Vietnamese message file in the frontend.
- Never expose secrets; keep them in environment variables. Configure CORS to the known frontend origin only.
- Validate input on both sides. Use parameterized queries only (JPA).
- Accessibility: labels on inputs, keyboard navigation, sufficient contrast, `aria-live` for toasts.
- Commit in small steps with clear messages. Keep the README accurate after each phase.

> **🇻🇳 Tiếng Việt**
>
> - Đặt luật nghiệp vụ trong một tầng service ở backend; controller chỉ mỏng.
> - Mọi chữ người dùng nhìn thấy nằm trong một file thông điệp tiếng Việt ở frontend.
> - Không để lộ bí mật; để trong biến môi trường. CORS chỉ cho phép đúng địa chỉ frontend.
> - Kiểm tra dữ liệu ở cả hai phía. Chỉ dùng truy vấn có tham số (JPA).
> - Truy cập được: có nhãn cho ô nhập, dùng được bằng bàn phím, đủ tương phản, dùng `aria-live` cho thông báo.
> - Commit nhỏ, thông điệp rõ. Cập nhật README sau mỗi phase.

## 14. Open decisions (use the stated default, do not invent more)

1. **After a goal is achieved:** default is to mark it achieved, show the congratulations text and the reminder “Hãy nói với bố mẹ nhé!”. No new status or flow. The team may add a parent-approval flow later; keep the code easy to extend.
2. **Children per family:** the schema supports many; the MVP UI manages **one child** (keep the “Thêm con” button from the mockup disabled or hidden).
3. **Task rejection by parent:** implemented as described in 5.3.
4. **Lesson retake:** completed lessons can be re-read, which does not change progress.
5. **Naming:** use “Wish Requests” in English code and docs, “Yêu cầu mua sắm” in the Vietnamese UI.

> **🇻🇳 Tiếng Việt**
>
> Dùng đúng mặc định ghi sẵn, không tự bịa thêm:
> 1. **Sau khi đạt mục tiêu:** mặc định là đánh dấu đã đạt, hiện lời chúc mừng và lời nhắc "Hãy nói với bố mẹ nhé!". Không thêm trạng thái hay luồng mới. Nhóm có thể thêm luồng phụ huynh duyệt sau này; hãy giữ code dễ mở rộng.
> 2. **Số bé mỗi gia đình:** cơ sở dữ liệu hỗ trợ nhiều bé; giao diện MVP chỉ quản lý **một bé** (nút "Thêm con" trong mockup tắt hoặc ẩn).
> 3. **Phụ huynh từ chối nhiệm vụ:** làm như mô tả ở 5.3.
> 4. **Học lại bài:** bài đã hoàn thành vẫn đọc lại được; không làm thay đổi tiến độ.
> 5. **Tên gọi:** dùng "Wish Requests" trong code và tài liệu tiếng Anh, "Yêu cầu mua sắm" trên giao diện tiếng Việt.
