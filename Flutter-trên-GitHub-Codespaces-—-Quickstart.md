## Setup (1 lần)
 
`.devcontainer/devcontainer.json` đặt ở **gốc repo**:
 
```json
{
  "name": "flutter-dev",
  "image": "ghcr.io/cirruslabs/flutter:stable",
  "workspaceFolder": "/workspaces/${localWorkspaceFolderBasename}/student_deadline_manager",
  "runArgs": ["-p", "8080:8080"],
  "forwardPorts": [8080],
  "postCreateCommand": "cd student_deadline_manager && flutter pub get",
  "remoteUser": "root"
}
```
 
Commit + push. Codespaces chỉ tự nhận file này khi nó nằm ở **gốc repo**, không phải trong thư mục con.
 
## Dùng hàng ngày
 
1. GitHub repo → **Code** → tab **Codespaces** → **Create codespace on main**
2. Terminal tự mở sẵn đúng thư mục project, chạy thẳng:
```bash
   flutter doctor -v
   flutter run -d web-server --web-port=8080 --web-hostname=0.0.0.0
```
3. Vào tab **Ports** (cạnh Terminal) → mở link preview port 8080
## Lưu ý
 
- Không gõ lệnh `devcontainer` bên trong Codespaces — chỉ chạy thẳng `flutter ...`
- Sửa `.devcontainer` xong phải **xóa codespace cũ, tạo lại** — sửa file không áp dụng lên container đang chạy
- Nếu tạo Codespace mà không thấy Flutter → kiểm tra `.devcontainer` có đúng ở gốc repo không