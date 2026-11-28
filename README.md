# Portfolio Web Tĩnh (1-Page GitHub Pages Ready)

Thư mục này chứa trang Portfolio cá nhân `index.html` (song ngữ Anh - Việt, responsive trên cả desktop và điện thoại), chỉ đưa đúng 2 sản phẩm tự làm thật (`KhoVận WMS` và `HCMIU Student Bot`) cùng hồ sơ HCMIU chuẩn.

## Cách bật link Portfolio công khai miễn phí trong 30 giây bằng `gh` (đã đăng nhập sẵn `hiephoiu`)

Khi bạn muốn tạo repo public `hiephoiu.github.io` để lấy link vĩnh viễn `https://hiephoiu.github.io/`, chạy đúng 4 dòng lệnh sau trong Terminal:

```bash
cd /Users/hohiep/freelance-hub/portfolio
git init -b main
git add index.html
git commit -m "Publish personal portfolio"
gh repo create hiephoiu.github.io --public --source=. --remote=origin --push
```

Sau khi push xong:
1. Mở `https://github.com/hiephoiu/hiephoiu.github.io/settings/pages` (hoặc đợi GitHub Pages tự kích hoạt nhánh `main` `/` root).
2. Sau 1-2 phút, link portfolio thật sẽ hoạt động tại `https://hiephoiu.github.io/` để điền vào mọi form ứng tuyển và gửi khách quốc tế.
