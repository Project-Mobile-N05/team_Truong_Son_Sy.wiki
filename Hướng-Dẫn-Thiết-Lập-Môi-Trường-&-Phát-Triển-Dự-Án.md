# Hướng Dẫn Thiết Lập Môi Trường & Phát Triển Dự Án

Trang Wiki này hướng dẫn chi tiết các bước thiết lập môi trường phát triển ứng dụng bằng **Devcontainer**, giúp tất cả thành viên chạy đồng bộ một phiên bản Flutter/Node.js và tránh lỗi xung đột hệ thống.

## 1\. Yêu Cầu Tiền Đề (Prerequisites)

Trước khi bắt đầu, máy tính cá nhân của bạn cần cài đặt:

* **Docker Desktop** (Đã mở và đang chạy).  
* **Visual Studio Code** (VS Code).  
* Extension VS Code: **Dev Containers** (ms-vscode-remote.remote-containers).

## 2\. Hướng Dẫn Mở Dự Án Với Devcontainer

### Cách 1: Chạy trên máy cá nhân (Local VS Code)

> 1. Clone repository về máy:  
>    Bash  
>    git clone [https://github.com/Project-Mobile-N05/team_Truong_Son_Sy](https://github.com/Project-Mobile-N05/team_Truong_Son_Sy)  
>    cd team\_Truong\_Son\_Sy

> 2. Mở thư mục dự án bằng VS Code:  
>    Bash  
>    code .

> 3. Khi VS Code hiển thị thông báo góc dưới bên phải: *"Reopen in Container"*, nhấn vào đó.  
>    *(Hoặc bấm F1 \-\> gõ chọn Dev Containers: Reopen in Container)*.  
> 4. Chờ Docker build và tải xong môi trường. Khi hoàn tất, Terminal của VS Code đã sẵn sàng lệnh flutter và node.

### Cách 2: Chạy trực tiếp trên GitHub Codespaces

> 1. Tại giao diện Repo trên GitHub, bấm nút **Code** \-\> Chọn tab **Codespaces** \-\> **Create codespace on main**.  
> 2. GitHub sẽ tự động đọc cấu hình .devcontainer/devcontainer.json và dựng môi trường trên Cloud.

## 3\. Các Lệnh Thường Dùng (Commands)

Sau khi Devcontainer khởi chạy thành công, chạy các lệnh sau tại thư mục ứng dụng:

> Bash  
> \# Di chuyển vào thư mục dự án  
> cd team\_Truong\_Son\_Sy

> \# Tải các thư viện/package của Flutter  
> flutter pub get

> \# Kiểm tra tình trạng môi trường  
> flutter doctor

> \# Chạy ứng dụng (trên Web hoặc Emulator)  
> flutter run

## 4\. Quy Định Commit Code (Git Rules)

Để giữ Repository sạch và tránh xung đột code, tất cả thành viên **tuyệt đối tuân thủ**:

* **KHÔNG commit node\_modules/** hoặc thư mục build/ lên GitHub.  
* Đảm bảo file .gitignore luôn có các dòng:  
>  Đoạn mã  
>  node\_modules/  
>  .npm/  
>  .dart\_tool/  
>  build/

* **Quy trình đẩy code:**  
>  Bash  
>  git checkout \-b feature/ten-tinh-nang  \# Tạo nhánh riêng  
>  git add .  
>  git commit \-m "Feat: mo ta tinh nang"  
>  git push origin feature/ten-tinh-nang  \# Tạo Pull Request trên GitHub
