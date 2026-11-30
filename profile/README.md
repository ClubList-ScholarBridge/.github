<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/clublist-logo-dark.png">
  <img src="./assets/clublist-logo-light.png" alt="ClubList" width="360">
</picture>

### Nền tảng khám phá và vận hành câu lạc bộ học sinh

**Discover clubs. Run your club. Built by students, for students.**

[![Website](https://img.shields.io/badge/clublist.scholarbridge.tech-004ac6?style=for-the-badge&logo=googlechrome&logoColor=white)](https://clublist.scholarbridge.tech)
[![Về ClubList](https://img.shields.io/badge/V%E1%BB%81_ClubList-0f172a?style=for-the-badge&logo=readme&logoColor=white)](https://clublist.scholarbridge.tech/ptnk/scholarbridge/du-an/clublist)
[![Facebook](https://img.shields.io/badge/Fanpage-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/clublist.scholarbridge)

</div>

---

## ClubList là gì?

**ClubList** là nền tảng do **ScholarBridge** phát triển, giúp học sinh khám phá và kết nối với các câu lạc bộ, dự án và tổ chức học sinh tại các trường THPT ở TP.HCM.

| 🎒 Dành cho học sinh | 🛠️ Dành cho ban điều hành CLB |
| :--- | :--- |
| Khám phá CLB theo trường và lĩnh vực | Trang giới thiệu riêng, tự thiết kế bằng **Intro Studio** |
| Xem bài đăng, sự kiện và đợt tuyển thành viên | Đăng bài, nhập bài từ Facebook, quản lý sự kiện và dự án |
| Đọc **Cẩm nang CLB** do đội ngũ biên tập | Mở đợt tuyển thành viên với form và lịch rõ ràng |
| Theo dõi CLB yêu thích, nhận thông báo | Nhiều quản trị viên, phân quyền theo vai trò |
| Hỏi **Selub**, trợ lý AI của ClubList | Nhờ Selub soạn nháp và đăng bài, luôn chờ bạn xác nhận |
| Lưu bài đăng, sự kiện, cẩm nang; dùng tiếng Việt hoặc English, giao diện sáng hoặc tối | Giữ trang CLB riêng tư, xem trước và chỉ công khai khi đã sẵn sàng |

---

## ✨ Selub: trợ lý AI có kiểm soát

Selub trả lời bằng **dữ liệu thật của ClubList** và làm việc thay ban điều hành CLB, nhưng không bao giờ tự ý công khai điều gì.

- **Grounded:** câu trả lời dựa trên dữ liệu do công cụ của máy chủ trả về, kèm liên kết nguồn; câu hỏi có đáp án cố định (giới thiệu, chính sách, tài khoản) được trả lời trực tiếp, không qua mô hình.
- **Human-in-the-loop:** mọi thao tác công khai đều hiện một **thẻ xác nhận do máy chủ dựng**. Thẻ có chữ ký, gắn với đúng người, đúng CLB, đúng nội dung, hết hạn sau 5 phút và chỉ dùng một lần.
- **Batch-aware:** nhập nhiều bài Facebook và đăng tất cả chỉ với một lần xác nhận, giữ nguyên ngày đăng gốc.
- **Least privilege:** quyền của từng công cụ do máy chủ quyết định theo phiên đăng nhập, không theo lời nhắn của người dùng.

---

## 🧱 Under the hood

```mermaid
flowchart LR
    U["Học sinh & ban điều hành CLB"] --> E["Vercel<br/>Next.js 16 · React 19"]
    E --> S["Server Components<br/>Server Actions"]
    S --> P[("PostgreSQL<br/>Prisma")]
    S --> R[("Redis<br/>rate limits · quotas")]
    S --> M[("Cloudflare R2<br/>media")]
    S --> A["Selub agent<br/>AI SDK · Amazon Bedrock"]
    A -->|"server-side tools"| P
    A -.->|"signed approval"| U
```

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232a?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript_strict-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Redis](https://img.shields.io/badge/Upstash_Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Cloudflare R2](https://img.shields.io/badge/Cloudflare_R2-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![AI SDK](https://img.shields.io/badge/AI_SDK-000000?style=flat-square&logo=vercel&logoColor=white)
![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-232F3E?style=flat-square&logo=amazon&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

</div>

---

## 🔐 Engineering principles

| Nguyên tắc | Trong ClubList |
| :--- | :--- |
| **Authorization on the server** | Ba miền đăng nhập tách biệt: người dùng (Google), quản trị CLB và đội ngũ nền tảng. Mọi thao tác ghi đều kiểm tra phiên, vai trò và trạng thái CLB ở máy chủ; ẩn nút trên giao diện không bao giờ là ranh giới phân quyền. |
| **Safe concurrent edits** | Hồ sơ CLB và Intro được ghi có phiên bản (optimistic concurrency), nên hai người sửa cùng lúc không ghi đè nhau. |
| **Fair discovery** | Thứ hạng CLB mặc định dùng thuật toán công bằng, có chủ đích, không chỉ dựa vào lượt xem. |
| **Fast, cached public pages** | Trang công khai được dựng tĩnh và làm mới theo yêu cầu khi CLB cập nhật nội dung. |
| **Privacy by design** | Không lưu địa chỉ IP dạng đọc được; log vận hành được che thông tin nhạy cảm; liên kết kích hoạt và mời là token băm, dùng một lần. |
| **Media you can trust** | Ảnh tải lên qua vé ký số ngắn hạn; nội dung nhúng chỉ từ các nguồn đã duyệt. |
| **Decisions on record** | Hơn 30 Architecture Decision Records, runbook vận hành và danh sách rủi ro đang mở được duy trì cùng mã nguồn. |
| **Quality gates** | Mỗi thay đổi phải qua typecheck, lint, 1.000+ bài kiểm thử tự động, kiểm thử tích hợp cơ sở dữ liệu, quét lỗ hổng phụ thuộc và build production trước khi lên Production. |

---

## 🛤️ Hành trình phát triển

<div align="center">

![Bắt đầu](https://img.shields.io/badge/B%E1%BA%AFt_%C4%91%E1%BA%A7u-29.06.2026-0f172a?style=flat-square)
![Production](https://img.shields.io/badge/L%C3%AAn_Production-18.07.2026-004ac6?style=flat-square)
![Commits](https://img.shields.io/badge/commits-1.000%2B-2D3748?style=flat-square&logo=git&logoColor=white)
![Pull requests](https://img.shields.io/badge/pull_requests-250-2D3748?style=flat-square&logo=github&logoColor=white)
![ADR](https://img.shields.io/badge/ADR-30%2B-2D3748?style=flat-square)

</div>

```mermaid
timeline
    title ClubList · 2026
    T6–T7 : Dòng code đầu tiên (29/06)
          : Trang CLB và bảng điều khiển cho ban điều hành
          : 🚀 Lên Production (18/07)
    T8 : Intro Studio, tab Sự kiện và Dự án
       : Trang tuyển thành viên
       : Đăng nhập Google, theo dõi CLB
       : Khám phá công bằng, Cẩm nang CLB
    T9 : Writing Studio cho Cẩm nang
       : Portal cho đội ngũ biên tập
       : Ảnh và video trên Cloudflare R2
       : Trợ lý AI đầu tiên
    T10 : Nhập bài từ Facebook
        : Bài nháp, thẻ CLB, tệp đính kèm
        : 🌏 Giao diện tiếng Anh
    T11 : Không gian Cộng đồng
        : Giao diện tối
        : ✨ Selub ra mắt
        : Tuyển liên tục theo vị trí
```

<details open>
<summary><b>Tháng 11 · Cộng đồng và Selub</b></summary>

- **05/11:** Không gian *Cộng đồng* cho học sinh đã đăng nhập: thanh bên, danh sách CLB đang theo dõi, lưu bài đăng, sự kiện và cẩm nang.
- **09/11:** Trang công khai được dựng sẵn từ trước, tải nhanh hơn.
- **12–14/11:** Quản lý bài đăng và đợt tuyển gọn hơn cho ban điều hành; xem trước trước khi công khai.
- **20/11:** Giao diện sáng, tối hoặc theo thiết bị.
- **22/11:** ✨ **Selub** thay thế trợ lý AI cũ: trả lời bằng dữ liệu thật, mọi thao tác công khai đều qua thẻ xác nhận.
- **23/11:** Lối tắt *Sự kiện* và *Tuyển thành viên* trong Cộng đồng; ghim bài nổi bật trên trang chủ.
- **28/11:** Đợt rà soát chất lượng toàn hệ thống: đăng nhập, chỉnh sửa đồng thời, thông báo.
- **29/11:** Đợt tuyển *liên tục* và thông tin riêng cho từng vị trí; bảng tin *Dành cho bạn* ưu tiên cơ hội đang mở; Selub đăng nhiều bài chỉ với một lần xác nhận.

</details>

<details>
<summary><b>Tháng 10 · Bài đăng phong phú và song ngữ</b></summary>

- **04/10:** Nhập ảnh từ bài đăng Facebook; thùng rác cho bài đăng.
- **05/10:** Mỗi ảnh có thể kèm câu chuyện riêng.
- **07/10:** Bài nháp, liên kết bài đăng với đợt tuyển và sự kiện, thêm cách sắp xếp CLB trong trang trường.
- **09/10:** Thẻ phân loại CLB; tự đính kèm Google Form, Drive, Canva và PDF từ liên kết.
- **10/10:** Linh vật mới cho trợ lý AI.
- **12/10:** Trợ lý AI chạy trên Amazon Bedrock, có hạn mức sử dụng rõ ràng.
- **20/10:** 🌏 Giao diện công khai bằng tiếng Anh.
- **24/10:** Intro Studio có không gian quản lý thiết kế mới.
- **26/10:** Dữ liệu có cấu trúc giúp công cụ tìm kiếm và trợ lý AI hiểu đúng về ClubList.

</details>

<details>
<summary><b>Tháng 9 · Cẩm nang và nền tảng biên tập</b></summary>

- **02/09:** Cổng chất lượng tự động: mọi thay đổi phải qua kiểm tra kiểu, lint và kiểm thử trước khi hợp nhất.
- **03–06/09:** *Writing Studio* cho Cẩm nang: ảnh bìa, chủ đề hai cấp, mục lục, trình soạn thảo trực quan.
- **05/09:** Tách riêng đăng nhập của học sinh, ban điều hành CLB và đội ngũ nền tảng; Portal biên tập với quy trình duyệt bài.
- **09/09:** Trang chủ giới thiệu cẩm nang mới nhất và các bài đăng nổi bật.
- **13/09:** Ảnh mới được lưu trên Cloudflare R2.
- **24–27/09:** Nhúng video Facebook, tải video trực tiếp, quản lý sản phẩm của dự án.
- **27/09:** Trợ lý AI đầu tiên của ClubList (bản thử nghiệm).

</details>

<details>
<summary><b>Tháng 8 · Trang CLB của riêng bạn</b></summary>

- **01/08:** Tab *Sự kiện* và *Dự án* cho từng CLB; hướng dẫn thiết lập trang lần đầu.
- **03/08:** Chính sách quyền riêng tư và bước đồng ý bắt buộc.
- **05/08:** Intro Studio: mẫu dựng sẵn, khối nội dung mới, nhúng booklet và PDF.
- **06/08:** CLB mới ở chế độ riêng tư; một email quản trị nhiều CLB, phân quyền và chuyển quyền chủ CLB.
- **12/08:** Mỗi đợt tuyển thành viên có trang riêng.
- **24/08:** Lưu tới 5 thiết kế Intro và chọn một bản để công khai.
- **25/08:** Học sinh đăng nhập bằng Google, chọn sở thích, theo dõi CLB và nhận thông báo.
- **31/08:** Thuật toán khám phá CLB công bằng; ra mắt **Cẩm nang CLB**.

</details>

<details>
<summary><b>Tháng 6–7 · Khởi đầu và ra mắt</b></summary>

- **29/06:** Dòng code đầu tiên.
- **01–10/07:** Trang chủ, trang trường, trang CLB; trình soạn thảo bài đăng và thư viện ảnh kéo thả.
- **13–16/07:** Bảng điều khiển riêng cho ban điều hành CLB; toàn bộ trang công khai chạy trên dữ liệu thật.
- **16–17/07:** Đăng ký CLB trực tuyến, duyệt yêu cầu, kích hoạt tài khoản và đặt lại mật khẩu qua email.
- **18/07:** 🚀 **ClubList lên Production.**
- **21–25/07:** Form đăng ký chi tiết hơn (loại tổ chức, mô hình hoạt động, phường xã sau sáp nhập); giới hạn tần suất truy cập; bộ nhớ đệm mới cho trang công khai.
- **27/07:** Chống spam bằng Cloudflare Turnstile; trang CLB thiết kế lại với ảnh bìa kéo, căn và phóng to được.

</details>

**Tiếp theo:** mở rộng mạng lưới CLB và đưa ClubList tới nhiều học sinh hơn. Xem chi tiết và góp ý tại [lộ trình](https://github.com/ClubList-ScholarBridge/feedback) và [bảng lộ trình](https://github.com/orgs/ClubList-ScholarBridge/projects/2).

---

## 📦 Trong tổ chức này

| Repository | Nội dung |
| :--- | :--- |
| [**feedback**](https://github.com/ClubList-ScholarBridge/feedback) | Báo lỗi, đề xuất tính năng và lộ trình phát triển |
| [**press-kit**](https://github.com/ClubList-ScholarBridge/press-kit) | Logo, màu sắc, phông chữ và thông tin giới thiệu chính thức |

---

## 🤝 Về dự án

ClubList là một sản phẩm của **ScholarBridge**, một dự án công nghệ giáo dục độc lập do cộng đồng học sinh phát triển. ClubList không đại diện cho tiếng nói chính thức và không trực thuộc Ban giám hiệu các trường.

Nếu bạn muốn hợp tác, đưa CLB của bạn lên ClubList hoặc báo lỗi, hãy:

- gửi yêu cầu tại **[Đăng ký CLB/Dự án](https://clublist.scholarbridge.tech/dang-ky-clb)**;
- nhắn **[fanpage ClubList](https://www.facebook.com/clublist.scholarbridge)**.

<div align="center">
<sub>© ScholarBridge · ClubList</sub>
</div>
