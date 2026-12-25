# Lộ trình .NET backend

Trang tự học ASP.NET Core cho dev React: lộ trình khoảng 26 tuần, bài học có Lab xây dần dự án Expense Tracker, bài tập, quiz, thẻ nhớ, phòng tập trung có bộ đếm giờ.

## Bài học

Mỗi module có một bài học Markdown trong `lessons/<id>.md` (ví dụ `lessons/c1.md`, `lessons/a2.md`). Id của module nằm trong mảng `PHASES` ở `index.html`. Sửa hoặc viết thêm thẳng vào file Markdown, push lên là trang cập nhật.

Câu hỏi phỏng vấn của từng chương nằm ở `interview/<id>.md`, hiện ở cuối bài học. Mỗi file chia hai mục `## Junior` và `## Middle`; mỗi câu hỏi là một dòng `### Câu hỏi`, đáp án viết bằng Markdown ngay bên dưới.

Cú pháp hỗ trợ: `##`/`###`/`####` tiêu đề, đoạn văn, `- ` danh sách, `1. ` danh sách số, bảng `| a | b |`, khối code ```` ``` ```` (dùng bốn dấu ```` ` ```` khi bên trong có khối code khác), `> ` hộp ghi chú (thêm `[!fe]`, `[!warn]`, `[!rule]` hoặc `[!iv]` ngay sau `> ` để có nhãn màu: Từ React/TS, Cẩn thận, Quy tắc, Phỏng vấn), `**đậm**`, `` `code` ``, `[link](https://...)`, và khối lời giải ẩn:

```
:::details Code tham khảo
nội dung Markdown, có thể chứa code
:::
```

## Nội dung

33 module trong 10 giai đoạn: C# cho người viết TypeScript, nền tảng ASP.NET Core, DI và cấu hình, SQL và EF Core, kiểm thử, sẵn sàng production (log, lỗi, cache, job nền, upload, rate limit, health check), kiến trúc (Clean Architecture, design pattern, CQRS), Web API và bảo mật (OpenAPI, React, JWT, Minimal API), làm việc nhóm, Docker và CI/CD, chuẩn bị phỏng vấn.

Bài học theo khung: mục tiêu → lý thuyết → Thử ngay → Lỗi hay gặp → Lab → Tự kiểm tra → Đọc thêm. 32 Lab nối tiếp nhau xây dự án **Expense Tracker** (ASP.NET Core API + React) từ app console tới bản deploy có CI/CD, dùng làm dự án chính trong CV.

- Trên claude.ai: tiến độ lưu vào tài khoản Claude, có Mentor AI.
- Trên GitHub Pages: tiến độ lưu vào Firestore (Firebase), đăng nhập bằng Google. Mentor AI không chạy ở đây.
- Chưa cấu hình Firebase: tiến độ lưu trên trình duyệt.

## Cài Firebase (một lần)

1. Vào https://console.firebase.google.com → Add project (có thể tắt Google Analytics).
2. Build → Authentication → Get started → Sign-in method → bật **Google**.
3. Build → Firestore Database → Create database → chọn vùng gần (ví dụ `asia-southeast1`) → Production mode.
4. Firestore → tab **Rules** → dán nội dung file `firestore.rules` → Publish.
5. Project settings (bánh răng) → Your apps → biểu tượng Web `</>` → đặt tên → Register. Copy các giá trị `apiKey`, `authDomain`, `projectId`, `appId` vào `firebase-config.js`.
6. Authentication → Settings → **Authorized domains** → Add domain → `<tên-github-của-bạn>.github.io`.

## Đưa lên GitHub Pages

1. Tạo repo mới trên https://github.com/new (ví dụ `dotnet-path`), không tick tạo README.
2. Trong thư mục này:
   ```
   git remote add origin https://github.com/<tên-github>/dotnet-path.git
   git push -u origin main
   ```
3. Repo → Settings → Pages → Source: **Deploy from a branch** → Branch `main`, thư mục `/ (root)` → Save.
4. Sau 1–2 phút trang có ở `https://<tên-github>.github.io/dotnet-path/`.

Repo free trên GitHub Pages phải để public. Mọi người đọc được code và `firebase-config.js`, nhưng không đọc được dữ liệu của bạn nhờ Firestore rules.

## Chạy thử trên máy

Firebase không chạy khi mở file trực tiếp (`file://`). Chạy máy chủ local:

```
python3 -m http.server 8080
```

rồi mở http://localhost:8080 (`localhost` có sẵn trong Authorized domains).

## Chuyển dữ liệu cũ sang

Trên trang cũ (claude.ai) bấm **Sao chép bản sao lưu** ở cuối trang. Trên trang mới, đăng nhập Google rồi bấm **Khôi phục** và dán vào.

## Ghi chú theo bài

Mỗi bài học có một ô ghi chú vàng ở cạnh màn hình (Alt+N để ẩn/hiện, nút "Sang trái/Sang phải" để đổi bên). Ghi chú lưu trong tiến độ (`notes` trong document `users/{uid}`), nên đồng bộ qua Firebase và có trong bản sao lưu. Trang `#notes` hiện tất cả ghi chú theo chương, cho tìm kiếm, sửa và sao chép toàn bộ dưới dạng Markdown.
