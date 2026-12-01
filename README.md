<div align="center">

# KepliLahmacun

**Hearts of Iron IV** için **alternatif tarih Türkiye modları** yapıyorum — hepsi **yapay zeka desteğiyle** hazırlanmış, açık kaynak (**MIT**).

![Hearts of Iron IV](https://img.shields.io/badge/Hearts%20of%20Iron%20IV-1.19.*-1a1a1a?style=flat-square)
![Paradox](https://img.shields.io/badge/Paradox-Interactive-6a0dad?style=flat-square)
![AI](https://img.shields.io/badge/yapay%20zeka-destekli-0a7ea4?style=flat-square)
![Lisans](https://img.shields.io/badge/lisans-MIT-2ea44f?style=flat-square)

</div>

---

## 🎮 Modlarım

Tüm modlar **Paradox Hearts of Iron IV** için, **alternatif tarih** temalı. Her biri ayrı repo. *(Sürüm bilgileri modun `descriptor.mod` dosyasından; her repo'nun kendi README'sinde kurulum var.)*

| Mod | Kısa açıklama | Sürüm | Desteklenen HOI4 | Repo |
|---|---|---|---|---|
| **12 Eylul 1980** | 12 Eylül 1980 darbesi konulu alternatif tarih; olaylar, MGK/Meclis, yeni odaklar | `1.0` | `1.19.*` | [12Eylul1980](https://github.com/KepliLahmacun/12Eylul1980) |
| **Better Turkey: New Rise** | Türkiye alternatif tarih; odaklar, kararlar, askerî-sivil içerik | `1.0` | `1.19.*` | [BetterTurkeyNewRise](https://github.com/KepliLahmacun/BetterTurkeyNewRise) |
| **Make Better More Turkey** | Gelişmiş Türkiye; harita, MIO, scripted GUI, medal, çift dil | `0.1` | `1.15.*` | [MakeBetterMoreTurkey](https://github.com/KepliLahmacun/MakeBetterMoreTurkey) |
| **Sevr'den Doğan Trabzon** | Sèvres sonrası doğan Trabzon; özel harita, ülke etiketi, bayrak, odaklar | `0.1.0` | `1.19.*` | [SevrdenDoganTrabzon](https://github.com/KepliLahmacun/SevrdenDoganTrabzon) |
| **Şef'in Yolu** (`TurkeyMod`) | Atatürk kurtulur; ortak gövde + **4 dışlayıcı yol** + yol olayları + yeni `kemalism` ideolojisi | `0.1` | `1.19.*` | [TurkeyMod](https://github.com/KepliLahmacun/TurkeyMod) |
| **Turkey Eclipse** | Türkiye alternatif tarih; harita, BOP, super event, geniş odak ağacı | `1.0` | `1.19.*` | [Turkey_Eclipse](https://github.com/KepliLahmacun/Turkey_Eclipse) |

---

## 📦 Kurulum (Hearts of Iron IV)

Her repo'nun kökü = **mod klasörü**. Genel adımlar:

1. Repo'nun **içindeki dosyaları** oyun klasörüne kopyala/clone'la:
   `.../Hearts of Iron IV/mod/<REPO_ADI>`
2. `.../Hearts of Iron IV/mod/` dizininde `<REPO_ADI>.mod` adında bir dosya oluştur; içine repo'daki `descriptor.mod` içeriğini koyup `path` satırını ekle:

   ```
   name="<OYUN_ICI_AD>"
   path="mod/<REPO_ADI>"
   supported_version="1.19.*"
   ```

   *(Hazır kopyalanabilir `descriptor.mod` + `path` bilgisi her repo README'sinde. Bu depoda makine-yerel `path=` yoktur.)*
3. **Başlatıcıda (Launcher)** modu etkinleştir → **yeni oyun**. Detaylar repo README'sinde.

---

## ⚙️ Gereksinimler

- **Hearts of Iron IV** (Steam). Çoğu mod **`1.19.*`** (Operation Postern) hedefler.
- **`MakeBetterMoreTurkey`** ise **`1.15.*`** hedefler — sürümü karıştırmayın.
- **Şef'in Yolu (`TurkeyMod`)** için **Battle for the Bosporus** DLC gerekli (vanilla Türkiye ağacı + "Fading Father" zinciri).
- Diğer DLC gereksinimleri her repo README'sinde not edilir. **Vanilla dosyaların üzerine yazan** modlar oyun güncellenince tekrar eşlenmelidir.
- Dil: çoğu mod `localisation/english` kullanır; içerik Türkçe olabilir. Bazıları `turkish` ekler.

---

## 🤖 Yapay zeka desteği

Bu modlar **yapay zeka desteğiyle** (kod, olay, odak, localisation, dokümantasyon) hazırlanmıştır. **Kapsamlı oyun içi testten geçmemiş olabilir; hatalar, kırık referanslar veya denge sorunları çıkabilir.** Sorun bulursan repo'da **issue** aç.

---

## 📄 Lisans

Kod ve üretilen içerik **MIT** ile lisanslıdır (her repo'da `LICENSE`). **Vanilla Hearts of Iron IV dosyaları, resmî içerik ve üzerine yazılan/üzerine kopyalanan Paradox Interactive materyalleri kendi şartlarına tabidir.**

---

## 📬 İletişim

- GitHub Issues: ilgili repo'da sorun/bug bildir.
- Bu profil **KepliLahmacun** adıyla; modlar yapay zeka desteğiyle yapılmıştır.

<sub>Bu profil README'si modların yapısına göre düzenlenmiştir.</sub>
