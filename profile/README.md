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

## 📦 Trong tổ chức này

| Repository | Nội dung |
| :--- | :--- |
| [**feedback**](https://github.com/ClubList-ScholarBridge/feedback) | Báo lỗi, đề xuất tính năng và lộ trình phát triển |
| [**status**](https://github.com/ClubList-ScholarBridge/status) | Theo dõi uptime tự động; [trang trạng thái](https://clublist-scholarbridge.github.io/status/) |
| [**press-kit**](https://github.com/ClubList-ScholarBridge/press-kit) | Logo, màu sắc, phông chữ và thông tin giới thiệu chính thức |

---

## 🤝 Về dự án

ClubList là một sản phẩm của **ScholarBridge**, một dự án công nghệ giáo dục độc lập do cộng đồng học sinh phát triển. ClubList không đại diện cho tiếng nói chính thức và không trực thuộc Ban giám hiệu các trường.

Mã nguồn hiện để riêng tư. Muốn hợp tác, đưa CLB của bạn lên ClubList hoặc báo lỗi, hãy:

- gửi yêu cầu tại **[Đăng ký CLB/Dự án](https://clublist.scholarbridge.tech/dang-ky-clb)**;
- nhắn **[fanpage ClubList](https://www.facebook.com/clublist.scholarbridge)**.

<div align="center">
<sub>© ScholarBridge · ClubList</sub>
</div>
