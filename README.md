# NEON HEROES SAGA — Linux (PySide6/Qt)

واجهة لانشر أصلية بـ **PySide6 (Qt) / Python** للعبة **ملحمة أبطال النيون** — بدون Electron وبدون متصفح خارجي.

## البصمة والتحديثات

- **تحديث عادي:** يصدر كبناء جديد بنفس البرنامج وبصمة بناء محدَّثة (ملف `BUILD_STAMP`) — يُثبَّت كتحديث.
- **تحديث جوهري** (تغيير الرقم الرئيسي في `APP_VERSION`): يُبنى كبرنامج جديد مستقل (`APP_SLUG` جديد) ويُثبَّت بجانب القديم.

## التشغيل من السورس

```bash
pip install -r requirements.txt
python3 main.py
```

## بناء AppImage محليًا

```bash
bash build-linux.sh
# الناتج: dist/NeonHeroesSaga-x86_64.AppImage
```

## التحقق من البصمة في البناء

```
BUILD_STAMP داخل الحزمة = nhs-linux-2026.12.25-build1   (راجع ملف BUILD_STAMP)
```
