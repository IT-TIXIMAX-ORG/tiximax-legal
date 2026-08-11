# Tiximax — Văn bản pháp lý công khai

Repo này đăng các văn bản pháp lý của **CÔNG TY CỔ PHẦN TIXIMAX** qua GitHub Pages.

| File | Nội dung | URL công khai |
|---|---|---|
| `index.html` | Chính sách quyền riêng tư — Tiximax Warehouse Scanner (ba thứ tiếng VI/EN/JA) | https://it-tiximax-org.github.io/tiximax-legal/ |

---

## ⚠️ REPO NÀY PHẢI LUÔN PUBLIC — ĐỪNG ĐÓNG LẠI

GitHub Pages (gói Free) **chỉ chạy trên repo public**. Chuyển repo này về private sẽ gây ra chuỗi sau:

1. GitHub Pages **tự động tắt**
2. URL chính sách **chết ngay lập tức** (404)
3. Người kiểm duyệt Google bấm vào không mở được
4. **Ứng dụng trên CH Play vi phạm chính sách User Data → bị gắn cờ hoặc gỡ khỏi cửa hàng**

Điều nguy hiểm nhất: **sẽ không có ai báo cho bạn biết.** App vẫn chạy bình thường trên máy nhân viên, cho tới lúc Google quét lại và gỡ.

### "Public" ở đây không lộ gì cả

Google **bắt buộc** chính sách quyền riêng tư phải nằm ở *"URL công khai, ai cũng truy cập được, không chặn theo vùng"*. Repo này chỉ chứa đúng văn bản mà **bản thân nó sinh ra để công khai**. Không có mã nguồn, không có cấu hình, không có bí mật nào ở đây.

---

## ⚠️ ĐỪNG sửa `index.html` bằng tay

File này được **sinh tự động** từ mã nguồn ứng dụng (repo `TIXIMAX-MOBILE-SCANNER`, private):

```
constants/privacyPolicy.ts          ← SỬA NỘI DUNG Ở ĐÂY
        │
        ├──→ trong app : tab Cá nhân → Chính sách quyền riêng tư
        │
        └──→ node scripts/make-privacy-policy-html.js
                    → store/privacy-policy.html
                    → copy sang repo này thành index.html
```

Vì sao phải làm vậy: theo quy định của Google, chính sách phải hiện **cả trên trang CH Play lẫn bên trong app** (app xin quyền `CAMERA` → dữ liệu nhạy cảm). Hai nơi hiển thị, nhưng **một nội dung duy nhất**.

Sửa thẳng file HTML này sẽ khiến **app nói một đằng, link Google đọc một nẻo**. Với văn bản pháp lý đó là rủi ro thật — và không ai phát hiện ra bằng mắt. Repo app có test tự động chặn việc này (`__tests__/privacy-policy-single-source.test.ts`).

---

## Cập nhật nội dung chính sách

```bash
# trong repo TIXIMAX-MOBILE-SCANNER
1. Sửa constants/privacyPolicy.ts   (đủ cả ba bản VI / EN / JA)
2. node scripts/make-privacy-policy-html.js
3. npm test                          # test sẽ đỏ nếu quên bước 2
4. Copy store/privacy-policy.html → repo này, đổi tên thành index.html
5. Commit + push → GitHub Pages tự cập nhật sau ~1 phút
```

Nhớ sửa cả `PRIVACY_POLICY_UPDATED` (ngày cập nhật) — Google và người dùng đều nhìn vào đó.

---

## ⚠️ Bước 4 rất dễ quên — và không có gì báo cho bạn biết

Test tự động trong repo app chỉ canh được `constants/privacyPolicy.ts` và `store/privacy-policy.html`
đồng bộ với nhau. Nó **không biết** repo này có được cập nhật hay không.

Đã xảy ra thật, phát hiện ngày 11/08/2026: trang công khai đứng yên ở bản **17/07/2026** trong khi
mã nguồn đã đi trước **hai đợt** — bản tiếng Nhật thêm ngày 07/08 chưa từng được đăng, và phần khai
báo iOS thu âm thanh kèm video sửa ngày 10/08 cũng chưa lên.

Hậu quả nếu để lâu: app nói một đằng, đường link mà Google và Apple đọc nói một nẻo. Với văn bản
pháp lý, đó là mâu thuẫn không cãi được khi bị đối chiếu lúc xét duyệt.

**Cứ sửa chính sách là phải làm luôn bước 4.** Không có bước 4 thì coi như chưa sửa gì cả.
