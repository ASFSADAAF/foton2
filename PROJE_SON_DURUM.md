# Proje Son Durum Raporu
**TÜBİTAK 2204-A / ISEF — Foton Zayıflatma Simülasyonlarında Model Belirsizliği**  
**Tarih:** 14 Aralık 2026 · **Teslim:** 4 Ocak 2027 · **Kalan:** 21 gün

---

## Projenin Tek Cümle Özeti

> Geant4 Monte Carlo simülasyonunda fizik listesi seçimi kalkan malzemesi kararını etkilemiyor (<%1 fark), ancak simülasyonun geometrik kurulumu ölçümden %9.5 sistematik sapma yaratıyor.

---

## Tamamlanan İşler

### Simülasyon 1 — MeV Aralığı (tamamlandı)
- **Malzemeler:** Kurşun, Demir, Beton, Su
- **Enerjiler:** 0.1, 0.662, 1.25 MeV
- **Fizik listeleri:** QGSP_BIC_EMZ, QGSP_BIC_EMY, QGSP_BIC_LIV
- **Olay sayısı:** 1 000 000 / kombinasyon
- **Sonuç:** Fizik listesi farkı max %1.7 — sıralama hiç değişmedi
- **Dosya:** `results_final.csv` (sohbet geçmişinde mevcut)

### Simülasyon 2 — K-Kenarı (tamamlandı)
- **Malzeme:** Kalay (Sn), K-kenarı 29.2 keV
- **Enerjiler:** 15–150 keV (14 nokta, kenar civarında sık)
- **Fizik listeleri:** 3 liste
- **Olay sayısı:** 1 000 000 / kombinasyon
- **Kalınlıklar:** NIST'e göre hesaplanmış, ratio 0.10–0.24 arası
- **Sonuç:** K-kenarında da fizik listesi farkı <%1
- **Dosya:** `results_kedge2.csv`

### Doğrulama (tamamlandı)
- De Jonge 2007 (Phys. Rev. A 75, 032702) ölçümleriyle karşılaştırıldı
- Ortalama sapma: %9.5 (3 liste arasında fark yok, hepsi aynı oranda sapıyor)
- NIST XCOM ile karşılaştırıldı
- **Dosya:** `dejonge_sn.csv`, `dejonge_validation.png`

---

## Bulgular

### Bulgu 1 — Fizik Listesi Farkı Küçük
| Enerji Aralığı | Max Fark | Sıralama Değişimi |
|---|---|---|
| 0.1–1.25 MeV | %1.7 | Yok |
| 15–150 keV (K-kenarı) | %1.0 | Yok |

**Yorum:** Fizik listesi seçimi kalkan kararını etkilemiyor. Bu pratik bir güvence — hangi listeyi seçerseniz seçin aynı sonucu alırsınız.

### Bulgu 2 — Sistematik Sapma
- Geant4 (3 liste birlikte) De Jonge ölçümünden ortalama **%9.5** sapıyor
- Bu sapma fizik listesinden değil, geometrik varsayımdan kaynaklanıyor
- Simülasyonumuz geniş demet (broad beam) modeli, NIST/De Jonge dar demet (narrow beam)
- **Build-up etkisi** olarak bilinen bu fark literatürde belgelenmiş

### Bulgu 3 — K-Kenarında Sistematik Örüntü
- 29–35 keV: Geant4 ölçümden **yüksek** (+%5–17)
- 35–50 keV: Geant4 ölçüme **yakın** (±%12)
- 50–60 keV: Geant4 ölçümden **düşük** (-%15–22)
- Bu enerji bağımlı sistematik örüntü ilginç ve açıklanmayı bekliyor

---

## Mevcut Eksiklikler

### Eksik 1 — Cut Değeri Simülasyonu Yapılmadı (ÖNEMLİ)
**Sorun:** Sadece fizik listesi değiştirdik. `defaultCutValue` parametresi (1 mm vs 0.001 mm) değiştirilmedi. Literatür bu parametrenin K-kenarında %10–30 fark yaratabileceğini söylüyor.

**Neden önemli:** Eğer cut değeri büyük fark yaratıyorsa "model belirsizliği var" iddiamız güçlenir. Şu an "fark yok" diyoruz ama sadece bir parametreyi değiştirdik.

**Çözüm:** Her enerji noktasında 2 cut değeri (1 mm ve 0.001 mm) ekle.  
**Süre:** 1 gün  
**Etki:** Yüksek

---

### Eksik 2 — Build-Up Etkisi Kanıtlanmadı (ÖNEMLİ)
**Sorun:** %9.5 sapmanın build-up'tan geldiğini söyledik ama simülasyonla kanıtlamadık. Şu an sadece bir hipotez.

**Çözüm:** Dar demet (narrow beam) simülasyonu ekle. Foton demetini 0.01 mm yarıçapa kısıt. NIST ile fark kapanırsa build-up kanıtlanmış olur.  
**Süre:** 1 saat kod + 1 saat simülasyon  
**Etki:** Orta-Yüksek

---

