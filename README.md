<div align="center">

# 🥙 KepliLahmacun

### Hearts of Iron IV için alternatif tarih Türkiye modları

*"Ya şöyle olsaydı?" sorusunu odak ağaçlarına, olaylara ve haritalara dökiyorum.*

![Hearts of Iron IV](https://img.shields.io/badge/Hearts%20of%20Iron%20IV-1.19.*-1a1a1a?style=for-the-badge)
![Paradox](https://img.shields.io/badge/Paradox-Interactive-6a0dad?style=for-the-badge)
![AI](https://img.shields.io/badge/Yapay%20Zeka-Destekli-0a7ea4?style=for-the-badge)
![Lisans](https://img.shields.io/badge/Lisans-MIT-2ea44f?style=for-the-badge)
![Mod Sayısı](https://img.shields.io/badge/Mod-6-d4a017?style=for-the-badge)

[🎮 Modlar](#-modlar) · [📦 Kurulum](#-kurulum) · [⚙️ Gereksinimler](#️-gereksinimler) · [❓ SSS](#-sık-sorulan-sorular) · [📬 İletişim](#-iletişim)

</div>

---

## 👋 Hakkımda

Merhaba! Ben **Hearts of Iron IV** için **alternatif tarih temalı Türkiye modları** yapıyorum. Odak ağaçları, olay zincirleri, kararlar, haritalar ve yerelleştirme dahil her şey **yapay zeka desteğiyle** hazırlanıyor ve **MIT lisansıyla açık kaynak** olarak paylaşılıyor.

- 🇹🇷 Odak noktam: Türkiye'nin farklı tarih yolları
- 🤖 Üretim yöntemi: Yapay zeka destekli kod, olay, odak ve dokümantasyon
- 🔓 Hepsi açık kaynak, fork'lamaya ve katkıya açık

---

## 🎮 Modlar

Her mod ayrı bir repo; kurulum ayrıntıları her repo'nun kendi README'sinde.

| Mod | Konu | Sürüm | HOI4 | Repo |
|---|---|---|---|---|
| 🏛️ **12 Eylul 1980** | 12 Eylül darbesi; olaylar, MGK/Meclis, yeni odaklar | `1.0` | `1.19.*` | [12Eylul1980](https://github.com/KepliLahmacun/12Eylul1980) |
| 🚀 **Better Turkey: New Rise** | Odaklar, kararlar, askerî-sivil içerik | `1.0` | `1.19.*` | [BetterTurkeyNewRise](https://github.com/KepliLahmacun/BetterTurkeyNewRise) |
| 🗺️ **Make Better More Turkey** | Harita, MIO, scripted GUI, medal, çift dil | `0.1` | `1.15.*` ⚠️ | [MakeBetterMoreTurkey](https://github.com/KepliLahmacun/MakeBetterMoreTurkey) |
| 🌊 **Sevr'den Doğan Trabzon** | Sèvres sonrası doğan Trabzon; özel harita, bayrak, odaklar | `0.1.0` | `1.19.*` | [SevrdenDoganTrabzon](https://github.com/KepliLahmacun/SevrdenDoganTrabzon) |
| 🐺 **Şef'in Yolu** (`TurkeyMod`) | Atatürk kurtulur; ortak gövde + 4 dışlayıcı yol + `kemalism` | `0.1` | `1.19.*` | [TurkeyMod](https://github.com/KepliLahmacun/TurkeyMod) |
| 🌑 **Turkey Eclipse** | Harita, BOP, super event, geniş odak ağacı | `1.0` | `1.19.*` | [Turkey_Eclipse](https://github.com/KepliLahmacun/Turkey_Eclipse) |

> ⚠️ `MakeBetterMoreTurkey` **1.15.\*** hedefler. Diğerleriyle sürümünü karıştırmayın.

<details>
<summary><b>🔎 Hangi modu seçmeliyim?</b></summary>

<br>

- **Darbe ve siyasi gerilim** seviyorsan → *12 Eylul 1980*
- **Klasik, geniş bir Türkiye genişleme/gelişme deneyimi** istiyorsan → *Better Turkey: New Rise* veya *Turkey Eclipse*
- **Farklı ideolojik yollar** arıyorsan → *Şef'in Yolu*
- **Alternatif harita ve farklı bir başlangıç** istiyorsan → *Sevr'den Doğan Trabzon*
- **Eski sürümde (1.15) oynuyorsan** → *Make Better More Turkey*

</details>

---

## 📦 Kurulum

Her repo'nun kökü doğrudan **mod klasörüdür**.

**1.** Repo'yu indir veya clone'la, şu konuma koy:

```
Documents/Paradox Interactive/Hearts of Iron IV/mod/<REPO_ADI>
```

**2.** Aynı `mod/` dizininde `<REPO_ADI>.mod` adında bir dosya oluştur:

```
name="<OYUN_ICI_AD>"
path="mod/<REPO_ADI>"
supported_version="1.19.*"
```

> Hazır `descriptor.mod` içeriği her repo'nun README'sinde var. Bu depolarda makineye özel `path=` satırı bulunmaz, kendin eklersin.

**3.** **Launcher**'da modu etkinleştir ve **yeni oyun** başlat.

<details>
<summary><b>💡 Git ile kurulum (tek komut)</b></summary>

<br>

```bash
cd "Documents/Paradox Interactive/Hearts of Iron IV/mod"
git clone https://github.com/KepliLahmacun/TurkeyMod
```

Güncellemek için repo klasöründe `git pull` yeterli.

</details>

---

## ⚙️ Gereksinimler

| Gereksinim | Detay |
|---|---|
| **Oyun** | Hearts of Iron IV (Steam) |
| **Sürüm** | Çoğu mod `1.19.*` (Operation Postern); `MakeBetterMoreTurkey` `1.15.*` |
| **DLC** | **Şef'in Yolu** için *Battle for the Bosporus* gerekli (vanilla Türkiye ağacı + "Fading Father" zinciri). Diğerleri için ilgili repo README'sine bak |
| **Dil** | Çoğu mod `localisation/english` kullanır, içerik Türkçe olabilir. Bazıları `turkish` ekler |

> 🔁 **Vanilla dosyaların üzerine yazan** modlar, oyun güncellenince yeniden eşlenmelidir.

---

## ❓ Sık Sorulan Sorular

<details>
<summary><b>Oyun açılışta çöküyor / mod yüklenmiyor</b></summary>

<br>

- Modun hedef sürümünün oyun sürümünle uyuştuğundan emin ol.
- `.mod` dosyasındaki `path=` yolunu kontrol et.
- Gerekli DLC'lerin yüklü olduğunu doğrula.
- Başka bir mod aynı vanilla dosyaları eziyorsa, yükleme sırasını değiştir veya birini devre dışı bırak.

</details>

<details>
<summary><b>Hata veya kırık referans buldum</b></summary>

<br>

İlgili repo'da bir **issue** aç. Oyun içi hata mesajı (`error.log`) ve ne yaptığın çok işe yarar.

</details>

<details>
<summary><b>Modları kendi projemde kullanabilir miyim?</b></summary>

<br>

Evet. Kod ve üretilen içerik **MIT** lisanslı. Ancak vanilla Paradox materyalleri kendi şartlarına tabidir.

</details>

---

## 🤖 Yapay Zeka Notu

Bu modlar **yapay zeka desteğiyle** (kod, olay, odak, localisation, dokümantasyon) hazırlanmıştır.

> **Kapsamlı oyun içi testten geçmemiş olabilir.** Hatalar, kırık referanslar veya denge sorunları çıkabilir. Bulduğunda issue açman büyük yardım olur. 🙏

---

## 🤝 Katkı

- 🐛 **Hata bildir:** ilgili repo'da issue aç
- 💡 **Fikir öner:** yeni odak, olay veya yol fikirlerin için issue/discussion kullan
- 🔧 **Pull request:** düzeltmeler ve iyileştirmeler memnuniyetle karşılanır
- ⭐ **Beğendiysen** repo'ya yıldız bırak

---

## 📊 GitHub İstatistikleri

<div align="center">

![KepliLahmacun'un GitHub istatistikleri](https://github-readme-stats.vercel.app/api?username=KepliLahmacun&show_icons=true&theme=dark&hide_border=true)

</div>

---

## 📄 Lisans

Kod ve üretilen içerik **MIT** ile lisanslıdır (her repo'da `LICENSE` dosyası var).

**Vanilla Hearts of Iron IV dosyaları, resmî içerik ve üzerine yazılan/kopyalanan Paradox Interactive materyalleri kendi şartlarına tabidir.**

---

## 📬 İletişim

- 🐞 **Sorun/bug:** ilgili repo'nun *Issues* sekmesi
- 👤 **Profil:** [@KepliLahmacun](https://github.com/KepliLahmacun)

<div align="center">

<sub>Bu profil README'si modların yapısına göre düzenlenmiştir. Hearts of Iron IV, Paradox Interactive'e aittir; bu modlar resmî değildir.</sub>

</div>
