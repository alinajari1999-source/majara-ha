# فضای ما 💝

اپلیکیشن خصوصی برای دو نفر — چت، صندوق مخفی، پیام مخفی روزانه، دکمه دلتنگی و حال روز.

## نحوه استفاده

این یه فایل HTML تکی (`index.html`) هست که از Supabase به‌عنوان دیتابیس آنلاین استفاده می‌کنه.

### میزبانی روی GitHub Pages
1. این ریپو رو وارد GitHub کن (یا فورک کن)
2. برو به Settings → Pages
3. از Branch، `main` رو انتخاب کن و Save بزن
4. بعد از چند دقیقه یه لینک از این شکل بهت میده:
   `https://USERNAME.github.io/REPO-NAME/`

### تبدیل به APK (با AppsGeyser)
1. لینک GitHub Pages بالا رو کپی کن
2. برو به appsgeyser.com
3. گزینه‌ی Website to App رو انتخاب کن
4. لینکت رو وارد کن و اپ رو بساز

### تنظیمات دیتابیس
قبل از استفاده باید مقادیر `SUPABASE_URL` و `SUPABASE_KEY` رو در ابتدای فایل `index.html` با اطلاعات پروژه خودت در [supabase.com](https://supabase.com) جایگزین کنی.

کد SQL لازم برای ساخت جدول:
```sql
CREATE TABLE app_data (key TEXT PRIMARY KEY, value TEXT);
ALTER TABLE app_data ENABLE ROW LEVEL SECURITY;
CREATE POLICY "open" ON app_data FOR ALL USING (true) WITH CHECK (true);
```

## امکانات
- چت لحظه‌ای (متن، عکس، ویس)
- صندوق مخفی با رمز دلخواه (متن، عکس، ویس)
- پیام مخفی روزانه که فقط وقتی هر دو نفر آماده باشن باز میشه
- دکمه دلتنگی
- ثبت حال روز

## ورود
هر کاربر اولین بار که اسمش رو وارد می‌کنه، یه رمز دلخواه برای خودش می‌ذاره. دفعات بعد باید همون رمز رو بزنه.
