# إعداد الإيميلات في Supabase 📧

## الطريقة الأسهل: استخدام Supabase Auth المدمج

### 1. **اذهب إلى لوحة تحكم Supabase**
```
https://supabase.com/dashboard/project/[project-id]
```

### 2. **فعّل إعدادات الإيميل**
```
Authentication → Settings → Email Auth
```

#### ✅ **فعّل هذه الخيارات**:
- ☑️ Enable email confirmations
- ☑️ Enable password reset  
- ☑️ Enable email change confirmations

### 3. **اختر مزود SMTP**

#### **الخيار الأول: Supabase المدمج** (الأسهل)
- مجاني حتى 30,000 إيميل شهرياً
- لا يحتاج إعداد إضافي
- جودة توصيل جيدة

#### **الخيار الثاني: SMTP مخصص** (للمحترفين)
```
SMTP Settings:
- Host: smtp.gmail.com (مثال)
- Port: 587
- Username: your-email@gmail.com  
- Password: your-app-password
```

### 4. **تخصيص قوالب الإيميل**
```
Authentication → Email Templates
```

#### **قالب إعادة تعيين كلمة السر**:
```html
<div dir="rtl" style="font-family: Arial, sans-serif;">
  <h2>إعادة تعيين كلمة السر - AiSleep</h2>
  <p>مرحباً!</p>
  <p>تلقينا طلباً لإعادة تعيين كلمة السر الخاصة بحسابك.</p>
  
  <div style="text-align: center; margin: 20px 0;">
    <a href="{{ .ConfirmationURL }}" 
       style="background: linear-gradient(135deg, #1E90FF, #8A2BE2); 
              color: white; 
              padding: 15px 30px; 
              text-decoration: none; 
              border-radius: 25px;">
      إعادة تعيين كلمة السر
    </a>
  </div>
  
  <p>إذا لم تطلب إعادة تعيين كلمة السر، يرجى تجاهل هذه الرسالة.</p>
  <p>شكراً،<br>فريق AiSleep</p>
</div>
```

### 5. **تحديث Site URL**
```
Authentication → URL Configuration
Site URL: https://my.aisleep.site
Redirect URLs: https://my.aisleep.site/reset-password
```

## 🚀 **الآن النظام جاهز!**

### **ما سيحدث**:
1. المستخدم يضغط "نسيت كلمة السر؟"
2. يدخل إيميله ويضغط "إرسال"
3. **Supabase يرسل إيميل حقيقي** 📧
4. المستخدم يضغط الرابط في الإيميل
5. يفتح صفحة إعادة تعيين كلمة السر
6. يدخل كلمة السر الجديدة ✅

## 🔧 **استكشاف الأخطاء**:

### **إذا لم تصل الإيميلات**:
1. تحقق من مجلد الرسائل غير المرغوبة
2. تأكد من صحة الإيميل المدخل
3. تحقق من إعدادات SMTP في Supabase
4. راجع سجلات الأخطاء في لوحة التحكم

### **إذا كان الرابط لا يعمل**:
1. تحقق من Site URL في إعدادات Supabase
2. تأكد من إضافة Redirect URLs
3. تحقق من انتهاء صلاحية الرابط (عادة ساعة واحدة)

## 💡 **نصائح**:
- استخدم إيميل حقيقي للاختبار
- اختبر من أجهزة مختلفة
- راقب حصة الإيميلات الشهرية
- احفظ نسخة احتياطية من القوالب