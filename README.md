<img src="./assets/banner.svg" width="100%" alt="Sài Gòn mất điện, bạn gái buồn, Dương Trung Nguyên đeo kính râm ngồi code cho cả thành phố sáng đèn, rồi hai người uống cà phê và phóng xe đi">

Mình là Nguyên, đang xây dựng VieFlow và học thêm Rust, Tauri. Hướng mình nhắm tới là FDE (Forward Deployed Engineer), AI Engineer và AI Researcher. Các repo còn lại là đồ án và bài tập trên trường.

### VieFlow

**Vẽ nghiệp vụ một lần, khách hàng và lập trình viên cùng đọc được.**

Khách nói về hóa đơn và BHYT, lập trình viên nói về endpoint và transaction. Thường thì mỗi bên giữ một bản tài liệu, sửa bên này quên bên kia. VieFlow đặt cả hai lên cùng một sơ đồ: góc nhìn Business là những việc ai cũng hiểu, chuyển sang Tech thì chính bước đó hiện ra API, bảng dữ liệu và cách bảo mật.

<img src="./assets/vieflow-intro.svg" width="100%" alt="Intro VieFlow: dòng sáng chảy qua từng bước thanh toán viện phí với bệnh nhân, robot HIS, cổng BHYT và ngân hàng thao tác, ngả phẳng thành sơ đồ trong app, chạy thử nhánh thanh toán lỗi, bật Tech để thấy API, chuyển sơ đồ thành prompt, dữ liệu RAG (sắp có) và MCP cho AI, rồi giao cho Claude Code làm">

**Điểm mạnh**

- **Sơ đồ chạy được.** Đi từng bước ngay trước mặt khách, rẽ sang nhánh lỗi khi họ hỏi "nếu thất bại thì sao?". Xong thì gửi lại một file HTML mở được khi không có mạng, trong đó chỉ có phần nghiệp vụ, không lộ API hay cơ sở dữ liệu.
- **Đọc ngược từ code, không tốn token.** Đưa vào một thư mục code, VieFlow phân tích ngay trên máy và dựng thành luồng, mỗi bước trỏ về đúng file và dòng. Code đổi thì quét lại, vị trí và tên bước bạn đã sửa vẫn còn nguyên.
- **AI phải dẫn nguồn.** Khi dựng luồng từ tài liệu, AI phải kèm câu trích nguyên văn để VieFlow tự đối chiếu. Câu nào không khớp thì bị đánh dấu là suy đoán, kèm danh sách câu cần hỏi lại khách.
- **Biết nhắc khi thiết kế sai.** Đặt giao dịch ACID lên Redis hay chỉ ghi vào cache, sơ đồ sẽ cảnh báo ngay ở bước đó.
- **Dữ liệu ở máy bạn.** Mỗi dự án là một file `flow.json`, commit chung với code được. Có thể dùng AI chạy trên máy qua Ollama.

**So với công cụ quen thuộc**

| Công cụ | Hợp nhất để | VieFlow thêm gì |
| --- | --- | --- |
| draw.io, Mermaid | Vẽ mọi loại sơ đồ | Mỗi ô là một bước có quy tắc nghiệp vụ, API và dữ liệu, bấm chạy thử được |
| Figma | Thiết kế màn hình, làm prototype | Phần nằm sau màn hình: ai làm, luật gì, ghi vào bảng nào |
| IcePanel | Mô tả kiến trúc hệ thống | Đi từ quy trình và tài liệu của khách, rồi mới tới kỹ thuật |
| Chat với AI | Dựng nhanh bản nháp | Từng bước có nguồn để kiểm tra lại |

VieFlow không thay các công cụ trên. Nó nhập và xuất được draw.io, PlantUML, Mermaid, gắn link Figma vào từng bước, và để Cursor, Claude Code đọc, cập nhật sơ đồ qua MCP.

<sub>Tauri, Rust, React, TypeScript. Đang phát triển, repo private.</sub>

### Cũng đang làm (repo private)

**CSDLNC**: hệ thống cho chuỗi cửa hàng máy tính, dữ liệu phân tán ở trụ sở và hai chi nhánh. Đồ án Cơ sở dữ liệu nâng cao, nhóm 2 người.<br>
<sub>FastAPI, PostgreSQL, MongoDB, MinIO</sub>

### Đồ án

