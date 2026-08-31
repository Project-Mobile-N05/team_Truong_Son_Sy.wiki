<html><head></head><body><h1>Setup môi trường Flutter trên NixOS (Native + Devcontainer + Codespaces)</h1>
<p>Wiki nội bộ ghi lại cách setup dev environment cho Flutter trên NixOS, dùng cho project <code>student_deadline_manager</code> (repo <code>team_Truong_Son_Sy</code>).</p>
<hr>
<h2>1. Cài Flutter trực tiếp trên NixOS (native)</h2>
<h3>1.1. Thêm package vào configuration.nix</h3>
<pre><code class="language-nix">environment.systemPackages = with pkgs; [
  flutter
  jdk17          # cần cho Android build
  pkg-config     # cần để link thư viện hệ thống khi build Linux desktop
  gtk3           # cần nếu build `flutter build linux` (thiếu sẽ lỗi "gtk+-3.0 not found")
  google-chrome  # cần cho `flutter run -d chrome`
  android-studio # chỉ cần nếu build Android
];

nixpkgs.config.allowUnfree = true;  # bắt buộc vì google-chrome, android-studio là unfree
</code></pre>
<p>Rebuild:</p>
<pre><code class="language-bash">sudo nixos-rebuild switch
</code></pre>
<h3>1.2. Set biến môi trường cho Chrome</h3>
<pre><code class="language-nix">environment.variables = {
  CHROME_EXECUTABLE = "${pkgs.google-chrome}/bin/google-chrome-stable";
};
</code></pre>
<p><strong>Lưu ý quan trọng:</strong> <code>environment.variables</code> chỉ được nạp vào session mới qua PAM login (<code>/etc/set-environment</code>). Mở terminal mới trong cùng session <strong>không đủ</strong> — phải <strong>logout/login lại hoặc reboot</strong> để biến này có hiệu lực.</p>
<p>Kiểm tra biến đã set đúng trong config chưa (không cần login lại):</p>
<pre><code class="language-bash">grep CHROME_EXECUTABLE /etc/set-environment
</code></pre>
<h3>1.3. Kiểm tra</h3>
<pre><code class="language-bash">flutter doctor -v
</code></pre>
<p>Các mục nên thấy <code>✓</code>: Flutter, Chrome, Linux toolchain, Connected device.</p>
<hr>
<h2>2. Vấn đề version Dart trên nixpkgs</h2>
<p><code>nixpkgs</code> là kho package "đóng băng" theo channel (ví dụ <code>25.11 stable</code>), không cập nhật realtime theo release Flutter/Dart upstream. Nếu <code>pubspec.yaml</code> yêu cầu SDK mới hơn bản có trên nixpkgs (ví dụ <code>sdk: ^3.13.1</code> trong khi nixpkgs chỉ có Dart 3.10.1), sẽ gặp lỗi:</p>
<pre><code>Because &lt;project&gt; requires SDK version ^3.13.1, version solving failed.
</code></pre>
<p><strong>Cách xử lý:</strong></p>
<ul>
<li>Hạ constraint trong <code>pubspec.yaml</code> xuống khớp bản đang có (nhanh, không cần đổi hệ thống), hoặc</li>
<li>Dùng <strong>devcontainer</strong> với image Flutter cập nhật thường xuyên hơn (xem phần 3).</li>
</ul>
<p>Nếu code dùng cú pháp ngôn ngữ mới (ví dụ <em>dot shorthand</em> <code>.fromSeed(...)</code>) mà SDK hiện tại chưa hỗ trợ ổn định, sửa về cú pháp đầy đủ:</p>
<pre><code class="language-dart">// Thay vì:
colorScheme: .fromSeed(seedColor: Colors.deepPurple),
// Viết:
colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple),
</code></pre>
<hr>
<h2>3. Setup Devcontainer (local, chạy qua CLI + Neovim)</h2>
<p>Devcontainer giúp có Flutter/Dart bản mới hơn nixpkgs, cô lập môi trường, không phụ thuộc channel NixOS.</p>
<h3>3.1. Cài devcontainer CLI (qua nixpkgs, không dùng npm global)</h3>
<pre><code class="language-nix">environment.systemPackages = with pkgs; [
  ...
  devcontainer
];
</code></pre>
<pre><code class="language-bash">sudo nixos-rebuild switch
devcontainer --version
</code></pre>
<blockquote>
<p>Tránh <code>npm install -g</code> trên NixOS — <code>/nix/store</code> read-only nên sẽ lỗi <code>ENOENT</code>. Nếu cần cài npm global vì lý do khác, phải đổi prefix: <code>npm config set prefix ~/.npm-global</code> rồi thêm vào <code>PATH</code>.</p>
</blockquote>
<h3>3.2. File <code>.devcontainer/devcontainer.json</code></h3>
<p>Đặt ở <strong>gốc repo</strong> (không phải trong thư mục con project) để GitHub Codespaces tự nhận diện mà không cần chọn config thủ công:</p>
<pre><code class="language-json">{
  "name": "flutter-dev",
  "image": "ghcr.io/cirruslabs/flutter:stable",
  "workspaceFolder": "/workspaces/${localWorkspaceFolderBasename}/student_deadline_manager",
  "runArgs": ["-p", "8080:8080"],
  "forwardPorts": [8080],
  "postCreateCommand": "cd student_deadline_manager &amp;&amp; flutter pub get",
  "remoteUser": "root"
}
</code></pre>
<p><strong>Vì sao dùng image <code>ghcr.io/cirruslabs/flutter:stable</code>:</strong> image cộng đồng này cập nhật theo Flutter/Dart stable mới hơn nixpkgs, tránh vấn đề version cũ ở mục 2.</p>
<p><strong>Vì sao <code>runArgs: ["-p", "8080:8080"]</code>:</strong> field <code>forwardPorts</code> chỉ tự hoạt động khi có VSCode/Codespaces đứng ra proxy. Chạy qua CLI thuần (<code>devcontainer up</code>) cần khai port map trực tiếp qua Docker bằng <code>runArgs</code>, nếu không sẽ không truy cập được <code>localhost:8080</code> từ host.</p>
<h3>3.3. Chạy</h3>
<pre><code class="language-bash"># Từ gốc repo
devcontainer up --workspace-folder .

