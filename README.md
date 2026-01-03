# Document Manager App

تطبيق بسيط لإدارة المستندات باستخدام Python و Firebase و Tkinter.

## المزايا
- إضافة / تعديل / حذف مستندات
- البحث داخل المستندات
- عرض الإحصاءات
- استيراد ملفات نصية من مجلد

## تشغيل محليًا
```
pip install firebase-admin
python src/document_manager_app.py
```

ضع ملف `documentmanagerapp.json` في نفس مجلد المشروع (لا ترفعه إلى GitHub).

## تشغيل باستخدام Docker
```
docker build -t document-manager .
docker run document-manager
```
