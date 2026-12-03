<p align="center">
  <img width="670" height="531" alt="تصویر چالش Repetitions" src="https://github.com/user-attachments/assets/129a4e16-63c9-4678-8999-291afb76c26c" />
</p>

<br>

<details>
<summary dir="rtl"><strong>❓ متن سؤال</strong></summary>

<br>

<div dir="rtl">

آیا می‌توانید محتوای این فایل را درک کنید؟

فایل دانلودشده:

</div>

```text
enc_flag
```

</details>

<br>

<details>
<summary dir="rtl"><strong>💡 سرنخ</strong></summary>

<br>

<div dir="rtl">

چند بار Decode کردن همیشه می‌تواند مفید باشد.

این سرنخ به ما می‌گوید که فایل احتمالاً فقط یک لایه کدگذاری ندارد. ممکن است بعد از هر بار رمزگشایی، دوباره یک رشته کدگذاری‌شده به دست بیاوریم؛ بنابراین باید خروجی هر مرحله را بررسی کنیم و در صورت نیاز، رمزگشایی را ادامه دهیم.

</div>

</details>

<br>

<details>
<summary dir="rtl"><strong>🛠️ راه حل</strong></summary>

<br>

<div dir="rtl">

ابتدا فایل‌های موجود در مسیر فعلی را با دستور زیر مشاهده کردیم:

</div>

<p align="center">
  <img width="701" height="227" alt="مشاهده فایل‌های موجود در مسیر فعلی" src="https://github.com/user-attachments/assets/7ed19f15-12ff-4d89-9751-3986355e86f6" />
</p>

<div dir="rtl">

در میان فایل‌های موجود، فایل <code>enc_flag</code> را پیدا کردیم و محتوای آن را بررسی کردیم.

محتوای فایل یک رشته طولانی شامل حروف انگلیسی، اعداد و علامت <code>=</code> بود. این ساختار یکی از نشانه‌های رایج کدگذاری Base64 است:

</div>

```text
حروف بزرگ و کوچک انگلیسی
اعداد
کاراکترهای + و /
علامت = در انتهای داده برای Padding
```

<div dir="rtl">

بنابراین اولین حدس ما این بود که محتوای فایل با Base64 کدگذاری شده است.

</div>

<blockquote dir="rtl">
<strong>📝 نکته</strong>
<br><br>
وجود علامت <code>=</code> به‌تنهایی Base64 بودن داده را قطعی نمی‌کند؛ اما وقتی در کنار ساختار معمول این کدگذاری قرار بگیرد، می‌تواند نشانه‌ای مهم باشد.
</blockquote>

<div dir="rtl">

برای رمزگشایی اولین لایه، از ابزار <code>base64</code> با گزینه <code>-d</code> استفاده کردیم.

</div>

<p align="center">
  <img width="714" height="185" alt="رمزگشایی اولین لایه Base64" src="https://github.com/user-attachments/assets/1388eaf9-12a2-44ed-9986-40deab4171fa" />
</p>

<div dir="rtl">

بعد از بررسی خروجی، متوجه شدیم که متن به‌دست‌آمده همچنان شبیه یک رشته Base64 است؛ بنابراین رمزگشایی هنوز تمام نشده بود.

</div>

<p align="center">
  <img width="713" height="167" alt="بررسی خروجی رمزگشایی و مشاهده لایه بعدی" src="https://github.com/user-attachments/assets/f42691f8-9f29-4cdd-89ca-ec44b6bb03ed" />
</p>

<div dir="rtl">

در نتیجه، همین روند را تکرار کردیم: خروجی هر مرحله را بررسی کردیم و تا زمانی که داده همچنان به شکل Base64 بود، یک مرحله دیگر آن را Decode کردیم.

</div>

<p align="center">
  <img width="712" height="146" alt="مرحله سوم رمزگشایی" src="https://github.com/user-attachments/assets/ccf8823a-4dc0-4803-98c4-fdcaa717bbf6" />
</p>

<p align="center">
  <img width="733" height="145" alt="مرحله چهارم رمزگشایی" src="https://github.com/user-attachments/assets/0b702b77-9f98-4bed-a5dd-933a10529f58" />
</p>

<p align="center">
  <img width="733" height="145" alt="مرحله پنجم رمزگشایی" src="https://github.com/user-attachments/assets/407f7ce6-ace0-4ece-b549-b15afe487392" />
</p>

<p align="center">
  <img width="686" height="132" alt="مرحله ششم رمزگشایی" src="https://github.com/user-attachments/assets/2d94ed5f-f13c-4075-b05b-ead66cb9af44" />
</p>

<p align="center">
  <img width="489" height="132" alt="مرحله پایانی رمزگشایی" src="https://github.com/user-attachments/assets/683f9eb6-8c1c-4748-ba0b-2fcc1a0401f5" />
</p>

<div dir="rtl">

با تکرار رمزگشایی و حذف لایه‌های متوالی Base64، در نهایت به متن اصلی رسیدیم و فلگ را به دست آوردیم.

</div>

<blockquote dir="rtl">
<strong>📝 نکته</strong>
<br><br>
گزینه <code>-d</code> مخفف <code>decode</code> است و برای رمزگشایی داده‌های Base64 استفاده می‌شود. در این نوع چالش‌ها، پس از هر بار Decode باید خروجی را بررسی کنیم؛ چون ممکن است داده چندین لایه کدگذاری‌شده داشته باشد.
</blockquote>

</details>

<br>

<details>
<summary dir="rtl"><strong>🚩 فلگ نهایی ✅</strong></summary>

<br>

```text
picoCTF{base64_n3st3d_dic0d!n8_d0wnl04d3d_4557ec3e}
```

</details>
