# Spark MLlib - Banknote Authentication

## Projenin Amaci

Apache Spark MLlib kullanarak gercek ve sahte banknotlarin
siniflandirilmasi ve makine ogrenmesi modellerinin karsilastirilmasi.

## Kullanilan Teknolojiler

- Python 3.11
- Apache Spark 4.0.1
- Spark MLlib
- Java JDK 21
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Veri Seti

UCI Banknote Authentication Dataset

- Toplam kayit: 1372
- Temizlenmis kayit: 1348
- Egitim verisi: 1070
- Test verisi: 278
- Girdi ozelligi: 4
- Sinif sayisi: 2

Kaynak: https://archive.ics.uci.edu/dataset/267/banknote+authentication

Veri seti lisansi: CC BY 4.0

## Model Performanslari

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.9964 | 0.9964 | 0.9964 | 0.9964 | 0.9999 |
| Decision Tree | 0.9784 | 0.9786 | 0.9784 | 0.9784 | 0.9871 |
| Random Forest | 0.9676 | 0.9684 | 0.9676 | 0.9677 | 0.9988 |

Precision, Recall ve F1-Score agirlikli ortalama degerleridir.

## Kurulum

    pip install -r requirements.txt
    python -m notebook

Java JDK 21 gereklidir. SPARK_HOME ve yerel dosya yollari
bilgisayariniza gore yapilandirilmalidir.

## Sonuc

Logistic Regression modeli %99.64 dogruluk oranina ulasmistir.
Sonuclar tek bir egitim-test ayrimina dayanmaktadir.

## Gelistirici

Edanur Domdomogullari

YMH421 - Buyuk Veri Analitigi
Ankara Universitesi
