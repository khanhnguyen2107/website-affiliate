# 🌍 Website Translation Guide

## Tổng Quan Dịch Thuật

Website hiện hỗ trợ **5 ngôn ngữ** với bộ dịch hoàn chỉnh:

| Ngôn Ngữ | Mã | Số Key Dịch |
|----------|-----|------------|
| **English** | `en` | 70+ |
| **Tiếng Việt** | `vi` | 70+ |
| **中文 (Trung Quốc)** | `zh` | 70+ |
| **日本語 (Nhật)** | `ja` | 70+ |
| **한국어 (Hàn Quốc)** | `ko` | 70+ |

---

## 📋 Danh Sách Các Phần Được Dịch

### 1. **Navigation (Điều Hướng)**
```
nav.home       - Trang chủ
nav.about      - Trang giới thiệu
nav.guide      - Hướng dẫn
nav.strategy   - Chiến lược
nav.promotions - Khuyến mãi
nav.affiliate  - Affiliate
```

### 2. **Home Section (Trang Chủ)**
```
home.title              - Tiêu đề chính
home.subtitle           - Phụ đề
home.description        - Mô tả
home.cta.primary        - Nút chính
home.cta.secondary      - Nút phụ
home.earn.income        - Kiếm thu nhập thụ động
home.safe.secure        - An toàn
home.grow.profit        - Phát triển lợi nhuận
```

### 3. **About Section (Giới Thiệu)**
```
about.title             - Tiêu đề trang
about.how-to-register   - Cách đăng ký
about.step1-5           - Các bước đăng ký (1-5)
about.benefits          - Những lợi ích
about.benefit1-4        - Các lợi ích cụ thể (1-4)
about.choose.platform   - Chọn nền tảng
about.click.link        - Nhấp liên kết
about.fill.info         - Điền thông tin
about.confirm.email     - Xác nhận email
about.start.earning     - Bắt đầu kiếm tiền
```

### 4. **Guide Section (Hướng Dẫn)**
```
guide.title             - Tiêu đề hướng dẫn
guide.basics            - Nguyên tắc cơ bản
guide.basics.desc       - Mô tả chi tiết
guide.responsible       - Chơi có trách nhiệm
guide.responsible.1-4   - Các lưu ý (1-4)
guide.bankroll          - Quản lý vốn
guide.bankroll.desc     - Mô tả quản lý vốn
guide.step1.title-5     - Các bước hướng dẫn
guide.step1.desc-5      - Mô tả các bước
```

### 5. **Strategy Section (Chiến Lược)**
```
strategy.title          - Tiêu đề chiến lược
strategy.martingale     - Chiến lược Martingale
strategy.martingale.desc
strategy.paroli         - Chiến lược Paroli
strategy.paroli.desc
strategy.probability    - Phân tích xác suất
strategy.probability.desc
strategy.limits         - Đặt giới hạn
strategy.limits.desc
```

### 6. **Promotions Section (Khuyến Mãi)**
```
promo.title                - Tiêu đề khuyến mãi
promo.bitsler-freebitco   - Tên các nền tảng (7)
platform.hero.subtitle     - Phụ đề trang
platform.commission        - Hoa hồng
platform.current.offers    - Ưu đãi hiện tại
platform.min.deposit       - Số tiền tối thiểu
platform.visit             - Ghé thăm
platform.referral          - Liên kết giới thiệu
```

### 7. **Affiliate Section**
```
affiliate.title         - Tiêu đề chương trình
affiliate.desc          - Mô tả
```

### 8. **Footer (Chân Trang)**
```
footer.about            - Về chúng tôi
footer.contact          - Liên hệ
footer.privacy          - Chính sách bảo mật
footer.terms            - Điều khoản sử dụng
footer.responsible      - Chơi có trách nhiệm
footer.newsletter        - Đăng ký nhận tin
footer.follow           - Theo dõi
footer.copyright        - Bản quyền
```

### 9. **Forms (Biểu Mẫu)**
```
form.email              - Email
form.password           - Mật khẩu
form.name               - Họ tên
form.country            - Quốc gia
form.submit             - Gửi
form.agree              - Đồng ý điều khoản
```

### 10. **Platform Emojis (Biểu Tượng)**
```
platform.emoji.bitsler       - 🎰
platform.emoji.betfury       - 🔥
platform.emoji.wolfbet       - 🐺
platform.emoji.casinoroyale  - 👑
platform.emoji.cryptoplay    - 🎮
platform.emoji.bcgame        - ⚡
platform.emoji.freebitco     - 💎
```

---

## 🔧 Cách Sử Dụng Dịch Thuật