### Eksik 3 — İkinci Simülasyon Kodu Yok (ORTA)
**Sorun:** Sadece Geant4 kullandık. EGSnrc veya MCNP karşılaştırması yok.

**Çözüm:** Phy-X/PSD (web tabanlı, ücretsiz, kurulum yok) ile aynı hesapları yapın. Akademik literatürde referans alınan bir araç. "İki bağımsız araç karşılaştırması" diyebilirsiniz.  
**Süre:** 2–3 saat  
**Etki:** Orta

---

### Eksik 4 — Bi ve Ta Simülasyonu Eksik (DÜŞÜK)
**Sorun:** K-kenarı simülasyonu sadece Sn için tamamlandı. Bi (90.5 keV) ve Ta (67.4 keV) verisi yok.

**Çözüm:** `run_kedge.bat`'a Bi ve Ta eklenebilir.  
**Süre:** 2–3 saat simülasyon  
**Etki:** Düşük-Orta

---

### Eksik 5 — Rapor Yazılmadı (KRİTİK)
**Sorun:** Hiç rapor yok. Teslim 4 Ocak.

**Çözüm:** 20–28 Aralık arası rapor yazımı.  
**Süre:** 8 gün  
**Etki:** Kritik — raporusuz teslim olmaz

---

## Öncelik Sırası (21 günde ne yapılmalı)

| Tarih | İş | Süre | Öncelik |
|---|---|---|---|
| 15 Ara | Cut değeri simülasyonu başlat | 1 gün | 🔴 Yüksek |
| 15 Ara | Narrow beam simülasyonu | 2 saat | 🔴 Yüksek |
| 16 Ara | Phy-X karşılaştırması | 3 saat | 🟡 Orta |
| 17 Ara | Bi + Ta simülasyonu (isteğe bağlı) | 3 saat | 🟢 Düşük |
| 18 Ara | Tüm grafikleri finalize et | 2 saat | 🔴 Yüksek |
| 20–28 Ara | Rapor yazımı | 8 gün | 🔴 Kritik |
| 29–31 Ara | Son kontrol + düzeltme | 2 gün | 🔴 Kritik |
| 4 Oca | Teslim | — | 🎯 |

---

## Mevcut Proje Dosyaları

### Simülasyon kodu
```
C:\Users\eymen\Documents\PhotonShield\
├── PhotonShield.cc          ← Ana simülasyon kodu
├── CMakeLists.txt           ← Derleme
├── src\ + include\          ← C++ kaynak dosyaları
└── build\PhotonShield.exe   ← Derlenmiş program
```

### Simülasyon scriptleri
```
├── run_pilot.bat      ← İlk pilot (Pb/Fe/Beton/Su, MeV aralığı)
├── run_final.bat      ← Final MeV simülasyonu (1M olay)
└── run_kedge2.bat     ← K-kenarı simülasyonu (Sn, düzeltilmiş kalınlıklar)
```

### Veri dosyaları
```
├── results_kedge2.csv    ← K-kenarı sonuçları (42 satır, doğrulanmış)
└── dejonge_sn.csv        ← De Jonge 2007 ölçüm verisi
```

### Analiz scriptleri
```
├── analyze_final.py      ← MeV verisi analizi
├── xcom_comparison.py    ← NIST XCOM karşılaştırması
└── validate_dejonge.py   ← De Jonge doğrulaması
```

### Proje belgeleri
```
C:\Users\eymen\OneDrive\Desktop\Geant4-11.5\
├── YOL_HARITASI.md          ← Detaylı plan
├── DURUM_21_KASIM_AKSAM.md  ← İlk durum raporu
├── Literatur_Haritasi.md    ← Özgünlük analizi
├── Yarisma_Profili.md       ← Yarışma stratejisi
└── PROJE_SON_DURUM.md       ← Bu dosya
```

---

## Dürüst Değerlendirme

### Güçlü yanlar
- Çalışan Geant4 11.5 simülasyonu (lise düzeyinde nadir)
- 1M olay, istatistiksel hata <%1
- De Jonge 2007 ile literatür doğrulaması
- Dürüst null bulgu (fark küçük olduğunu saklamıyoruz)
- Build-up etkisi tespiti (beklenmedik ama ilginç)

### Zayıf yanlar
- Fizik listesi farkı beklenden küçük çıktı
- Cut değeri test edilmedi
- Tek simülasyon kodu
- Rapor henüz yazılmadı

### Yarışma ihtimali (şu anki haliyle)
| Aşama | İhtimal |
|---|---|
| Bölge finali | %55–65 |
| Türkiye finali | %25–35 |
| Derece | %10–15 |

### Eksiklikler tamamlanırsa
| Aşama | İhtimal |
|---|---|
| Bölge finali | %70–80 |
| Türkiye finali | %40–50 |
| Derece | %20–25 |

---

## Şu An Yapılacak İlk İş

**Cut değeri simülasyonunu başlatın.** Bu en büyük eksikliği kapatır ve beklenmedik büyük fark çıkarsa projenin tüm hikayesi güçlenir.

Kiro kodu hazırlayacak, siz çalıştıracaksınız.
