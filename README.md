# Bài 4 — Tích hợp CI/CD tự động pull image từ GHCR

- [Workflow nộp bài](.github/workflows/ci.yml)
- [Lượt chạy thành công trên GitHub Actions](https://github.com/pgtrunghd/bai-4-ghcr/actions/runs/50574762828)

Job `verify` hoàn thành trong **12 giây**. GitHub Actions hiển thị **21 giây** cho toàn bộ lượt chạy.

![GitHub Actions hiển thị job verify thành công trong 12 giây](BAI-4-Actions-verify-12s.png)

Workflow đăng nhập GHCR bằng `secrets.GITHUB_TOKEN` và `GITHUB_ACTOR` với quyền `packages: read`. Workflow chuẩn hóa namespace về chữ thường và kéo image `ghcr.io/pgtrunghd/payment-service:1.0.0` đã build ở Bài 3.

Runner GitHub-hosted ARM64 khớp với kiến trúc image. Workflow chạy container ở chế độ nền, xác minh ứng dụng phản hồi HTTP rồi dọn container. Package là Public và workflow vẫn thực hiện bước đăng nhập trước khi pull.

[Tài liệu GitHub về Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
