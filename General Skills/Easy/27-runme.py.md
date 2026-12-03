<p align="center">
  <img width="661" alt="runme.py - Challenge" src="https://github.com/user-attachments/assets/0251b7f3-df54-40d5-9284-142dac56bdac" />
</p>

<br>

<details>
<summary dir="rtl"><strong>❓ متن سؤال</strong></summary>

<br>

<div dir="rtl">

اسکریپت Python با نام زیر را اجرا کنید تا فلگ نمایش داده شود:

</div>

```text
runme.py
```

<div dir="rtl">

برای دریافت فایل، می‌توانیم از مرورگر استفاده کنیم یا آن را در محیط Webshell با دستور <code>wget</code> دانلود کنیم.

</div>

</details>

<br>

<details>
<summary dir="rtl"><strong>💡 سرنخ‌ها</strong></summary>

<br>

<div dir="rtl">

اگر Python روی سیستم نصب باشد، می‌توانیم اسکریپت را به‌صورت عادی دانلود و اجرا کنیم.

در محیط Webshell نیز می‌توانیم آدرس فایل را کپی کرده و با دستور زیر آن را دانلود کنیم:

</div>

```bash
wget LINK
```

<div dir="rtl">

پس از دانلود فایل، برای اجرای برنامه از دستور زیر استفاده می‌کنیم:

</div>

```bash
python3 runme.py
```

</details>

<br>

<details>
<summary dir="rtl"><strong>🛠️ راه حل</strong></summary>

<br>

<div dir="rtl">

ابتدا فایل `runme.py` را با استفاده از مرورگر یا دستور <code>wget</code> دانلود می‌کنیم.

اگر از محیط Webshell استفاده می‌کنیم، دستور دانلود به شکل زیر خواهد بود. به‌جای <code>LINK</code> باید آدرس واقعی فایل را قرار دهیم:

</div>

```bash
wget LINK
```

<div dir="rtl">

پس از دانلود، برای اطمینان از قرار گرفتن فایل در مسیر فعلی، محتویات پوشه را با دستور زیر مشاهده می‌کنیم:

</div>

```bash
ls
```

<div dir="rtl">

حالا اسکریپت را با استفاده از مفسر Python 3 اجرا می‌کنیم:

</div>

```bash
python3 runme.py
```

<p align="center">
  <img width="315" alt="اجرای اسکریپت و نمایش فلگ" src="https://github.com/user-attachments/assets/9cd5e515-736b-4395-b68f-aaa33f3608e4" />
</p>

<div dir="rtl">

پس از اجرای موفق اسکریپت، فلگ در خروجی ترمینال نمایش داده می‌شود.

</div>

<blockquote dir="rtl">
<strong>📝 نکته</strong>
<br><br>
دستور <code>wget</code> برای دانلود فایل از طریق آدرس اینترنتی در ترمینال لینوکس استفاده می‌شود.
</blockquote>

<blockquote dir="rtl">
<strong>📝 نکته</strong>
<br><br>
دستور <code>python3</code> مفسر زبان برنامه‌نویسی Python 3 را اجرا می‌کند. با نوشتن نام یک فایل پایتون پس از آن، می‌توانیم اسکریپت موردنظر را اجرا کنیم.
</blockquote>

</details>

<br>

<details>
<summary dir="rtl"><strong>🚩 فلگ نهایی ✅</strong></summary>

<br>

```text
picoCTF{run_s4n1ty_run}
```

</details>
