# Mersin İçin Saatlik Güneş Işınımının Yapay Sinir Ağı ile Tahmini

Kocaeli Üniversitesi, Yapay Sinir Ağları dersi proje ödevi.

Mersin'in saatlik hava verisinden (sıcaklık, nem, bulutluluk, rüzgâr, basınç) aynı saatte yatay düzleme gelen güneş ışınımını (GHI) kestiren bir çok katmanlı algılayıcı. Ağ, hazır bir YSA kütüphanesi kullanılmadan yazıldı: ileri yayılım, geri yayılım ve Adam optimizasyonu yalnızca NumPy ile (ve aynı algoritma MATLAB'de) kodlandı. Sonuç, problemin analitik çözümü olan açık-gökyüzü modeliyle karşılaştırıldı.

> **English summary:** A multilayer perceptron, written from scratch in NumPy and MATLAB (forward pass, backpropagation, Adam), that estimates hourly global horizontal irradiance for Mersin, Turkey from standard weather variables. It is compared against the analytical Haurwitz clear-sky model on a fully held-out year.

## Sonuçlar

Ağ 2023–2024 verisiyle eğitildi ve eğitimde hiç kullanılmayan 2025 yılının 4207 gündüz saati üzerinde sınandı.

| Model | RMSE (W/m²) | MAE (W/m²) | Yanlılık (W/m²) | R² |
|---|---:|---:|---:|---:|
| Açık-gökyüzü (Haurwitz) | 112,7 | 81,4 | +80,8 | 0,812 |
| Haurwitz + Kasten–Czeplak bulut düzeltmesi | 121,9 | 82,0 | +15,9 | 0,780 |
| Doğrusal regresyon (aynı 11 girdi) | 54,9 | 38,2 | −0,4 | 0,955 |
| **YSA (11-32-16-1)** | **49,5** | **30,2** | **−0,5** | **0,964** |

YSA, analitik modele göre hatayı yaklaşık %56 azaltıyor. Doğrusal regresyona göre kazanç ise yaklaşık %10: iyileşmenin büyük kısmı, analitik modelin çıktısını ağa girdi olarak vermekten geliyor.

![Test yılında gerçek ve tahmin edilen ışınım](gorseller/sacilim.png)

![Bulutlu bir kış haftasında modellerin davranışı](gorseller/kis_haftasi.png)

İki ek deney:

- **Gizli nöron sayısı:** Tek gizli katmanda 2 ile 64 nöron arasında test hatası 48–49 W/m² aralığında kalıyor. Daha büyük ağ sonucu iyileştirmiyor.
- **Girdi grupları:** Yalnız güneş geometrisi 73,5 → bulutluluk eklenince 55,1 → tüm girdilerle 48,5 W/m².

## Yöntem

1. **Analitik çözüm.** Güneşin zenit açısı Spencer bağıntılarıyla (deklinasyon, zaman denklemi, saat açısı) hesaplanır. Bulutsuz gökyüzü ışınımı Haurwitz modeliyle, bulut etkisi Kasten–Czeplak düzeltmesiyle bulunur.
2. **Yapay sinir ağı.** 11 girdi, 32 ve 16 nöronlu iki gizli katman (tanh), doğrusal çıkış; 929 parametre. Girdiler: cos(zenit), Haurwitz ışınımı, bulutluluk, sıcaklık, bağıl nem, rüzgâr, basınç ve mevsim ile saatin sinüs–kosinüs kodlaması.
3. **Eğitim.** Ortalama karesel hata, Adam (öğrenme oranı 0,003), mini-yığın 128, 30 epok sabırlı erken durdurma.
4. **Simulink.** Eğitilmiş ağ standart bloklarla (Gain, Constant, Add, tanh) blok diyagramı olarak kurulur ve bir test haftası üzerinde benzetilir.

## Depo içeriği

```
ysa_proje/
├── YSA_Proje_Raporu.docx   Proje raporu (literatür, analitik çözüm, yöntem, sonuçlar)
├── YSA_Proje_Sunumu.pptx   10 slaytlık sunum
└── YSA_Proje_Kod.zip       Kod, veri ve üretilen şekiller
gorseller/                  Bu sayfadaki şekiller
```

`YSA_Proje_Kod.zip` içinde:

| Dosya | Açıklama |
|---|---|
| `ysa_gunes_isinimi.py` | Python çözümü; tablodaki tüm sonuçları ve şekilleri üretir |
| `ysa_gunes_isinimi.m` | Aynı algoritmanın MATLAB sürümü (toolbox gerekmez) |
| `simulink_model_olustur.m` | Eğitilmiş ağı Simulink modeli olarak kurar ve benzetir |
| `ysa_model.mat` | Simulink için eğitilmiş ağırlıklar ve test haftası verisi |
| `mersin_2023_2025.csv` | Saatlik veri (26 304 kayıt) |
| `sonuclar/` | Şekiller ve `sonuclar.json` |

## Çalıştırma

Önce `ysa_proje/YSA_Proje_Kod.zip` dosyasını açın.

**Python** (NumPy ve Matplotlib gerekir):

```bash
pip install numpy matplotlib
python ysa_gunes_isinimi.py mersin_2023_2025.csv
```

Sonuçlar ekrana yazılır; şekiller ve `sonuclar.json` dosyası `sonuclar/` klasörüne kaydedilir. Çalışma süresi yaklaşık 10 saniyedir.

**MATLAB / Simulink** (MATLAB Online R2026b üzerinde denendi):

```matlab
ysa_gunes_isinimi          % ağı eğitir, ysa_model.mat dosyasını kaydeder
simulink_model_olustur     % ysa_simulink.slx modelini kurar ve benzetir
```

Rastgele sayı üreteçleri farklı olduğu için MATLAB sonucu (yaklaşık 48 W/m²) Python sonucuyla birebir aynı değil, yakındır.

## Veri

Open-Meteo Tarihsel Hava Durumu API'si (ERA5 yeniden analizi), 36,87° K – 34,70° D, 1 Ocak 2023 – 31 Aralık 2025, saatlik, UTC. Veriyi yeniden indirmek için:

```
https://archive-api.open-meteo.com/v1/archive?latitude=36.81&longitude=34.64&start_date=2023-01-01&end_date=2025-12-31&hourly=shortwave_radiation,temperature_2m,relative_humidity_2m,cloud_cover,wind_speed_10m,surface_pressure&timezone=UTC&format=csv
```

## Kısıtlar

- Veri yer ölçümü değil, yeniden analiz ürünüdür; gerçek piranometre verisiyle hatalar daha yüksek çıkabilir.
- Model geleceği tahmin etmez; aynı saate ait hava verisinden aynı saatin ışınımını kestirir.
- Sonuçlar tek bir rastgele tohumla elde edilmiştir.

## Hazırlayan

Mustafa Yiğit Genç, Kocaeli Üniversitesi
