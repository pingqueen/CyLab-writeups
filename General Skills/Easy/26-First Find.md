<p align="center">
  <img width="662" height="409" alt="First Find - Challenge" src="https://github.com/user-attachments/assets/5f83e928-018f-4104-936c-8b3f54300db8" />
</p>

<br>

<details>
<summary dir="rtl"><strong>❓ متن سؤال</strong></summary>

<br>

<div dir="rtl">

آرشیو ZIP را از حالت فشرده خارج کنید و فایلی با نام زیر را پیدا کنید:

</div>

```text
uber-secret.txt
```

<div dir="rtl">

فایل دانلودشده:

</div>

```text
files.zip
```

</details>

<br>

<details>
<summary dir="rtl"><strong>🛠️ راه حل</strong></summary>

<br>

<div dir="rtl">

ابتدا فایل ZIP دانلودشده را با دستور زیر از حالت فشرده خارج می‌کنیم:

</div>

```bash
unzip files.zip
```

<p align="center">
  <img width="1023" alt="استخراج فایل ZIP" src="https://github.com/user-attachments/assets/ef5225f7-84b8-4107-8121-731be680a97b" />
</p>

<blockquote dir="rtl">
<strong>📝 نکته</strong>
<br><br>
دستور <code>unzip</code> برای استخراج فایل‌ها و پوشه‌های موجود در آرشیوهایی با فرمت ZIP استفاده می‌شود.
</blockquote>

<br>

<div dir="rtl">

پس از استخراج آرشیو، باید فایل موردنظر را در میان پوشه‌ها و زیرپوشه‌های ایجادشده پیدا کنیم.

برای این کار از دستور <code>find</code> استفاده می‌کنیم:

</div>

```bash
find . -type f -name 'uber-secret.txt'
```

<p align="center">
  <img width="863" alt="جست‌وجوی فایل با دستور find" src="https://github.com/user-attachments/assets/7390e4d6-1e24-41ae-8648-f61265f0ab46" />
</p>

<div dir="rtl">

خروجی دستور، مسیر فایل پیدا‌شده را نسبت به پوشه فعلی نمایش می‌دهد. برای درک بهتر دستور، اجزای آن را بررسی می‌کنیم:

- <code>find</code> دستور جست‌وجو در فایل‌ها و پوشه‌ها است.
- <code>.</code> یعنی جست‌وجو از پوشه فعلی آغاز شود و زیرپوشه‌های آن را نیز شامل شود.
- <code>-type f</code> مشخص می‌کند که فقط فایل‌های معمولی (Regular Files) بررسی شوند.
- <code>-name 'uber-secret.txt'</code> نام فایلی را که به دنبال آن هستیم مشخص می‌کند.

</div>

<blockquote dir="rtl">
<strong>📝 نکته</strong>
<br><br>
دستور <code>find</code> برای جست‌وجوی فایل‌ها و پوشه‌ها در لینوکس استفاده می‌شود. این دستور می‌تواند بر اساس نام، نوع، اندازه، زمان تغییر و ویژگی‌های دیگر جست‌وجو کند.
</blockquote>

<br>

<div dir="rtl">

حالا که مسیر فایل مشخص شده است، می‌توانیم با دستور <code>cat</code> محتوای آن را در ترمینال نمایش دهیم. به‌جای عبارت زیر، مسیر واقعی‌ای را قرار می‌دهیم که دستور <code>find</code> در مرحله قبل نمایش داده است:

</div>

```bash
cat <مسیر-فایل-پیداشده>
```

<p align="center">
  <img width="950" alt="نمایش محتوای فایل و فلگ نهایی" src="https://github.com/user-attachments/assets/a702c7c9-833a-473c-a9ae-f867e50a4198" />
</p>

<blockquote dir="rtl">
<strong>📝 نکته</strong>
<br><br>
دستور <code>cat</code> برای نمایش محتوای فایل‌های متنی در ترمینال استفاده می‌شود.
</blockquote>

<div dir="rtl">

با اجرای دستور و خواندن محتوای فایل، فلگ چالش را به دست می‌آوریم.

</div>

</details>

<br>

<details>
<summary dir="rtl"><strong>🚩 فلگ نهایی ✅</strong></summary>

<br>

```text
picoCTF{f1nd_15_f457_ab443fd1}
```

</details>
