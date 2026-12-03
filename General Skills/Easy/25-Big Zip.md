<p align="center">
  <img width="670" height="497" alt="Big Zip - Challenge" src="https://github.com/user-attachments/assets/be8efd47-23cf-47f5-96ac-88a425c1b148" />
</p>

<br>

<details>
<summary dir="rtl"><strong>❓ متن سؤال</strong></summary>

<br>

<div dir="rtl">

این فایل ZIP را از حالت فشرده خارج کنید و فلگ را پیدا کنید.

فایل دانلودشده:

</div>

```text
big-zip-files.zip
```

</details>

<br>

<details>
<summary dir="rtl"><strong>💡 سرنخ</strong></summary>

<br>

<div dir="rtl">

آیا می‌توان به دستور <code>grep</code> گفت تمام فایل‌های یک پوشه و زیرپوشه‌های آن را بررسی کند؟

این سرنخ به قابلیت جست‌وجوی بازگشتی (Recursive) در دستور <code>grep</code> اشاره دارد. با استفاده از این قابلیت می‌توانیم بدون باز کردن تک‌تک فایل‌ها، عبارت موردنظر را در تمام فایل‌های پوشه و زیرپوشه‌های آن جست‌وجو کنیم.

</div>

</details>

<br>

<details>
<summary dir="rtl"><strong>🛠️ راه حل</strong></summary>

<br>

<div dir="rtl">

ابتدا فایل‌های موجود در مسیر فعلی را مشاهده می‌کنیم. سپس فایل ZIP دانلودشده را با دستور زیر از حالت فشرده خارج می‌کنیم:

</div>

```bash
unzip big-zip-files.zip
```

<p align="center">
  <img width="614" alt="استخراج فایل ZIP" src="https://github.com/user-attachments/assets/56f76f7c-e3d4-4604-8135-661bb344abad" />
</p>

<blockquote dir="rtl">
<strong>📝 نکته</strong>
<br><br>
دستور <code>unzip</code> برای استخراج فایل‌ها و پوشه‌های موجود در آرشیوهایی با فرمت ZIP استفاده می‌شود.
</blockquote>

<br>

<div dir="rtl">

پس از استخراج فایل، وارد پوشه ایجادشده می‌شویم و محتویات آن را همراه با اطلاعات کامل نمایش می‌دهیم:

</div>

```bash
cd big-zip-files
ls -la
```

<p align="center">
  <img width="789" alt="ورود به پوشه و مشاهده محتویات آن" src="https://github.com/user-attachments/assets/05784349-a2dc-4b60-938b-7a62e019b61b" />
</p>

<div dir="rtl">

با توجه به اینکه تعداد فایل‌ها زیاد است، بررسی تک‌تک آن‌ها روش مناسبی نیست. از طرفی، فلگ‌های picoCTF معمولاً با عبارت زیر شروع می‌شوند:

</div>

```text
picoCTF{
```

<div dir="rtl">

پس می‌توانیم با استفاده از دستور <code>grep</code> همین عبارت را در تمام فایل‌های پوشه جست‌وجو کنیم. برای اینکه جست‌وجو علاوه بر پوشه فعلی، تمام زیرپوشه‌ها را نیز شامل شود، از گزینه <code>-R</code> استفاده می‌کنیم:

</div>

```bash
grep -R "picoCTF{" .
```

<p align="center">
  <img width="1280" alt="جست‌وجوی بازگشتی فلگ در فایل‌ها" src="https://github.com/user-attachments/assets/50d9b464-9e28-4f77-87c7-ad7cfb338168" />
</p>

<div dir="rtl">

با اجرای این دستور، تمام فایل‌های موجود در پوشه فعلی و زیرپوشه‌های آن بررسی می‌شوند و خطی که عبارت موردنظر را داشته باشد، نمایش داده می‌شود. در نتیجه فلگ چالش را پیدا می‌کنیم.

</div>

<blockquote dir="rtl">
<strong>📝 نکته</strong>
<br><br>
دستور <code>grep</code> برای جست‌وجوی یک کلمه، عبارت یا الگو در محتوای فایل‌ها استفاده می‌شود. این دستور خط‌هایی را نمایش می‌دهد که عبارت موردنظر در آن‌ها پیدا شده باشد.
</blockquote>

<blockquote dir="rtl">
<strong>📝 نکته</strong>
<br><br>
گزینه <code>-R</code> جست‌وجو را به‌صورت بازگشتی (Recursive) انجام می‌دهد؛ یعنی علاوه بر پوشه فعلی، تمام زیرپوشه‌ها را نیز بررسی می‌کند.
</blockquote>

<blockquote dir="rtl">
<strong>📝 نکته</strong>
<br><br>
نقطه (<code>.</code>) در دستور <code>grep -R "picoCTF{" .</code> به مسیر پوشه فعلی اشاره می‌کند؛ بنابراین جست‌وجو از همان پوشه‌ای شروع می‌شود که در آن قرار داریم.
</blockquote>

</details>

<br>

<details>
<summary dir="rtl"><strong>🚩 فلگ نهایی ✅</strong></summary>

<br>

```text
picoCTF{gr3p_15_m4g1c_ef8790dc}
```

</details>
