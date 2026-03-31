# معلمي - مساعد التحضير الذكي 📚

## خطوات النشر على Vercel (مجاني)

### الخطوة ١: إنشاء حساب Vercel
1. روح على [vercel.com](https://vercel.com)
2. سجّل بحساب GitHub أو Google

### الخطوة ٢: رفع المشروع
1. نزّل مجلد المشروع كاملاً
2. روح على [vercel.com/new](https://vercel.com/new)
3. اختر "Deploy from CLI" أو ارفع المجلد مباشرة

### الخطوة ٣: ضبط متغير البيئة (API Key)
في إعدادات المشروع على Vercel:
1. Settings → Environment Variables
2. أضف متغير:
   - **Name:** `GEMINI_API_KEY`
   - **Value:** مفتاح Gemini الخاص بك من aistudio.google.com

### الخطوة ٤: تحديث رابط الـ API في التطبيق
في ملف `public/index.html`، ابحث عن:
```javascript
const API_URL = '/api/gemini';
```
غيّره إلى رابط تطبيقك على Vercel:
```javascript
const API_URL = 'https://your-app-name.vercel.app/api/gemini';
```

### النتيجة
سيكون تطبيقك على رابط مثل:
```
https://moalemi.vercel.app
```

## الميزات
- ✅ تحضير الدروس بالذكاء الاصطناعي
- ✅ نموذج رسمي (وزارة) ونموذج حر
- ✅ بنك الأسئلة (اختبار قصير، شهري، MCQ، مقالي)
- ✅ تصدير PDF وWord
- ✅ يعمل كتطبيق مثبت (PWA)
- ✅ المفتاح مخفي في الخادم
- ✅ مجاني 100%