**[An Tâm](https://github.com/nguyenasd132/QuanLyBenhVien)**: web quản lý bệnh viện, từ lúc bệnh nhân đặt lịch đến khi nhận thuốc. Nhóm 5 người, mình làm nhóm trưởng.<br>
<sub>React, TypeScript, Express, PostgreSQL</sub>

**[Student Engagement](https://github.com/nguyenasd132/Student-Engagement)**: nhận diện mức độ tập trung của người học qua khuôn mặt. Trên DAiSEE, với người học mà mô hình chưa từng thấy, kết quả tốt nhất mới khoảng 60%. Làm cùng một bạn.<br>
<sub>Python, PyTorch, OpenCV</sub>

**[Sổ Chi Tiêu](https://github.com/nguyenasd132/QuanLyThuChi)**: ghi chép thu chi, xem biểu đồ và hỏi đáp về chi tiêu của mình. Phần hỏi đáp chạy offline được.<br>
<sub>Python, NiceGUI, SQLite</sub>

**[XiTrum Cinemas](https://github.com/nguyenasd132/RapChieuPhim)**: cơ sở dữ liệu và giao diện cho rạp chiếu phim. Việc chặn bán trùng ghế và trùng lịch phòng nằm ngay trong PostgreSQL. Chưa có backend.<br>
<sub>PostgreSQL, HTML, Tailwind CSS</sub>

**[Quản lý phòng máy](https://github.com/nguyenasd132/QuanLyQuanNet/tree/version2)**: kéo thả máy trên sơ đồ phòng, theo dõi linh kiện hỏng. Đồ án nhóm, code nằm ở nhánh `version2`.<br>
<sub>C#, WinForms, SQL Server</sub>

### Bài tập

- [BTVN_LTW](https://github.com/nguyenasd132/BTVN_LTW): 13 bài lab Lập trình Windows
- [AI2026](https://github.com/nguyenasd132/AI2026): SVR, CatBoost và LightGBM, làm theo nhóm
- [DATAMINING](https://github.com/nguyenasd132/DATAMINING): tiền xử lý ảnh
- [SieuPhamViet](https://github.com/nguyenasd132/SieuPhamViet): web bán linh kiện máy tính, làm theo nhóm ([demo](https://sieu-pham-viet.vercel.app))
- [CTDLproject2](https://github.com/nguyenasd132/CTDLproject2): quản lý nhân sự trên console, viết bằng C++

### Connect With Me

<p align="center">
  <a href="https://github.com/nguyenasd132"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
</p>

### Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,py,rust,cs,cpp,html,css,react,vite,tailwind,bootstrap,tauri,nodejs,express,fastapi,postgres,mongodb,sqlite,prisma,docker,pytorch,sklearn,opencv,dotnet,vitest,git,github,vscode,visualstudio&perline=15" alt="TypeScript, JavaScript, Python, Rust, C#, C++, HTML, CSS, React, Vite, Tailwind, Bootstrap, Tauri, Node.js, Express, FastAPI, PostgreSQL, MongoDB, SQLite, Prisma, Docker, PyTorch, scikit-learn, OpenCV, .NET, Vitest, Git, GitHub, VS Code, Visual Studio">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge" alt="SQL Server">
  <img src="https://img.shields.io/badge/WinForms-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="WinForms">
  <img src="https://img.shields.io/badge/NiceGUI-5898D4?style=for-the-badge" alt="NiceGUI">
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white" alt="Zod">
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge" alt="Playwright">
  <img src="https://img.shields.io/badge/MinIO-C72E49?style=for-the-badge&logo=minio&logoColor=white" alt="MinIO">
</p>

### GitHub Analytics

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=nguyenasd132&theme=tokyonight" width="98%" alt="Tổng quan đóng góp">
</p>
<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=nguyenasd132&theme=tokyonight" width="48%" alt="Ngôn ngữ theo repo">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=nguyenasd132&theme=tokyonight&utcOffset=7" width="48%" alt="Commit theo giờ">
</p>
<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=nguyenasd132&theme=tokyonight" width="48%" alt="Thống kê GitHub">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=nguyenasd132&theme=tokyonight" width="48%" alt="Ngôn ngữ theo commit">
</p>

### GitHub Trophies

<p align="center">
  <img src="https://github-trophies.vercel.app/?username=nguyenasd132&theme=tokyonight&no-frame=true&rank=SECRET,SSS,SS,S,AAA,AA,A,B&column=5&margin-w=12" alt="Cúp GitHub">
</p>
