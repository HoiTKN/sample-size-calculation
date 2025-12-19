# 🧮 Retrospective Sampling Calculator v2.0

**Universal QC Tool** - Công cụ tính cỡ mẫu kiểm tra lùi (Retrospective Inspection) theo phương pháp LTPD.

Áp dụng cho **mọi ngành hàng**: Thực phẩm, Dược phẩm, Điện tử, May mặc, Ô tô, Đóng gói...

![Version](https://img.shields.io/badge/version-2.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## 🎯 Vấn đề giải quyết

Khi kiểm tra chất lượng theo tần suất (VD: 2h/lần) và phát hiện lỗi vượt AQL:
- **Câu hỏi:** Phải kiểm bao nhiêu mẫu để release lô hàng trước đó?
- **Thách thức:** Kiểm 100% quá tốn kém, nhưng kiểm quá ít không đảm bảo chất lượng
- **Giải pháp:** Sử dụng LTPD Sampling với cỡ mẫu được tính toán khoa học

## ✨ Tính năng

- ✅ **Universal Design** - Sử dụng cho mọi ngành hàng
- ✅ **Chọn Defect Type** - U (Unacceptable), C (Critical), M (Major), m (Minor)
- ✅ **Chọn AQL chuẩn ISO 2859** - Từ 0 đến 10%
- ✅ **Tự động tính LTPD & cỡ mẫu** theo công thức khoa học
- ✅ **Theo dõi kết quả kiểm tra** từng sub-lot
- ✅ **Hướng dẫn release** tự động dựa trên kết quả
- ✅ **Tùy chỉnh nâng cao** - Nhập LTPD & β tùy ý

## 🚀 Demo & Deploy

### Xem Demo
Mở file `index.html` trực tiếp trong browser - không cần server!

### Deploy lên GitHub Pages

1. **Tạo repository mới** trên GitHub
2. **Upload file** `index.html` và `README.md`
3. **Vào Settings → Pages** → Source: main branch
4. **Truy cập** tại: `https://<username>.github.io/<repo-name>/`

## 📖 Hướng dẫn sử dụng

### Step 1: Phân loại lỗi
```
┌─────────────────────────────────────────────────────────────┐
│  1. Nhập tên lỗi (tùy chọn)                                │
│  2. Chọn Defect Type: U / C / M / m                        │
│  3. Chọn AQL từ dropdown (0 - 10%)                         │
│  4. Chọn tính chất: Liên tục / Gián đoạn                   │
└─────────────────────────────────────────────────────────────┘
```

### Step 2: Nhập thông số sản xuất
```
┌─────────────────────────────────────────────────────────────┐
│  • Thời gian hold (phút): 120                              │
│  • Tốc độ line (đơn vị/giờ): 3000                          │
│  • Chia sub-lot: 15 / 30 / 45 / 60 phút                    │
└─────────────────────────────────────────────────────────────┘
```

### Step 3: Xem kết quả tính toán
```
┌─────────────────────────────────────────────────────────────┐
│  📊 Tổng sản lượng hold    │  📦 Số sub-lot                │
│  🎯 CỠ MẪU CẦN KIỂM (n)    │  ✅ Độ tin cậy                │
│                                                             │
│  LTPD, β, Confidence Level được tính tự động               │
└─────────────────────────────────────────────────────────────┘
```

### Step 4: Theo dõi & Quyết định Release
```
┌─────────────────────────────────────────────────────────────┐
│  Click ✓ (PASS) hoặc ✗ (FAIL) cho từng sub-lot            │
│                                                             │
│  Quy tắc Release:                                          │
│  • Type U/C (AQL=0): Cần 2 sub-lot PASS liên tiếp          │
│  • Type M/m: Cần 1 sub-lot PASS                            │
└─────────────────────────────────────────────────────────────┘
```

## 📊 Bảng mapping tham số

| Defect Type | AQL | LTPD | β (Consumer Risk) | Confidence | Cỡ mẫu (n) |
|-------------|-----|------|-------------------|------------|------------|
| U (Unacceptable) | 0% | 0.5-1% | 1% | 99% | 459-919 |
| C (Critical) | ≤0.65% | ≈3×AQL | 5% | 95% | 99-200 |
| M (Major) | ≤2.5% | ≈3×AQL | 5% | 95% | 45-85 |
| m (Minor) | ≤6.5% | ≈3×AQL | 10% | 90% | 15-35 |

## 📐 Công thức tính

### LTPD Sampling với c=0 (Zero Acceptance)

```
n = ln(β) / ln(1 - LTPD)
```

Trong đó:
- **n** = Cỡ mẫu cần kiểm
- **β** = Consumer's Risk (rủi ro người tiêu dùng)
- **LTPD** = Lot Tolerance Percent Defective

### Ví dụ tính toán

```
Lỗi Critical, AQL = 1%
→ LTPD = 3% (≈3×AQL)
→ β = 5%
→ n = ln(0.05) / ln(1 - 0.03)
→ n = ln(0.05) / ln(0.97)
→ n = -2.996 / -0.0305
→ n ≈ 99 mẫu
```

## ⚙️ Tùy chỉnh nâng cao

### Nhập LTPD & β tùy ý

Tick checkbox "Tùy chỉnh LTPD & Consumer's Risk" để nhập:
- **LTPD (%)**: Tỉ lệ lỗi tối đa chấp nhận được
- **β (%)**: Consumer's Risk - thường là 1%, 5%, hoặc 10%

### Thêm giá trị AQL tùy chỉnh

Chọn "Nhập giá trị khác..." trong dropdown AQL để nhập giá trị không có trong danh sách chuẩn.

## 📚 Tiêu chuẩn tham chiếu

- **ISO 2859-1**: Sampling procedures for inspection by attributes (AQL)
- **ISO 2859-2**: Sampling plans indexed by limiting quality (LQ/LTPD)
- **MIL-STD-1916**: DOD Test Method Standard
- **ASQ**: LTPD Sampling Methodology

## 🔧 Cấu trúc file

```
retrospective-sampling-calculator/
├── index.html          # Main application (standalone)
└── README.md           # Documentation
```

## 🤝 Đóng góp

1. Fork repository
2. Tạo branch: `git checkout -b feature/YourFeature`
3. Commit: `git commit -m 'Add YourFeature'`
4. Push: `git push origin feature/YourFeature`
5. Tạo Pull Request

## 📝 Changelog

### v2.0.0 (2024)
- ✨ Universal design - không còn gắn với database lỗi cụ thể
- ✨ Người dùng tự chọn Defect Type và AQL
- ✨ Hỗ trợ nhập LTPD & β tùy chỉnh
- ✨ Bảng tra cứu nhanh
- ✨ UI/UX cải thiện

### v1.0.0 (2024)
- 🎉 Initial release với database lỗi cố định

## 📄 License

MIT License - Sử dụng tự do cho mục đích thương mại và phi thương mại.

---

⭐ **Nếu tool hữu ích, hãy cho một star!**

📧 **Góp ý & Hỗ trợ:** Tạo issue trên GitHub
