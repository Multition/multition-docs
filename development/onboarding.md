# Developer Onboarding

## Prerequisites

- Git và tài khoản có quyền đọc các repo trong organization.
- Node.js 24, npm 11.
- Docker Desktop với Compose v2.
- Expo Go hoặc Android/iOS simulator nếu làm mobile.

## Clone

```bash
mkdir multition-workspace
cd multition-workspace
git clone https://github.com/Multition/multition-infra.git
./multition-infra/scripts/clone-all.sh
```

Mở `multition-infra/Multition.code-workspace` bằng VS Code.

## Install

```bash
cd multition-api && npm ci
cd ../multition-web && npm ci
cd ../multition-mobile && npm ci
cd ..
```

Copy `.env.example` thành `.env` tại `multition-infra`, `multition-api` và
`multition-mobile`. Giữ các file `.env` ở local.

## Start

```bash
cd multition-infra
docker compose -f compose.dev.yaml up -d postgres
```

Chạy API, landing page và ứng dụng mobile ở các terminal riêng theo README của từng repo.

## Before opening a pull request

- Mobile: `npm run typecheck && npm run lint`.
- Web: `npm run lint && npm run typecheck && npm run build`.
- API: `npm run db:generate && npm run typecheck && npm test && npm run build`.
- Contracts (trong API repo): chạy `npm run contracts:check` sau khi sinh Prisma Client. Lệnh kiểm tra đặc tả MVP lẫn bản xuất từ NestJS. Commit spec và generated types nếu thay đổi.
- Infra: `docker compose -f compose.dev.yaml config --quiet`.

Feature thay đổi endpoint hoặc payload cần review `openapi/mvp-v1.yaml` và DTO cùng pull request ở repo API.
Chạy `npm run contracts:sync` tại API repo để cập nhật `mvp-v1.d.ts` và `core-api.d.ts` khi repo mobile nằm bên cạnh.
Repo mobile commit hai snapshot để clone riêng và kiểm tra độc lập. Dùng `mvp-v1.d.ts` khi làm UI với mock và thay bằng API chạy thật sau khi endpoint sẵn sàng.

## Làm việc hằng ngày

Vào đúng repo mình phụ trách trước khi chạy Git:

```bash
cd multition-mobile
git switch main
git pull --ff-only
git switch -c feat/your-feature
# Sửa code, chạy kiểm tra theo README.
git add path/to/changed-file
git commit -m "feat: describe your change"
git push -u origin feat/your-feature
```

Mở pull request từ nhánh feature vào `main`, nhờ thành viên khác review và kiểm
tra CI trước khi merge. Issue thuộc repo thực hiện công việc; GitHub Project ở
Organization có thể gom các issue của cả năm repo. Thư mục cha dùng để mở workspace.

Xem [phân công và đầu ra bàn giao](assignment-3-handoff.md) và [kiến trúc và quy trình release](../architecture/assignment-3.md) trước khi triển khai Assignment 3.
