# استكشاف أخطاء الإيميل في Supabase 🔧

## المشاكل الشائعة وحلولها:

### 1. **الإيميلات لا تصل** 📧❌

#### **تحقق من الإعدادات**:
```
https://supabase.com/dashboard/project/lculzrsgmiumsyolwrts/auth/settings
```

**تأكد من**:
- ☑️ **Enable email confirmations** مفعل
- ☑️ **Enable password reset** مفعل
- ☑️ **Site URL** صحيح: `https://aisleep-web-app-dupl-y7u9.bolt.host`
- ☑️ **Redirect URLs** يحتوي على: `https://aisleep-web-app-dupl-y7u9.bolt.host/reset-password`

#### **تحقق من مزود الإيميل**:
```
Authentication → Settings → SMTP Settings
```

**إذا كنت تستخدم Supabase المدمج**:
- تأكد أن **Use Supabase SMTP** مفعل
- لا تحتاج إعدادات SMTP إضافية

**إذا كنت تستخدم SMTP مخصص**:
- تأكد من صحة بيانات SMTP
- اختبر الاتصال

### 2. **رسائل الخطأ الشائعة**:

#### **"Email not confirmed"**:
```
Authentication → Settings → Email Auth
☑️ Disable "Confirm email" مؤقتاً للاختبار
```

#### **"Invalid redirect URL"**:
```
Authentication → URL Configuration
أضف: https://aisleep-web-app-dupl-y7u9.bolt.host/reset-password
```

#### **"SMTP configuration error"**:
```
Authentication → Settings → SMTP Settings
تحقق من بيانات الخادم
```

### 3. **خطوات الاختبار**:

#### **الخطوة 1: اختبار الإعدادات**
1. افتح الكونسول في المتصفح
2. اضغط "نسيت كلمة السر؟"
3. أدخل إيميلك
4. تحقق من رسائل الكونسول

#### **الخطوة 2: تحقق من السجلات**
```
https://supabase.com/dashboard/project/lculzrsgmiumsyolwrts/logs/auth-logs
```

#### **الخطوة 3: اختبار مع إيميل مختلف**
- جرب Gmail, Yahoo, Outlook
- تحقق من مجلد الرسائل غير المرغوبة

### 4. **حلول سريعة**:

#### **الحل الأول: إعادة تعيين الإعدادات**
```sql
-- في SQL Editor
SELECT * FROM auth.users WHERE email = 'your-email@example.com';
```

#### **الحل الثاني: استخدام SMTP مخصص**
```
SMTP Host: smtp.gmail.com
SMTP Port: 587
SMTP User: your-email@gmail.com
SMTP Pass: your-app-password
```

#### **الحل الثالث: تفعيل التسجيل المفصل**
```
Authentication → Settings → Advanced
☑️ Enable detailed logging
```

### 5. **إعدادات Gmail للاختبار**:

#### **إنشاء App Password**:
1. اذهب إلى Google Account Settings
2. Security → 2-Step Verification
3. App passwords → Generate new password
4. استخدم كلمة السر الجديدة في Supabase

#### **إعدادات SMTP لـ Gmail**:
```
Host: smtp.gmail.com
Port: 587
Security: STARTTLS
Username: your-email@gmail.com
Password: your-app-password
```

### 6. **اختبار نهائي**:

```javascript
// في الكونسول
const { error } = await supabase.auth.resetPasswordForEmail('your-email@gmail.com', {
  redirectTo: 'https://aisleep-web-app-dupl-y7u9.bolt.host/reset-password'
});
console.log('Result:', error ? error.message : 'Success!');
```

## 🚨 **إذا لم تعمل أي من هذه الحلول**:

1. **تحقق من حصة الإيميلات**: قد تكون وصلت للحد الأقصى
2. **جرب إيميل مختلف**: قد يكون هناك مشكلة مع مزود الإيميل
3. **تواصل مع دعم Supabase**: إذا كانت المشكلة في الخدمة نفسها

---

**💡 نصيحة**: ابدأ بالحلول البسيطة أولاً، ثم انتقل للحلول المعقدة.