# Kiểm tra
devcontainer exec --workspace-folder . flutter doctor -v

# Chạy web (cần --web-hostname=0.0.0.0 để container lắng nghe mọi interface)
devcontainer exec --workspace-folder . flutter run -d web-server --web-port=8080 --web-hostname=0.0.0.0
</code></pre>
<p>Mở trình duyệt trên <strong>host</strong> tại <code>http://localhost:8080</code>.</p>
<h3>3.4. Vẫn code bằng Neovim trên host</h3>
<p>Workspace được bind-mount 2 chiều, nên sửa file <code>.dart</code> bằng Neovim trên host bình thường — thay đổi sẽ phản ánh ngay vào container. Chỉ các lệnh <code>flutter</code>/<code>dart</code> mới cần chạy qua <code>devcontainer exec</code>.</p>
<blockquote>
<p><strong>Lưu ý:</strong> LSP (<code>dartls</code>) trong Neovim trên host vẫn dùng Dart SDK của host (nixpkgs), không phải Dart trong container. Nếu cần LSP khớp đúng version container, phải attach Neovim vào chạy trong container thay vì chỉ exec lệnh build.</p>
</blockquote>
<hr>
<h2>4. Setup GitHub Codespaces</h2>
<h3>4.1. Vị trí file <code>.devcontainer</code></h3>
<p>GitHub Codespaces <strong>chỉ tự động đọc</strong> <code>.devcontainer/devcontainer.json</code> ở <strong>gốc repo</strong>. Nếu file này nằm trong thư mục con (ví dụ <code>student_deadline_manager/.devcontainer/</code>), Codespaces sẽ tạo container generic mặc định (không có Flutter), khiến extension Dart/Flutter báo lỗi <em>"Cannot find Chrome executable"</em> hoặc <em>"Select Folder for Flutter SDK"</em>.</p>
<p><strong>Cách 1 (khuyến nghị):</strong> chuyển <code>.devcontainer</code> lên gốc repo, dùng biến <code>${localWorkspaceFolderBasename}</code> trong <code>workspaceFolder</code> để tự trỏ vào đúng thư mục con project.</p>
<p><strong>Cách 2:</strong> giữ <code>.devcontainer</code> trong thư mục con, khi tạo Codespace chọn <strong>"..." → "New with options..."</strong> rồi chỉ định thủ công đúng file trong dropdown <strong>"Dev container configuration"</strong>.</p>
<h3>4.2. Tạo/tạo lại Codespace</h3>
<pre><code>Repo trên GitHub → nút "Code" → tab "Codespaces" → "Create codespace on main"
</code></pre>
<p>Nếu đã từng tạo Codespace sai (container generic), phải <strong>xóa codespace cũ</strong> (menu "..." cạnh tên codespace → Delete) rồi tạo lại — sửa config không tự áp dụng lên container đang chạy.</p>
<h3>4.3. Xác nhận đúng môi trường</h3>
<p>Terminal mở lên trong Codespaces phải tự nằm sẵn trong <code>student_deadline_manager</code> (nhờ <code>workspaceFolder</code>). Chạy:</p>
<pre><code class="language-bash">flutter doctor -v
</code></pre>
<p>Chạy web:</p>
<pre><code class="language-bash">flutter run -d web-server --web-port=8080 --web-hostname=0.0.0.0
</code></pre>
<p>Vào tab <strong>"Ports"</strong> trong VSCode/Codespaces để mở link preview (port sẽ tự forward, có chấm xanh báo hiệu).</p>
<blockquote>
<p>Không dùng lệnh <code>devcontainer up</code>/<code>devcontainer exec</code> bên trong Codespaces — Codespaces tự quản lý việc build/attach container, chỉ cần chạy thẳng lệnh <code>flutter</code> như môi trường bình thường.</p>
</blockquote>
<hr>
<h2>5. Bảng tổng hợp lỗi thường gặp</h2>

