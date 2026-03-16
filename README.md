# أصول ورش الأزرق 📖
### رواية ورش عن نافع — طريق الشاطبية

---

## 🚀 طرق بناء الـ APK

### الطريقة ١: GitHub Actions (الأسهل — لا يحتاج تثبيت أي شيء)

1. أنشئ حساب على GitHub: https://github.com
2. أنشئ مستودعًا جديدًا وارفع ملفات المشروع
3. GitHub سيبني الـ APK تلقائيًا خلال دقيقتين
4. اذهب إلى: Actions → Build APK → Artifacts → حمّل الـ APK

### الطريقة ٢: البناء المحلي

```bash
flutter pub get
flutter pub run flutter_launcher_icons
flutter build apk --release
# الناتج: build/app/outputs/flutter-apk/app-release.apk
```

---

## ⚠️ خطوة إلزامية: خط أميري

نزّل الخط من: https://fonts.google.com/specimen/Amiri
وضع الملفين في assets/fonts/:
- Amiri-Regular.ttf
- Amiri-Bold.ttf

---

## ✨ مميزات التطبيق

- 12 بابًا بمحتوى تجويدي كامل
- وضع الليل/النهار مع حفظ التفضيل
- تتبع التقدم عبر shared_preferences
- اختبارات تفاعلية مع Confetti
- تحريكات staggered للقائمة
- شاشة Splash متحركة
- عرض شواهد الشاطبية والمصادر
