# Teacher Portfolio - Flask Website

Website cá nhân của giáo viên, viết bằng Flask. Bao gồm:
- Trang chủ (giới thiệu + ảnh đại diện)
- Bài giảng (danh sách, mô tả, link tải)
- Video dạy học (nhúng YouTube)
- Tài liệu tải về (PDF, Word, PowerPoint)
- Liên hệ (form gửi email)

---

## 🚀 Chạy trên máy cá nhân

```bash
pip install -r requirements.txt
python app.py
```
→ Mở trình duyệt tại: http://127.0.0.1:5000/

---

## 🌐 Deploy lên Render

1. Push code này lên GitHub:
```bash
git init
git add .
git commit -m "Initial commit - Teacher Portfolio"
git branch -M main
git remote add origin https://github.com/Nguyen-Ngoc-Hung-HV/teacher-portfolio.git
git push -u origin main
```

2. Vào [Render](https://render.com) → **New Web Service**
   - Kết nối repo GitHub này
   - **Build Command**:
     ```bash
     pip install -r requirements.txt
     ```
   - **Start Command**:
     ```bash
     gunicorn app:app
     ```

3. Deploy thành công → sẽ có link dạng:
```
https://teacher-portfolio.onrender.com
```

---

✅ Mỗi khi chỉnh sửa code → chỉ cần:
```bash
git add .
git commit -m "Update"
git push
```
Render sẽ tự động cập nhật website mới nhất.
