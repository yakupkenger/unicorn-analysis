# Unicorn Companies Analysis

## Proje Hakkında
Bu proje, 2021 yılı itibarıyla $1 milyar üzeri değerlemeye sahip 917 unicorn şirketi içeren 
bir dataset üzerinde yapılan keşifsel veri analizi ve makine öğrenmesi çalışmasıdır.

## Dataset
- **Kaynak:** [CB Insights - Unicorn Companies](https://www.cbinsights.com/research-unicorn-companies)
- **Boyut:** 917 şirket, 7 değişken
- **İçerik:** Şirket adı, değerleme, listeye giriş tarihi, ülke, kategori, yatırımcılar

## Analizler

### 1. En Çok Yatırım Yapan Investor'lar
Accel 49 unicorn ile listenin başında yer alıyor. Sequoia Capital China ve 
Sequoia Capital ayrı ayrı sayıldığında Sequoia grubu toplamda 87 unicorn'a yatırım yapmış.

### 2. Değerleme ve Zaman İlişkisi
2018 sonrasında unicorn şirket sayısında ciddi artış gözlemlendi. Şirketlerin 
büyük çoğunluğu 20B altında değerlemeyle listeye girerken Bytedance ($140B), 
SpaceX ($100.3B) gibi aşırı uçlar dikkat çekiyor.

### 3. Investor Sayısı ile Değerleme Korelasyonu
Korelasyon katsayısı 0.08 — neredeyse sıfır. Ancak dataset investor sayısını 
maksimum 3-4 ile sınırladığından bu sonuç yanıltıcı olabilir.

### 4. 5B Üzeri Değerleme Tahmini (ML)
Random Forest modeli kuruldu. Class imbalance problemi tespit edildi (%86 vs %14). 
class_weight="balanced" parametresiyle model iyileştirildi. Feature importance 
analizinde Investor Count, Çin ve ABD kökenli olma ile Fintech kategorisi 
en belirleyici değişkenler olarak öne çıktı.

## Kullanılan Teknolojiler
- Python 3.10
- pandas, matplotlib, seaborn, scikit-learn

## Dosyalar
- `unicorn_analysis.ipynb` — Ana notebook
- `top_investors.png` — En çok yatırım yapan investor'lar
- `valuation_over_time.png` — Değerleme ve zaman grafiği
- `correlation.png` — Korelasyon analizi
- `feature_importance.png` — Feature importance grafiği