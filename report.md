# Stored XSS into HTML Context with Nothing Encoded

## الملخص والخطورة
* **الثغرة:** Cross-Site Scripting (Stored XSS)
* **الخطورة:** High (CVSS v3.1: `6.8`–`7.1` حسب سياق الاستخدام)
* **المسار والباراميتر المتأثر:** `POST /post/comment` (حقول التعليق/البيانات المخزنة)

## إيه اللي حصل؟
التطبيق بيستقبل مدخلات المستخدم في إرسال التعليقات ويخزنها ثم يعرضها مباشرة جوه كود الـ HTML في صفحة المقال من غير ما يعمل لها `HTML Encoding` أو يعقم الرموز الخاصة زي `<` و `>`، وده خلى المتصفح ينفذ كود JavaScript كجزء من الصفحة لكل زائر يفتحها.

## إثبات الثغرة (PoC)
1. التقطت طلب إرسال التعليق في `Burp Repeater` (`POST /post/comment`) وتتبعت استجابة السيرفر (`302 Found`):

POST /post/comment HTTP/2
Host: <lab-id>.web-security-academy.net
<img width="1920" height="1080" alt="Screenshot 2026-11-26 175840" src="https://github.com/user-attachments/assets/63933567-168f-4f7b-9949-3598acbc16ce" />


2. أرسلت Payload لتنفيذ كود JavaScript جوه التعليق، ولما تم عرض الصفحة اتنفذ الكود في المتصفح واتحل اللاب:

<script>alert(1)</script>Screenshot 2026-11-26 175956)*
<img width="1920" height="1080" alt="Screenshot 2026-11-26 175956" src="https://github.com/user-attachments/assets/9c0c0834-0048-45f8-a133-d365899b3983" />


## التأثير
بما إن الكود مخزن في السيرفر، أي مستخدم أو زائر بيفتح الصفحة المصابة هيتنفذ في متصفحه كود JavaScript تلقائياً من غير ما يحتاج يضغط على رابط خارجي، وده بيرفع خطورة سرقة بيانات الجلسة (`Session Hijacking`) أو تنفيذ إجراءات نيابة عن المستخدمين.

## الحل المقترح
* تطبيق **Context-Aware Output Encoding** عند عرض أي بيانات مخزنة جوه الـ HTML (تحويل `<` لـ `&lt;` و `>` لـ `&gt;`).
* تفعيل سياسة **Content Security Policy (CSP)** مناسبة وتأمين الكوكيز بـ `HttpOnly` و `Secure`.
*
