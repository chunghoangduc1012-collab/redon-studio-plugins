# Red-On Studio · plugin cho agent AI

Tạo ảnh, video, giọng nói AI (Seedance, Veo, Grok Imagine, Nano Banana, Kling…) ngay trong Claude Code, Gemini CLI, Cursor, Antigravity, Codex… qua máy chủ MCP của [Red-On Studio](https://redonstudio.vn). Trả bằng ví VND, mỗi kết nối có hạn mức chi mỗi ngày.

- Máy chủ MCP (Streamable HTTP): `https://api.redonstudio.vn/mcp`
- Đăng nhập: khoá API (`Authorization: Bearer rd_live_…`) hoặc OAuth 2.1
- Hướng dẫn đầy đủ cho từng agent: https://redonstudio.vn/#mcp

## 1. Lấy khoá API

Vào https://redonstudio.vn/#mcp, đăng nhập, bấm **Tạo khoá**. Lưu vào biến môi trường (thêm vào `~/.zshrc` hoặc `~/.bashrc`):

```bash
export REDON_API_KEY=rd_live_...
```

## 2. Cài

### Claude Code

```
/plugin marketplace add chunghoangduc1012-collab/redon-studio-plugins
/plugin install redon-studio@redon-studio
```

Khởi động lại Claude Code, gõ `/mcp` để thấy `redon-studio` đã kết nối. Plugin kèm kỹ năng chọn model, báo giá trước khi tạo, giữ nhân vật qua ảnh tham chiếu.

### Gemini CLI

```bash
gemini extensions install https://github.com/chunghoangduc1012-collab/redon-studio-plugins
```

### Cursor · Antigravity · Codex

Cài MCP theo hướng dẫn ở https://redonstudio.vn/#mcp (Cursor có nút cài 1 chạm), rồi chép quy tắc trong thư mục [`rules/`](rules) vào gốc dự án:

| Agent | File |
|---|---|
| Cursor | `rules/.cursor/rules/redon-studio.mdc` → `.cursor/rules/` |
| Antigravity | `rules/.agent/rules/redon-studio.md` → `.agent/rules/` |
| Codex và agent đọc `AGENTS.md` | `rules/AGENTS.md` → `AGENTS.md` |

### ChatGPT · Claude.ai

Không cần plugin: thêm connector với địa chỉ `https://api.redonstudio.vn/mcp`, đăng nhập Red-On Studio và bấm **Cho phép**. Chi tiết ở https://redonstudio.vn/#mcp.

## Công cụ MCP

| Công cụ | Việc |
|---|---|
| `redon_list_models` | Tìm model theo loại (ảnh / video / giọng nói) và tên |
| `redon_get_model` | Tham số của một model |
| `redon_estimate` | Báo giá chính xác, chưa trừ tiền |
| `redon_create` | Tạo đơn (trừ ví, trong hạn mức) |
| `redon_get_generation` | Trạng thái và link kết quả |
| `redon_list_generations` | Các đơn gần đây |
| `redon_get_account` | Số dư và hạn mức còn lại hôm nay |
| `redon_upload_image` | Tải ảnh trên máy lên làm ảnh tham chiếu |

## An toàn

- Không đưa khoá API vào mã nguồn hay commit. Ngắt kết nối hoặc đổi hạn mức bất cứ lúc nào ở https://redonstudio.vn/#mcp.
- Vượt hạn mức ngày thì agent dừng, không trừ thêm. Đơn lỗi được hoàn tiền tự động.