Lỗi | Nguyên nhân | Cách sửa
-- | -- | --
Cannot find Chrome executable at google-chrome | Biến CHROME_EXECUTABLE chưa nạp vào session | Logout/login lại (không chỉ mở terminal mới)
version solving failed... requires SDK ^3.13.1 | nixpkgs có Dart cũ hơn pubspec.yaml yêu cầu | Hạ constraint trong pubspec.yaml, hoặc dùng devcontainer
requires the experimental 'dot-shorthands' | Code dùng cú pháp Dart preview/chưa stable | Viết đầy đủ tên class (ColorScheme.fromSeed)
npm error ENOENT ... /nix/store/.../node_modules | npm install -g cố ghi vào /nix/store read-only | Cài package qua nixpkgs, hoặc đổi npm prefix về $HOME
Không truy cập được localhost:8080 từ host khi chạy devcontainer CLI | forwardPorts không tự hoạt động ngoài VSCode | Thêm runArgs: ["-p", "8080:8080"] vào devcontainer.json
Codespaces mở container generic, không có Flutter | .devcontainer nằm trong thư mục con, không phải gốc repo | Chuyển lên gốc repo, hoặc chọn config thủ công khi tạo Codespace
bash: devcontainer: command not found trong Codespaces | Gõ nhầm lệnh CLI quản lý container bên trong chính container đó | Không cần gõ devcontainer, chạy thẳng flutter ...

</body></html>