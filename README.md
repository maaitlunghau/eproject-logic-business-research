# 💎 BUSINESS REQUIREMENTS DOCUMENT (BRD)
## Online Jewellery Shopping — Yash Gems & Jewelleries

![Status](https://img.shields.io/badge/Status-In--Analysis-blue?style=for-the-badge)
![Backend](https://img.shields.io/badge/Backend-ASP.NET_Core_8-512bd4?style=for-the-badge&logo=.net)
![Frontend](https://img.shields.io/badge/Frontend-Next.js_14-000000?style=for-the-badge&logo=next.js)
![Database](https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql)
![Cache](https://img.shields.io/badge/Cache-Redis-DC382D?style=for-the-badge&logo=redis)

---

> **Dự án:** E-Commerce Platform – Trang sức cao cấp  
> **Học kỳ:** HK3  
> **Phiên bản:** v1.0  
> **Ngày soạn:** 27/03/2026  
> **Người soạn:** *Mai Trung Hậu*  
> **Công nghệ:** ASP.NET Web API · Next.js · MySQL · Redis · Docker · Cloud

---

## MỤC LỤC

1. [Giới thiệu Dự án & Công ty](#1-giới-thiệu)
2. [Kiến trúc Hệ thống](#2-kiến-trúc)
3. [Vai trò Người dùng (Roles)](#3-roles)
4. [Phân tích Business Logic theo Module](#4-business-logic)
5. [Danh sách Chức năng Bắt buộc](#5-chức-năng-bắt-buộc)
6. [Danh sách Chức năng Nâng cao](#6-chức-năng-nâng-cao)
7. [Thiết kế Database (Schema)](#7-database)
8. [Kiến thức Domain Nghiệp vụ](#8-domain-knowledge)
9. [Roadmap Triển khai](#9-roadmap)

---

## 1. GIỚI THIỆU DỰ ÁN & CÔNG TY

### 1.1 Về Yash Gems & Jewelleries

**Yash Gems & Jewelleries (P) Ltd** là công ty sản xuất và kinh doanh trang sức vàng, kim cương và đá quý cao cấp, được thành lập năm 2005 bởi ông **Robert D'costa**.

Với phương châm *"Mang đến sản phẩm chất lượng hoàn hảo tới từng khách hàng"*, Yash Gems đã trở thành một trong những thương hiệu trang sức uy tín hàng đầu trong ngành — được biết đến qua sự kết hợp giữa công nghệ chế tác hiện đại, đội ngũ thợ thủ công lành nghề và đội ngũ thiết kế đầy sáng tạo.

### 1.2 Vấn đề & Bài toán

Hiện tại, Yash Gems đang hoạt động theo mô hình offline truyền thống. Điều này giới hạn khả năng tiếp cận khách hàng toàn cầu, công tác quản lý đơn hàng thủ công, và thiếu công cụ phân tích doanh thu hiệu quả.

### 1.3 Mục tiêu Dự án

Xây dựng một **nền tảng thương mại điện tử trang sức** (Online Jewellery E-Commerce Platform) hoàn chỉnh cho phép:
- **Vendor (Admin)** quản lý sản phẩm, đơn hàng, khách hàng và báo cáo doanh thu trực tuyến.
- **Khách hàng (Customer)** tìm kiếm, mua sắm và thanh toán trang sức từ bất kỳ đâu trên thế giới.

---

## 2. KIẾN TRÚC HỆ THỐNG

```
┌─────────────────────────────────────────────────┐
│               NEXT.JS FRONTEND                  │
│     (Customer Portal + Admin Dashboard)         │
└─────────────────────┬───────────────────────────┘
                      │ REST API / HTTPS
┌─────────────────────▼───────────────────────────┐
│            ASP.NET CORE WEB API                 │
│         (Clean Architecture)                    │
│   Controllers → Services → Repositories         │
└──────────────┬───────────────┬──────────────────┘
               │               │
   ┌───────────▼───┐   ┌───────▼──────────┐
   │    MySQL DB   │   │   Redis Cache    │
   │  (Persistent) │   │ (Session, Cache, │
   │               │   │  Rate Limiting)  │
   └───────────────┘   └──────────────────┘
```

### Vai trò của Redis trong hệ thống:
| Mục đích | Chi tiết |
|----------|----------|
| **Cache sản phẩm** | Danh sách/chi tiết sản phẩm (TTL: 5–15 phút) |
| **Cache master data** | Brand, Category, GoldType (TTL: 1 giờ) |
| **Session Giỏ hàng** | Lưu cart cho guest user chưa đăng nhập |
| **Search History** | Lưu lịch sử tìm kiếm theo `UserID` (Sorted Set) |
| **Rate Limiting** | Chống spam inquiry, login brute-force |

---

## 3. VAI TRÒ NGƯỜI DÙNG (ROLES)

Hệ thống có **2 vai trò chính**, được quản lý thống nhất qua một bảng `Users` phân quyền theo `Role`:

| Role | Mô tả | Quyền hạn |
|------|-------|-----------|
| **Admin (Vendor)** | Người quản trị hệ thống nội bộ của Yash Gems | Toàn quyền quản lý sản phẩm, đơn hàng, khách hàng, báo cáo |
| **Customer** | Khách hàng mua sắm trực tuyến | Duyệt sản phẩm, mua hàng, đặt câu hỏi, quản lý tài khoản cá nhân |

> **Lưu ý thiết kế:** Thay vì tách làm 2 bảng như đề gốc (`AdminLoginMst`, `UserRegMst`), hệ thống sẽ hợp nhất vào **1 bảng `Users`** kết hợp với **Role-Based Access Control (RBAC)** theo tiêu chuẩn hiện đại. Điều này giúp quản lý JWT Token và Refresh Token tập trung, dễ mở rộng.

---

## 4. PHÂN TÍCH BUSINESS LOGIC THEO MODULE

### 📦 Module 1: Product Catalog (Danh mục Sản phẩm)

**Bài toán:** Mỗi sản phẩm trang sức là một "tác phẩm" nghệ thuật được cấu thành từ nhiều nguyên liệu khác nhau. Hệ thống cần lưu trữ đầy đủ thành phần nguyên liệu để tính giá chính xác.

**Logic cốt lõi:**
- Mỗi sản phẩm (`Item`) có một mã Style Code duy nhất.
- Một sản phẩm có thể đính **nhiều viên kim cương** (`DimMst`) và **nhiều đá quý** (`StoneMst`).
- Giá niêm yết (MRP) được tính động dựa trên giá vàng thị trường hiện tại.

**Công thức tính giá:**
```
MRP = (Khối lượng vàng × Giá vàng hiện tại) + Giá kim cương + Giá đá quý + Phí gia công + Thuế/Hao hụt
```

---

### 🔍 Module 2: Search & Filter (Tìm kiếm & Lọc)

**Bài toán:** Khách hàng cần tìm được đúng sản phẩm phù hợp với nhu cầu (loại vàng, màu đá, phong cách, ngân sách...) trong một kho hàng lớn.

**Logic cốt lõi:**
- Tìm kiếm full-text theo tên sản phẩm, danh mục, thương hiệu.
- Lọc đa tiêu chí: loại trang sức, thương hiệu, carat vàng, chất lượng kim cương (4C), loại đá quý, khoảng giá (MRP), chứng chỉ.
- **Redis Sorted Set** lưu lịch sử tìm kiếm theo từng `UserID` → gợi ý "Tìm kiếm gần đây".

---

### 🛒 Module 3: Cart & Checkout (Giỏ hàng & Thanh toán)

**Bài toán:** Quá trình mua sắm trang sức cao cấp cần trải nghiệm mượt mà và an toàn tuyệt đối.

**Logic cốt lõi:**
- Khách **chưa đăng nhập**: Giỏ hàng lưu tạm trên **Redis** (Guest Session Cart).
- Khách **đã đăng nhập**: Giỏ hàng được "merge" vào MySQL. Tự điền thông tin giao hàng từ profile.
- Khi nhấn **"Mua ngay"** hoặc **"Yêu thích"** → Redirect về trang Login (Browse Free, Login to Act).

**Luồng Checkout (Đặt hàng):**
```
Giỏ hàng → Xem lại → Điền địa chỉ → [Checkbox: Quà tặng?] → Thanh toán → Xác nhận → Email thông báo
```

**Chế độ Quà tặng (Gift Mode):**
- Nếu khách tick **"Đây là quà tặng"**, hệ thống sẽ:
  1. Ẩn giá tiền trên hóa đơn giấy gửi kèm sản phẩm.
  2. Cho phép viết lời chúc cá nhân.
  3. Cho phép chọn bao bì quà tặng.

---

### 📋 Module 4: Order Management (Quản lý Đơn hàng)

**Bài toán:** Trang sức thường đòi hỏi quy trình kiểm duyệt/đánh bóng trước khi giao nên cần nhiều trạng thái hơn đơn hàng thông thường.

**Vòng đời Đơn hàng (Order Status Lifecycle):**
```
Pending (Chờ xác nhận)
    ↓
Confirmed (Đã xác nhận)
    ↓
Processing (Đang chuẩn bị / Đánh bóng)
    ↓
Shipping (Đang giao hàng)
    ↓
Delivered (Đã giao thành công)
    ↓ (nếu có vấn đề)
Cancelled (Đã hủy)
```

> **Lưu ý:** Trạng thái "Processing" đặc trưng cho ngành trang sức vì mỗi món đồ thường cần được kiểm tra, đánh bóng lại trước khi xuất kho.

---

### 💳 Module 5: Payment (Thanh toán)

**Bài toán:** Giao dịch có giá trị lớn cần được xử lý an toàn và minh bạch.

**Logic cốt lõi:**
- Thanh toán qua thẻ tín dụng (Credit Card).
- Tách biệt rõ ràng: **Đơn hàng đã đặt** ≠ **Đơn hàng đã thanh toán** (tránh hủy đơn ngay khi lỗi thanh toán).
- Trạng thái thanh toán: Pending → Paid → Failed → Refunded.

**Phân biệt hai loại chứng từ:**
| Loại | Nội dung | Mục đích |
|------|----------|----------|
| **Biên lai (Invoice)** | Ai mua? Mua gì? Bao nhiêu tiền? Ngày nào? | Chứng minh giao dịch |
| **Chứng chỉ (Certificate)** | Viên đá nặng bao nhiêu? Màu gì? Độ tinh khiết? Vết cắt? | Chứng minh chất lượng vật lý |

---

### 👤 Module 6: Authentication & Security (Xác thực & Bảo mật)

**Logic cốt lõi:**
- **JWT Access Token** (Thời hạn ngắn: 15 phút) + **Refresh Token** (Thời hạn dài: 7 ngày).
- **Role-based Authorization**: Claims trong JWT chứa `Role: "Admin"` hoặc `Role: "Customer"`.
- **Social Login**: Google/Facebook (NextAuth.js + ASP.NET Identity).
- **Email Verification**: Gửi link xác thực sau khi đăng ký.
- **2FA (Two-Factor Authentication)**: Bắt buộc nhập OTP qua Email/SMS khi thanh toán đơn hàng có giá trị lớn.

---

### 📊 Module 7: Gold Price Engine (Hệ thống Giá Vàng)

**Bài toán:** Giá vàng biến động theo từng phút, nếu không cập nhật kịp thời, giá bán sản phẩm sẽ không phản ánh đúng chi phí nguyên liệu thực tế, dẫn đến lỗ hoặc mất khách.

**Logic cốt lõi:**
- **Background Job** (ASP.NET `IHostedService` / `Hangfire`): Chạy ngầm, cứ mỗi X phút gọi API giá vàng bên ngoài → Cập nhật `Gold_Rate` trong DB → Trigger tính lại MRP cho toàn bộ sản phẩm vàng.
- **Live Gold Price Dashboard**: Trang "Giá Vàng Hôm Nay" hiển thị bảng giá vàng miếng, 18K, 22K, 24K, vàng thế giới + biểu đồ biến động 7 ngày.
- **Minh bạch hóa**: Trên mỗi trang chi tiết sản phẩm, hiển thị dòng: *"Giá dựa trên tỷ giá vàng 18K: X.XXX.XXX đ/chỉ (cập nhật lúc HH:MM)"*.

---

### 🔬 Module 8: Certificate Verification (Xác thực Chứng chỉ)

**Bài toán:** Khi mua kim cương hay đá quý có giá trị lớn, khách hàng cần có bằng chứng rõ ràng đây là hàng thật, được chứng nhận bởi tổ chức quốc tế uy tín (GIA, IGI...).

**Logic cốt lõi:**
1. **Admin** nhập sản phẩm → Điền mã Certificate (GIA/IGI ID) và upload ảnh Certificate gốc.
2. **Hệ thống** tự sinh QR Code chứa Link: `https://yashgems.com/verify?code=GIA-12345678`.
3. **Khách hàng** quét QR hoặc nhập mã → Redirect đến trang **"Hồ sơ Chứng chỉ"** → Tự động hiển thị thông số 4C (Carat, Color, Clarity, Cut) của viên đá đó + Nút "Tải chứng chỉ gốc (PDF)".
4. Nhập sai/không nhập → Không hiển thị thông tin.

> **Thiết kế theo chuẩn GIA/IGI, styled theo thương hiệu Yash Gems.**

---

### 💌 Module 9: Inquiry (Câu hỏi & Phản hồi)

**Logic cốt lõi:**
- Khách hàng (kể cả chưa đăng ký) gửi câu hỏi, yêu cầu tư vấn.
- Admin xem và phản hồi các inquiry từ Dashboard.

---

## 5. DANH SÁCH CHỨC NĂNG BẮT BUỘC (từ Đề bài)

### 🔧 Phía Admin (Vendor)

| # | Chức năng |
|---|-----------|
| 1 | Đăng nhập Admin |
| 2 | Quản lý Sản phẩm trang sức: CRUD |
| 3 | Quản lý Danh mục sản phẩm (Category) |
| 4 | Quản lý Thương hiệu (Brand) |
| 5 | Quản lý Chứng chỉ trang sức (Certification) |
| 6 | Quản lý Loại sản phẩm (Product Type) |
| 7 | Quản lý Loại vàng theo Carat |
| 8 | Quản lý Thông tin Kim cương |
| 9 | Quản lý Thông tin Đá quý (Gems/Stone) |
| 10 | Kiểm duyệt & Xác nhận đơn hàng (Lifecycle: Pending → Confirmed → Processing → Shipping → Delivered / Cancelled) |
| 11 | Xem danh sách Khách hàng đã đăng ký |
| 12 | Tạo Báo cáo Doanh thu |
| 13 | Quản lý Phản hồi / Câu hỏi của Khách hàng (Inquiry) |

### 🛍️ Phía Customer

| # | Chức năng |
|---|-----------|
| 1 | Đăng ký & Đăng nhập tài khoản |
| 2 | Tìm kiếm nâng cao & Lọc sản phẩm theo nhiều tiêu chí |
| 3 | Xem danh sách & Chi tiết sản phẩm trang sức |
| 4 | CRUD Giỏ hàng (kèm tính năng Drag & Drop) |
| 5 | Đặt hàng & Thanh toán bằng thẻ tín dụng |
| 6 | Gửi quà tặng đến địa chỉ khác (Gift Mode) |
| 7 | Đọc thông tin giáo dục về Kim cương & Đá quý (lịch sử, xuất xứ, 4C...) |
| 8 | Tra cứu Chứng chỉ Kim cương / Đá quý |
| 9 | Gửi Câu hỏi / Yêu cầu tư vấn (Inquiry) |
| 10 | CRUD Profile / Tài khoản cá nhân |

---

## 6. DANH SÁCH CHỨC NĂNG NÂNG CAO (Mở rộng)

| # | Tính năng | Mô tả | Công nghệ | Ưu tiên |
|---|-----------|-------|-----------|---------|
| 1 | **Live Gold Price Dashboard** | Trang "Giá Vàng Hôm Nay" cập nhật tự động theo thị trường. Có bảng giá + biểu đồ biến động. | Background Job (Hangfire), Redis, Chart.js/Recharts | 🔴 Cao |
| 2 | **Wishlist (Yêu thích)** | Lưu sản phẩm yêu thích theo từng khách hàng. Guest → Redis; Logged in → MySQL. | Redis + MySQL | 🔴 Cao |
| 3 | **Product Reviews & Ratings** | Đánh giá & bình luận sản phẩm. Điều kiện: chỉ khách hàng đã mua sản phẩm đó (Verified Purchase). | MySQL | 🔴 Cao |
| 4 | **Authentication hoàn chỉnh** | Verify Email, Forgot Password, Login với Google/Facebook. | ASP.NET Identity, NextAuth.js, SendGrid | 🔴 Cao |
| 5 | **Email Notifications** | Gửi email tự động: xác thực tài khoản, xác nhận đặt hàng, cập nhật trạng thái giao hàng, hóa đơn PDF. | SendGrid / Mailtrap | 🔴 Cao |
| 6 | **Certificate Verification (QR)** | Khách hàng quét mã QR hoặc nhập mã → Xem hồ sơ 4C của viên đá. Có nút tải chứng chỉ PDF gốc. | QRCode.js, Cloud Storage | 🟡 Trung bình |
| 7 | **Social Share** | Chia sẻ trang sản phẩm lên Facebook, Instagram... kèm OpenGraph metadata đẹp. | next-share, Next.js Metadata API | 🟡 Trung bình |
| 8 | **Search History & Suggestions** | Lưu lịch sử tìm kiếm theo người dùng. Gợi ý "Tìm kiếm gần đây" trong thanh search. | Redis Sorted Sets | 🟡 Trung bình |
| 9 | **2FA (Two-Factor Authentication)** | Xác thực 2 lớp bằng OTP Email/SMS khi thanh toán giá trị lớn. | TOTP / OTP | 🟡 Trung bình |
| 10 | **Passkeys / WebAuthn (Biometrics)** | Cho phép đăng nhập bằng FaceID/TouchID của thiết bị. Không cần mật khẩu. | WebAuthn API | 🟡 Trung bình |
| 11 | **AI Chatbot** | Chatbot hỗ trợ khách hàng tìm sản phẩm, tư vấn theo ngân sách. Kết nối với product DB. | OpenAI API + RAG | 🟢 Thấp |
| 12 | **Inventory Alert** | Cảnh báo Admin khi tồn kho < ngưỡng tối thiểu. Hiện tag "Sắp hết hàng" trên UI khách hàng. | MySQL Trigger / Backend Logic | 🔴 Cao |

---

## 7. THIẾT KẾ DATABASE (SCHEMA)

### 7.1 Nhóm bảng Xác thực & Người dùng
```
Users (ID, FirstName, LastName, Email, PasswordHash, Phone, Address, City, 
       State, DateOfBirth, Role, IsEmailVerified, CreatedAt)

RefreshTokenRecords (ID, UserId, Token, ExpiryDate, IsRevoked, IsUsed, CreatedAt)
```

### 7.2 Nhóm bảng Master Data (Danh mục)
```
Brands          (BrandID, BrandType)
Categories      (CatID, CatName)
Certifications  (CertifyID, CertifyType)
ProductTypes    (ProdID, ProdType)
JewelTypes      (ID, JewelleryType)
GoldTypes       (GoldTypeID, GoldCarat)
DiamondQualities     (DimQltyID, DimQlty)
DiamondSubTypes      (DimSubTypeID, DimQlty)
StoneQualities       (StoneQltyID, StoneQlty)
```

### 7.3 Nhóm bảng Sản phẩm
```
Items (StyleCode [PK], BrandID, CatID, CertifyID, ProdID, GoldTypeID,
       Pairs, Quantity, ProdQuality, GoldWt, StoneWt, NetGold, WastagePer,
       Wastage, TotGrossWt, GoldRate, GoldAmt, GoldMaking,
       StoneMaking, OtherMaking, TotMaking, MRP)

DiamondDetails (ID, StyleCode [FK], DimQltyID [FK], DimSubTypeID [FK],
                DimCrt, DimPcs, DimGm, DimSize, DimRate, DimAmt)

StoneDetails   (ID, StyleCode [FK], StoneQltyID [FK],
                StoneGm, StonePcs, StoneCrt, StoneRate, StoneAmt)

DiamondInfo    (DimID, DimType, DimSubType, DimCrt, DimPrice, DimImg,
                Color, Clarity, Cut, Polish, Symmetry, Fluorescence,
                CertificateCode, CertificateURL)

ProductImages  (ImageID, StyleCode [FK], ImageURL, IsPrimary)
```

### 7.4 Nhóm bảng Mua hàng
```
Carts       (CartID, UserID [FK], StyleCode [FK], Quantity, AddedAt)

Orders      (OrderID, UserID [FK], OrderDate, Status, TotalAmount,
             ShippingAddress, IsGift, GiftMessage, GiftPackaging, 
             PaymentMethod, CreatedAt)

OrderItems  (OrderItemID, OrderID [FK], StyleCode [FK], Quantity, UnitPrice)

Payments    (PaymentID, OrderID [FK], Amount, Method, Status, TransactionDate)
```

### 7.5 Nhóm bảng Nâng cao
```
Wishlists       (WishlistID, UserID [FK], StyleCode [FK], AddedAt)

ProductReviews  (ReviewID, UserID [FK], StyleCode [FK], Rating, Comment, 
                 ReviewDate, IsVerifiedPurchase)

Inquiries       (ID, UserID, Name, City, Contact, EmailID, Comment, Cdate)

GoldPriceHistory (ID, GoldType, Price, RecordedAt)

HomeBanners     (BannerID, Title, ImageURL, LinkURL, IsActive, DisplayOrder)

SearchHistory   (ID, UserID [FK], Keyword, SearchedAt)
```

---

## 8. KIẾN THỨC DOMAIN NGHIỆP VỤ

> **Phần này cực kỳ quan trọng để toàn nhóm hiểu rõ "Tại sao" trước khi code.**

### 8.1 Tại sao giá Vàng cần Background Job, còn Kim cương/Đá quý thì không?

**Vàng (Gold):**
Là hàng hóa quốc tế (commodity), giá biến động theo từng phút dựa trên giao dịch toàn cầu. Nếu giá vàng thị trường tăng mà website vẫn hiển thị giá cũ → Shop bán lỗ. Ngược lại, giá trên web cao hơn thị trường → Khách không mua. Do đó, cần một **Background Job** chạy ngầm để cập nhật `Gold_Rate` theo chu kỳ (15 phút / 1 giờ).

**Kim cương & Đá quý (Diamond / Stone):**
Giá phụ thuộc vào độ quý hiếm (4C: Carat, Color, Clarity, Cut). Khi một viên kim cương đã được nhập kho với mức giá mua vào, giá vốn của nó gần như cố định cho đến khi bán. Không có một thị trường giao dịch "real-time" như vàng. Admin sẽ tự nhập giá khi thêm sản phẩm vào hệ thống.

---

### 8.2 Cách tính giá một sản phẩm trang sức (MRP)

```
MRP (Giá bán cuối) =
   (Khối lượng vàng × Giá vàng hiện tại)  ← Thay đổi theo ngày
 + Tổng giá Kim cương đính kèm            ← Cố định khi nhập kho
 + Tổng giá Đá quý đính kèm               ← Cố định khi nhập kho
 + Phí gia công (vàng + đá + khác)        ← Cố định
 + Hao hụt vàng trong quá trình đúc       ← Tính theo %
```

**Ví dụ minh họa:**
| Thành phần | Giá trị |
|------------|---------|
| Vàng 18K, 1 chỉ × 8.000.000đ/chỉ | 8.000.000đ |
| Kim cương 0.5 carat (VS1) | 12.000.000đ |
| Phí gia công | 1.500.000đ |
| Hao hụt (5%) | 400.000đ |
| **MRP** | **21.900.000đ** |

---

### 8.3 Phân biệt Biên lai và Chứng chỉ

| | Biên lai (Invoice) | Chứng chỉ (Certificate) |
|--|---|---|
| **Bản chất** | Chứng từ giao dịch tài chính | Hồ sơ vật lý của viên đá |
| **Ghi gì?** | Ai mua? Mua gì? Bao nhiêu tiền? Ngày nào? | Nặng bao nhiêu? Màu gì? Độ tinh khiết? Vết cắt thế nào? |
| **Cấp bởi** | Yash Gems (sau khi thanh toán) | Tổ chức quốc tế: GIA, IGI... |
| **Mục đích** | Chứng minh quyền sở hữu & giao dịch | Chứng minh chất lượng và tính xác thực của đá quý |

---

### 8.4 Tiêu chuẩn 4C của Kim cương (GIA)

| Tiêu chí | Ý nghĩa | Thang đo phổ biến |
|----------|---------|-------------------|
| **Carat (C1)** | Trọng lượng viên đá | 0.1ct → 5ct+ |
| **Color (C2)** | Màu sắc (không màu = tốt nhất) | D (tốt nhất) → Z |
| **Clarity (C3)** | Độ tinh khiết (ít vết bọt khí, vết nứt) | FL, IF, VVS1, VVS2, VS1, VS2... |
| **Cut (C4)** | Chất lượng vết cắt (quyết định độ lấp lánh) | Excellent, Very Good, Good, Fair |

---

## 9. ROADMAP TRIỂN KHAI

### Phase 1: Foundation & Architecture
- [ ] Khởi tạo ASP.NET Web API (Clean Architecture: Domain/Application/Infrastructure/API)
- [ ] Khởi tạo Next.js (App Router)
- [ ] Setup Docker Compose (API + MySQL + Redis)
- [ ] Database Migration với EF Core (Code First)
- [ ] JWT Authentication Middleware

### Phase 2: Core Backend APIs
- [ ] Auth API: Register, Login, Verify Email, Forgot Password, Refresh Token
- [ ] Product API: CRUD + Advanced Filter/Search
- [ ] Master Data APIs: Brand, Category, CertType, GoldType...
- [ ] Cart API (tích hợp Redis Session)
- [ ] Order & Payment API
- [ ] Inquiry API

### Phase 3: Customer Frontend
- [ ] Trang chủ (Banner, Featured Products, Gold Price Widget)
- [ ] Trang danh sách sản phẩm + Sidebar Filter
- [ ] Trang chi tiết sản phẩm (Ảnh, 4C, Certificate, Thêm giỏ hàng, Share)
- [ ] Giỏ hàng (Drag & Drop) & Checkout (Gift Mode)
- [ ] Đăng ký / Đăng nhập (Social Login)
- [ ] Profile & Lịch sử đơn hàng
- [ ] Trang thông tin Kim cương & Đá quý
- [ ] Trang Tra cứu Chứng chỉ (QR Scan)
- [ ] Trang Giá Vàng Hôm Nay (Live Dashboard + Chart)

### Phase 4: Admin Dashboard
- [ ] Dashboard tổng quan (KPIs, Doanh thu)
- [ ] Quản lý Sản phẩm (CRUD + Upload ảnh)
- [ ] Quản lý Đơn hàng (cập nhật trạng thái)
- [ ] Quản lý Khách hàng
- [ ] Báo cáo Doanh thu (theo ngày/tháng/năm)
- [ ] Quản lý Master Data & Inquiry

### Phase 5: Advanced Features & Deploy
- [ ] Background Job (Gold Price Sync)
- [ ] Email Notifications (SendGrid)
- [ ] Wishlist, Reviews, 2FA
- [ ] AI Chatbot (nếu còn thời gian)
- [ ] Deploy Cloud + CI/CD (GitHub Actions)
- [ ] Responsive, Performance Optimization

---

*Tài liệu này được soạn thảo dựa trên yêu cầu đề bài gốc kết hợp với nghiên cứu thực tiễn về ngành thương mại điện tử trang sức cao cấp. Mọi quyết định thiết kế đều có thể được thảo luận và điều chỉnh trong quá trình phát triển.*
