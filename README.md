# Walmart Data Analysis

Walmart satış verilerini CSV'den SQL veritabanına aktaran, SQL ile analiz eden ve Power BI ile interaktif görselleştirmeler oluşturan uçtan uca bir veri analiz projesi.

---

## Özellikler

- **CSV → SQL Aktarımı** — Ham satış verisini SQL Server veritabanına yükleme
- **SQL Analizi** — Satış trendleri, kategori performansı ve gelir analizleri
- **Power BI Dashboardu** — İnteraktif gösterge paneli ile temel satış metrikleri
- **Zaman Serisi Analizi** — Dönemsel satış değişimlerinin takibi
- **Kategori Kırılımı** — Ürün kategorilerine göre satış dağılımı

---

## Teknolojiler

| Teknoloji | Kullanım Amacı |
|-----------|----------------|
| SQL Server | Veritabanı ve veri sorgulama |
| SQL | Veri analizi ve dönüşüm |
| Power BI | Dashboard ve görselleştirme |
| CSV | Ham veri kaynağı |

---

## İş Akışı

```
1. CSV Veri → SQL Server'a aktar
2. SQL      → Veri temizleme ve analiz sorguları
3. Power BI → SQL Server'a bağlan
4. Power BI → Dashboard oluştur ve içgörüleri görselleştir
```

---

## Kullanım

### 1. Veritabanını Hazırla

`walmart.sql` dosyasını SQL Server Management Studio (SSMS) üzerinde çalıştırın. Bu adım tabloyu oluşturur ve CSV verisini içe aktarır.

### 2. Power BI'ı Aç

`WALMART DATA ANALYSİS.pbix` dosyasını Power BI Desktop ile açın. Veri kaynağını kendi SQL Server bağlantınıza yönlendirin.

---

## Proje Yapısı

```
WALMART-DATA-ANALYSIS/
├── walmart.sql                         # SQL tablo yapısı ve analiz sorguları
├── Walmart Sales Data.csv              # Ham satış veri seti
├── WALMART DATA ANALYSİS.pbix         # Power BI dashboard
└── walmart_sale_data_analysis.ssmssln # SSMS çözüm dosyası
```

---

## Veri Seti

`Walmart Sales Data.csv` dosyası şu alanları içermektedir:

| Alan | Açıklama |
|------|----------|
| Store | Mağaza numarası |
| Date | Haftalık satış tarihi |
| Weekly_Sales | Haftalık satış tutarı |
| Holiday_Flag | Tatil haftası olup olmadığı |
| Temperature | Haftalık ortalama sıcaklık |
| Fuel_Price | Yakıt fiyatı |
| CPI | Tüketici fiyat endeksi |
| Unemployment | İşsizlik oranı |

---

## Lisans

MIT License
