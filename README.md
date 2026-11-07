# Insurance Cost Prediction

**English** · [فارسی](#فارسی)

## Project description

This project predicts people's insurance costs using linear regression and several other machine-learning approaches.

## Dataset

- **File**: `insurance.csv`
- **Records**: 1,339
- **Features**:
  - age
  - sex
  - BMI
  - number of children
  - smoker / non-smoker
  - region
- **Target**: expenses (insurance cost)

## What was done

### 1. Exploratory data analysis (EDA)
- Descriptive statistics
- Histograms
- Correlation heatmap

### 2. Preprocessing
- Categorical variables converted to numbers (label encoding)
- Train/test split (80/20)
- Feature scaling

### 3. Modelling
Six models were implemented:
- **Base model**: plain linear regression
- **Interactions model**: with interaction features
- **PCA model**: with dimensionality reduction
- **PCA + interactions**: PCA combined with interaction features
- **Ridge regression**
- **Lasso regression**

### 4. Interaction features
- age × bmi
- age × smoker
- bmi × smoker
- age × children

### 5. Evaluation
Metrics:
- RMSE (root mean squared error)
- R² score
- MAE (mean absolute error)

## Results

The models are compared by R² score and the best one is chosen automatically.

## How to run

### Install the libraries
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Run the notebook
```bash
jupyter notebook REZA_SAFARI.ipynb
```

## Files
- `insurance.csv` — the dataset
- `REZA_SAFARI.ipynb` — the full notebook with all models
- `REZA_SAFARI.pdf` — the notebook exported as PDF

## Requirements
- Python 3.7+
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## Author
Reza Safari Foroushani

## License
MIT

---

<div dir="rtl">

## فارسی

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
jupyter notebook REZA_SAFARI.ipynb
```

## فایل‌ها
- `insurance.csv` - دیتاست اصلی
- `REZA_SAFARI.ipynb` - نوت‌بوک کامل با تمام مدل‌ها
- `REZA_SAFARI.pdf` - خروجی PDF نوت‌بوک

## الزامات
- Python 3.7+
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## نویسنده
رضا صفری فروشانی


## لایسنس
MIT

</div>
