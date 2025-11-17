# پیش‌بینی هزینه بیمه

## توضیحات پروژه
این پروژه برای پیش‌بینی هزینه بیمه افراد با استفاده از رگرسیون خطی و روش‌های مختلف یادگیری ماشین طراحی شده است.

## دیتاست
- **فایل**: `insurance.csv`
- **تعداد رکورد**: 1339
- **ویژگی‌ها**: 
  - سن (age)
  - جنسیت (sex)
  - BMI
  - تعداد فرزندان (children)
  - سیگاری/غیرسیگاری (smoker)
  - منطقه (region)
- **هدف**: پیش‌بینی هزینه (expenses)

## مراحل انجام شده

### 1. تحلیل اکتشافی داده (EDA)
- بررسی آمار توصیفی
- رسم هیستوگرام
- نقشه حرارتی همبستگی

### 2. پیش‌پردازش
- تبدیل متغیرهای categorical به عددی (Label Encoding)
- تقسیم داده به train/test (80/20)
- استاندارد کردن داده‌ها (Scaling)

### 3. مدل‌سازی
شش مدل مختلف پیاده‌سازی شده:
- **Base Model**: رگرسیون خطی ساده
- **Interactions Model**: با متغیرهای تعاملی
- **PCA Model**: با کاهش بعد
- **PCA + Interactions**: ترکیب PCA و متغیرهای تعاملی
- **Ridge Regression**: رگرسیون ریج
- **Lasso Regression**: رگرسیون لسو

### 4. متغیرهای تعاملی
- age × bmi
- age × smoker
- bmi × smoker
- age × children

### 5. ارزیابی
معیارهای ارزیابی:
- RMSE (Root Mean Squared Error)
- R² Score
- MAE (Mean Absolute Error)

## نتایج
مدل‌ها بر اساس R² Score مقایسه شده و بهترین مدل به صورت خودکار انتخاب می‌شود.

## نحوه اجرا

### نصب کتابخانه‌ها
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### اجرای کد
```bash
jupyter notebook insurance_complete.ipynb
```

## فایل‌ها
- `insurance.csv` - دیتاست اصلی
- `insurance_complete.ipynb` - کد کامل با تمام مدل‌ها
- `insurance_analysis.ipynb` - کد پایه ساده

## الزامات
- Python 3.7+
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## نویسنده
پروژه درس یادگیری ماشین

## لایسنس
MIT