### Trong HTML
```html
<!-- Dịch tiêu đề -->
<h1 data-i18n="home.title">Kiếm tiền với Affiliate Gaming</h1>

<!-- Dịch nội dung -->
<p data-i18n="home.description">Mô tả chi tiết...</p>

<!-- Dịch placeholder -->
<input data-i18n-placeholder="form.email" placeholder="Email">
```

### Trong JavaScript
```javascript
// Lấy bản dịch cho ngôn ngữ hiện tại
const text = getTranslation('home.title');

// Thay đổi ngôn ngữ
setLanguage('vi');  // Tiếng Việt
setLanguage('en');  // Tiếng Anh
setLanguage('zh');  // Tiếng Trung
setLanguage('ja');  // Tiếng Nhật
setLanguage('ko');  // Tiếng Hàn
```

---

## 📝 Cấu Trúc Dữ Liệu Dịch Thuật

Tất cả dịch thuật được lưu trữ trong object `translations` trong `js/main.js`:

```javascript
const translations = {
  vi: {
    'nav.home': 'Trang Chủ',
    'nav.about': 'Giới Thiệu',
    // ... 70+ keys
  },
  en: {
    'nav.home': 'Home',
    'nav.about': 'About',
    // ... 70+ keys
  },
  zh: { /* ... */ },
  ja: { /* ... */ },
  ko: { /* ... */ }
};
```

---

## ✨ Các Tính Năng Dịch Thuật

### 1. **Lưu Trữ Tự Động**
- Lựa chọn ngôn ngữ được lưu tự động vào `localStorage`
- Người dùng quay lại sẽ thấy ngôn ngữ đã chọn

### 2. **Cập Nhật Động**
- Khi thay đổi ngôn ngữ, tất cả nội dung cập nhật ngay lập tức
- Không cần tải lại trang

### 3. **Hỗ Trợ Placeholder**
- Placeholder trong form cũng được dịch
- Sử dụng `data-i18n-placeholder` attribute

### 4. **Mở Rộng Dễ Dàng**
- Có thể thêm ngôn ngữ mới dễ dàng
- Chỉ cần thêm một object mới vào `translations`

---

## 🚀 Thêm Ngôn Ngữ Mới

### Bước 1: Thêm Object Dịch
```javascript
const translations = {
  // ... các ngôn ngữ hiện tại
  pt: {  // Tiếng Bồ Đào Nha
    'nav.home': 'Início',
    'nav.about': 'Sobre',
    // ... thêm tất cả keys
  }
};
```

### Bước 2: Thêm Vào Dropdown Menu
```html
<li data-lang="pt"><i class="fas fa-check"></i> Português</li>
```

### Bước 3: Cập Nhật CSS (nếu cần)
- Nếu ngôn ngữ mới cần font đặc biệt, cập nhật `css/style.css`

---

## 📊 Thống Kê Dịch Thuật

- **Tổng số keys dịch**: 70+
- **Tổng số ngôn ngữ**: 5
- **Tổng số bản dịch**: 350+
- **Thời gian dịch**: < 1 giây
- **Kích thước file**: ~25 KB (tất cả dịch trong 1 file)

---

## 🔍 Kiểm Tra Dịch Thuật

### Trong Trình Duyệt
1. Mở DevTools (F12)
2. Thay đổi ngôn ngữ từ dropdown
3. Kiểm tra nội dung cập nhật

### Trong Console
```javascript
// Xem ngôn ngữ hiện tại
console.log(currentLanguage);

// Lấy bản dịch
console.log(getTranslation('home.title'));

// Thay đổi ngôn ngữ
setLanguage('ja');
```

---

## 💡 Mẹo Bổ Sung

### 1. **Sắp Xếp Keys Logic**
Các keys được sắp xếp theo phần:
- Navigation
- Home
- About
- Guide
- Strategy
- Promotions
- Affiliate
- Footer
- Forms

### 2. **Đặt Tên Keys Rõ Ràng**
- Sử dụng dấu chấm để phân chia: `section.subsection`
- Ví dụ: `guide.step1.title`, `guide.step1.desc`

### 3. **Giữ Tính Nhất Quán**
- Cùng một thuật ngữ dùng một bản dịch
- Ví dụ: "Commission" luôn dịch giống nhau

---

## 📞 Hỗ Trợ Thêm Ngôn Ngữ

Để thêm ngôn ngữ mới, vui lòng:
1. Chuẩn bị bộ dịch hoàn chỉnh cho 70+ keys
2. Thêm vào `translations` object trong `js/main.js`
3. Thêm nút ngôn ngữ vào tất cả 6 trang HTML
4. Kiểm tra tính nhất quán trong bản dịch

---

**Cập nhật lần cuối**: December 31, 2025  
**Phiên bản**: 1.0  
**Trạng thái**: ✅ Hoàn chỉnh - Tất cả 5 ngôn ngữ được dịch đầy đủ
