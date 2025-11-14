<div dir="rtl" align="right" markdown="1" style="font-family: 'Vazirmatn RD', IRANSansX, Arial, sans-serif;">

# جَنْسین

«**جَنْسین**» [یه](https://vn.amoosin.com/wiki/یه) پروژه [شَمِلاء](https://vn.amoosin.com/wiki/شملاء) (شامل) یک سیستم [چَنْخَدِماءی](https://vn.amoosin.com/wiki/جندخدماءی) (چند سرویسی) برپایه Docker [ئَد](https://vn.amoosin.com/wiki/ئدن) (است) که برای [وُسِعْدن](https://vn.amoosin.com/wiki/وسعدن) (توسعه دادن) و [اِجْریدَن](https://vn.amoosin.com/wiki/اجریدن) (اجرا کردن) برنامه‌ها برپایه Django [طَرْحِشْدِه](https://vn.amoosin.com/wiki/طرحشدن) (طراحی شده است).

## [کُلْبین](https://vn.amoosin.com/wiki/کلبین) (دید کلی)

این پروژه از چهار [خَدِماء](https://vn.amoosin.com/wiki/خدماء) (سرویس) اصلی [شَکِلِشْدِه ئَد](https://vn.amoosin.com/wiki/شکلشدن) (تشکیل شده است):

1. web (Nginx): برای [هُدیدَن](https://vn.amoosin.com/wiki/هدیدن) [عُبورِشاء](https://vn.amoosin.com/wiki/عبورشاء) (ترافیک) HTTP به [خَدِماءْها](https://vn.amoosin.com/wiki/خدماء) (سرویس‌ها):
2. api (Django): چارچوب جنگو که هسته اصلی برنامه [ئَد](https://vn.amoosin.com/wiki/ئدن) (است)؛
3. db (PostgreSQL): پایگاه‌داده اصلی پروژه؛
4. pgadmin (pgAdmin4): ابزاری تحت وب برای [دَبِّرْدَن](https://vn.amoosin.com/wiki/دبریدن) (مدیریت کردن) پایگاه‌داده اصلی.

![تهبین](./docs/assets/جنگو.png)

و [یه](https://vn.amoosin.com/wiki/یه) دستیار به نام `yarsin` برای [دَبِّرْدَن](https://vn.amoosin.com/wiki/دبردن) (مدیریت کردن) دستورها و فایل‌های `bash`؛ بطوریکه برای [سازْدَن](https://vn.amoosin.com/wiki/سازدن) (ساختن) [ریزبرکاهای](https://vn.amoosin.com/wiki/ریزبرکا) (app) `core`، `user`، و `user_profile` [کایَد](https://vn.amoosin.com/wiki/کاید) (کافیه) دستور زیر را [باِجْری](https://vn.amoosin.com/wiki/اجریدن) (اجرا کنی):

<div dir="ltr" lang="en" style="text-align: left;" contenteditable="true">

```bash
source ./yarsin startapp core user user_profile
```

</div>

![یارسین](./docs/assets/یارسین.png)

و برای [مانوزدن](https://vn.amoosin.com/wiki/مانوزدن) (بکاپ گرفتن از) پایگاه‌داده‌ها:

<div dir="ltr" lang="en" style="text-align: left;" contenteditable="true">

```bash
source ./yarsin backup data
```

</div>

![مانوزدن](./docs/assets/مانوزدن.png)

## [بَهِرِش](https://vn.amoosin.com/wiki/بهرش) (روش استفاده)

برای [بِهِرْدَن](https://vn.amoosin.com/wiki/بهردن) (استفاده کردن از) این پروژه [باید](https://vn.amoosin.com/wiki/باید) [داکر](https://docs.docker.com/desktop/) و [داکرکامپوز](https://docs.docker.com/compose/install/) در سیستم [اَت](https://vn.amoosin.com/wiki/ات) (تو) [نَصْبِشدِه بِئَنْد](https://vn.amoosin.com/wiki/نصبشتن) (نصب شده باشند). و [هایَد](https://vn.amoosin.com/wiki/هاید) (بهتره) [Makefile](https://makefiletutorial.com/) هم [بِدارائی](https://vn.amoosin.com/wiki/دارائدن) (داشته باشی) وگرنه باید دستورهای در `Makefile` را بشکل دستی [بِاِجْری](https://vn.amoosin.com/wiki/اجریدن) (اجرا کنی).

### [عَلَنْدَن](https://vn.amoosin.com/wiki/علندن) [تَنیازْماءْها](https://vn.amoosin.com/wiki/تنیازماء)

برای [عَلَنْدَن](https://vn.amoosin.com/wiki/علندن) [تَنیازْماء](https://vn.amoosin.com/wiki/تنیازماء) (نیازمندی‌های) هر [اِجْرْلان](https://vn.amoosin.com/wiki/اجرلان) (محیط اجرا؛ Environment) [تایَد](https://vn.amoosin.com/wiki/تاید) (می‌توانی) فایل [مُنِسْناک](https://vn.amoosin.com/wiki/منسناک) (مناسب) را [بِبَهْری](https://vn.amoosin.com/wiki/بهردن) (استفاده کنی):

<div dir="ltr" align="left" markdown="1">

```requirement
# development.txt
-r base.txt

## Database Connectivity
psycopg2-binary==2.9.9  # PostgreSQL database adapter for Python

## Code Quality and Formatting Tools
isort==5.13.2           # Python utility for sorting imports
flake8==7.0.0           # Python linting tool for enforcing coding standards
Flake8-pyproject==1.2.3 # Plugin for Flake8 to support reading configuration from pyproject.toml
black==24.3.0           # Python code formatter for consistent style

colorlog==6.8.2         # Colored log output for better readability

watchdog==2.1.9         # A library for monitoring file and directory changes in Python.

pytest-django==4.8.0    # Pytest plugin for Django integration
```

</div>

**بوجه:** برای [وارْدَن](https://vn.amoosin.com/wiki/واردن) (تبدیل کردن) [نَشِرْناسْ‌های](https://vn.amoosin.com/wiki/نشرناس) (شماره نسخه‌های) بسته‌های [عَلَنِشْدِه](https://vn.amoosin.com/wiki/علنشدن) (اعلان شده) در فایل‌های <span dir="ltr">`./requirements/*.txt`</span> به آخرین [نِشِرْماء](https://vn.amoosin.com/wiki/نشرماء) (نسخه؛ ورژن) پایدار، [تایَد](https://vn.amoosin.com/wiki/تاید) (می‌توانی) دستور زیر را [بِاِجْری](https://vn.amoosin.com/wiki/اجریدن) (اجرا کنی):

<div style="direction: ltr; text-align: left;" contenteditable="true">

```bash
make update-requires # OR: python ./scripts/update_requirements.py
```

</div>

### [آغازْدَن](https://vn.amoosin.com/wiki/آغازدن) پروژه

[پَسَز](https://vn.amoosin.com/wiki/پسز) [عَلَنْدَن](https://vn.amoosin.com/wiki/علندن) (اعلان کردن) [نیازْماء‌های](https://vn.amoosin.com/wiki/نیازماء) پروژه [اَت](https://vn.amoosin.com/wiki/ات)، دستور زیر را [بِاِجْر](https://vn.amoosin.com/wiki/اجریدن) (اجرا کن) تا [یه](https://vn.amoosin.com/wiki/یه) پروژه جدید جنگو برایت [ایجِشَد](https://vn.amoosin.com/wiki/ایجشدن) (ایجاد شود):

<div style="direction: ltr; text-align: left;" contenteditable="true">

```bash
# This is like: django-admin startproject config
make init # OR: source ./yarsin init config
```

</div>

### [پِیْکَرْدَن](https://vn.amoosin.com/wiki/پیکریدن) جنگو

برای [پِیْکَرْدَن](https://vn.amoosin.com/wiki/پیکردن) (پیکربندی کردن) جنگو برای [اِجْرْلان](https://vn.amoosin.com/wiki/اجرلان) [وُسِعِش](https://vn.amoosin.com/wiki/وسعش) (محیط توسعه)، متن زیر را در فایل <span dir="ltr" markdown="1">`./config/settings/development.py`</span> [بِوُرود](https://vn.amoosin.com/wiki/ورودن) (وارد کن):

<div dir="ltr" lang="en" style="text-align: left;" contenteditable="true">

```python
"""
Django settings for development environment.

Settings in this file are used for development only.
"""

from .base import *  # pylint: disable=unused-wildcard-import, wildcard-import # noqa

# List of host/domain names that this Django site can serve. Must be set in production to prevent host header attacks.
ALLOWED_HOSTS = []

```

</div>

### [پِیْکَرْدَن](https://vn.amoosin.com/wiki/پیکریدن) پایگاه‌داده

برای [پِیْکَرْدَن](https://vn.amoosin.com/wiki/پیکردن) (پیکربندی) جنگو بِقَصْد [بِهِرْدَن](https://vn.amoosin.com/wiki/بهردن) (استفاده کردن از) پایگاه‌داده `PostgreSQL`، [فَرْماء‌های](https://vn.amoosin.com/wiki/فرماء) (دستورهای) زیر را در فایل <span dir="ltr" markdown="1">`./config/settings/base.py`</span> [بِوُرود](https://vn.amoosin.com/wiki/ورودن) (وارد کن):

<div dir="ltr" lang="en" style="text-align: left;" contenteditable="true">

  ```python
  # ./config/settings/base.py
  # ...
  from environ import Env

  env = Env()
  # ...
  DATABASES = {"default": env.db("DATABASE_URL")}
  # ...
  ```

  </div>

### [اِجْریدَن](https://vn.amoosin.com/wiki/اجریدن) پروژه

درپایان، برای [اِجْریدَن](https://vn.amoosin.com/wiki/اجریدن) (به اجرا درآوردن) پروژه‌ات دستور زیر را [بِاِجْرْ](https://vn.amoosin.com/wiki/اجریدن) (اجرا کن):

<div dir="ltr" style="text-align: left;" contenteditable="true">

```bash
make up # OR: docker compose up -d
```

</div>

پایان! حالا ازطریق [وَنْدال‌های](https://vn.amoosin.com/wiki/وندال) (لینک‌های) زیر [توانائی](https://vn.amoosin.com/wiki/توانائدن) (می‌توانی) به هر یک از [خَدِماءها](https://vn.amoosin.com/wiki/خدماء) [اَت](https://vn.amoosin.com/wiki/ات) (سرویس‌هایت) [بِدَسِسی](https://vn.amoosin.com/wiki/دسسدن) (دسترسی بیابی):

- پروژه (صفحه جنگو): <span dir="ltr">[localhost:9000/](http://localhost:9000/)</span>
- [دَبِّرال](https://vn.amoosin.com/wiki/دبرال) پایگاه‌داده (pgAdmin): <span dir="ltr">[pg.localhost:9000/](http://pg.localhost:9000/)</span> (user: `admin@email.com`, pass: `123456`)

---

## یارْسین

برای [اِجْریدَن](https://vn.amoosin.com/wiki/اجریدن) (اجرا کردن) دستورهای `django-admin` [تَوانائی](https://vn.amoosin.com/wiki/تونائدن) (می‌توانی) دستیار <span dir="ltr">`./yarsin`</span> را مانند زیر [بِبَهِری](https://vn.amoosin.com/wiki/بهردن) (به‌کار بگیری):

<div dir="ltr" lang="en" style="text-align: left;" contenteditable="true">

```bash
source ./yarsin [django-admin comments|cuatom camments] [options]
```

</div>

مثلا، برای [آغازْدَن](https://vn.amoosin.com/wiki/آغازدن) (آغاز کردن) چند [ریزبرکا](https://vn.amoosin.com/wiki/ریزبرکا) (برنامه کاربردی) [کایَد](https://vn.amoosin.com/wiki/کاید) (کافیه) مانند زیر  [بِعَمَلی](https://vn.amoosin.com/wiki/عملیدن) (عمل کنی):

<div dir="ltr" lang="en" style="text-align: left;" contenteditable="true">

```bash
source ./yarsin startapp core user
```

</div>

**بِوَجِه:** این درمورد همه دستورهای [عَبِرْناک](https://vn.amoosin.com/wiki/عبرناک) (معتبر) `django-admin` [قَرِرْمائَد](https://vn.amoosin.com/wiki/قررمائدن) (برقرار است)!

### دستورهای [نِگَهِش](https://vn.amoosin.com/wiki/نگهش) (نگهداری)

- [مانوزْدَن](https://vn.amoosin.com/wiki/مانوزدن) [سَمْپاد](https://vn.amoosin.com/wiki/سمپاد) (بکاپگیری در سطح فایل):

  <div dir="ltr" lang="en" style="text-align: left;" contenteditable="true">

  ```bash
  source ./yarsin backup dbms
  ```

  </div>

- [مانوزْدَن](https://vn.amoosin.com/wiki/مانوزدن) پایگاه‌داده (بکاپگیری در سطح پایگاه‌داده):

  <div dir="ltr" lang="en" style="text-align: left;" contenteditable="true">

  ```bash
  source ./yarsin backup data
  ```

  </div>

- [پیشارْدَن](https://vn.amoosin.com/wiki/پیشاردن) (برگرداندن) [سمپاد](https://vn.amoosin.com/wiki/سمپاد):

  <div dir="ltr" lang="en" style="text-align: left;" contenteditable="true">

  ```bash
  source ./yarsin restore dbms
  ```

  </div>

- [پیشارْدَن](https://vn.amoosin.com/wiki/پیشاردن) (برگرداندن) پایگاه‌داده:

  <div dir="ltr" lang="en" style="text-align: left;" contenteditable="true">

  ```bash
  source ./yarsin restore data
  ```

  </div>
