# NYC Taksi Talep Analizi, Bölge Kümeleme ve Anomali Tespiti

**BSM 429 Veri Madenciliği Dönem Projesi • K3 – Bölge Kümeleme • Sakarya Üniversitesi**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1qzRZTtToyiTIAMSOHpwKwI4wICHkXlY3?usp=sharing)

NYC TLC sarı taksi kayıtlarının (Aralık 2025, 4,3 milyon yolculuk) bölge-saat düzeyinde analiz edildiği bir veri madenciliği projesi. Projede üç soruya cevap aranmıştır:

1. **Sınıflandırma:** Bir bölgede bir saat sonraki taksi talebi düşük mü, orta mı, yüksek mi olacak?
2. **Kümeleme (K3):** Hangi bölgeler benzer talep davranışı gösteriyor?
3. **Anomali tespiti:** Hangi günler olağan dışı ve bu günler takvim/olaylarla eşleşiyor mu?

![Power BI – Kümeleme ve Anomali Analizi](images/pbi_kumeleme_anomali.png)

## Öne çıkan sonuçlar

| Analiz | Sonuç |
|---|---|
| Veri | 4.305.006 ham kayıt → 4.247.961 temiz kayıt (%98,67) → 262 bölge × 744 saat = 194.928 gözlem |
| Sınıflandırma | Random Forest: **Macro F1 0,7816**, yüksek talep Recall **%87,67**, ROC-AUC 0,9157 |
| Zamansal çapraz doğrulama | 5 kat TimeSeriesSplit, ortalama Macro F1 0,7942 ± 0,012 |
| Hacim kümelemesi | MinMax K-Means k=2, Silhouette 0,8325; 32 bölge yolculukların %75,55'ini taşıyor |
| Davranış kümelemesi | Merkez bölgeler 18.00'de, konut bölgeleri 07.00'de zirve yapıyor (Silhouette 0,3204) |
| Anomali tespiti | Z-Score 2,0: 25, 26, 27 Aralık (Noel, federal kapanış, kar fırtınası); takvim eşleşmesi %66,67 |
| K3 deneyleri | 28 kümeleme yapılandırması × 7 anomali ayarı = 196 deney |

![Davranış kümeleri](images/davranis_kumeleri.png)

## Depo yapısı

```
├── notebooks/
│   └── BSM429_K3_NYC_Taxi_Final.ipynb     # Tüm analiz (kayıtlı çıktılarıyla)
├── powerbi/
│   └── NYC_Yellow_Taxi_K3_Final.pbix      # 3 sayfalık etkileşimli rapor
├── outputs/
│   └── BSM429_K3_NYC_Taxi_Proje_Ciktilari.zip  # Power BI'ın kullandığı 28 CSV
├── docs/
│   └── BSM429_K3_NYC_Taksi_Proje_Raporu.pdf    # Proje raporu
└── images/                                     # README görselleri
```

## Nasıl çalıştırılır?

1. Yukarıdaki **Open in Colab** düğmesine tıklayın (ya da `notebooks/` altındaki defteri Colab'a yükleyin).
2. **Çalışma zamanı → Tümünü çalıştır**. Defter veriyi NYC TLC sitesinden kendisi indirir; ek kurulum gerekmez.
3. Çalışma yaklaşık 10–15 dakika sürer; sonunda tüm CSV çıktıları bir ZIP dosyasında toplanır.

Power BI raporunu açmak için `powerbi/` altındaki `.pbix` dosyasını Power BI Desktop ile açın. Verileri yenilemek isterseniz `outputs/` altındaki ZIP'i açıp **Giriş → Verileri dönüştür → Veri kaynağı ayarları** bölümünden klasör yolunu güncelleyin.

## Kullanılan yöntemler

- **Ön işleme:** kapsam, mantık ve negatif ücret (iptal/iade) filtreleri; bölge-saat talep tablosu; sızıntıya karşı zamana göre bölme
- **OLAP:** roll-up, drill-down, slice, dice, pivot
- **Sınıflandırma:** Majority ve Persistence taban çizgileri, Decision Tree, Random Forest; gecikmeli talep öznitelikleri (1, 24, 168 saat)
- **Kümeleme:** K-Means ve Ward (Agglomerative), MinMax ve normalize profiller, Silhouette / Davies-Bouldin / Calinski-Harabasz, duyarlılık analizi, ARI
- **Anomali tespiti:** aynı haftanın günü medyanına göre sapma, Z-Score ve IQR, takvim/olay eşleştirmesi

**Araçlar:** Python (pandas, scikit-learn, matplotlib, seaborn), Google Colab, Power BI

## Veri kaynağı

- [NYC TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) – Yellow Taxi, Aralık 2025 ve Taxi Zone Lookup
- Ham veri bu depoda bulunmaz; defter çalışırken TLC'den indirilir.

## Proje hakkında

Bu çalışma Sakarya Üniversitesi BSM 429 Veri Madenciliği dersi kapsamında bir ekip projesi olarak hazırlanmıştır.

## Sınırlılıklar

Tek aylık veri, eğitim döneminde resmi tatil bulunmaması, robust olmayan Z-Score ve takvim eşleşmesinin bağımsız doğrulama olmaması başlıca sınırlılıklardır. Ayrıntılar raporun 10.2 bölümündedir. Bu çalışma akademik bir karar destek prototipidir.

## Yapay zekâ kullanımı

Proje sürecinde ChatGPT ve Claude; kod geliştirme, hata ayıklama, analiz ve dokümantasyon desteği için kullanılmıştır. Kodlar ekip tarafından gerçek TLC verisiyle çalıştırılmış, sonuçlar ekip tarafından doğrulanmıştır.
