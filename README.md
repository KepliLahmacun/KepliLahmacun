<div align="center">

<img src="assets/banner.svg" alt="KepliLahmacun — Hearts of Iron IV alternatif tarih Türkiye modları" width="100%">

<br>

![Hearts of Iron IV](https://img.shields.io/badge/Hearts%20of%20Iron%20IV-1.19.*-1a1a1a?style=for-the-badge&logo=steam&logoColor=white)
![Paradox](https://img.shields.io/badge/Paradox-Interactive-6a0dad?style=for-the-badge)
![Yapay Zeka](https://img.shields.io/badge/Yapay%20Zeka-Destekli-0a7ea4?style=for-the-badge)
![MIT](https://img.shields.io/badge/Lisans-MIT-2ea44f?style=for-the-badge)

**[🎮 Modlar](#-modlar)** &nbsp;·&nbsp; **[🧬 Mimari](#-şefin-yolu-mimarisi)** &nbsp;·&nbsp; **[📦 Kurulum](#-kurulum)** &nbsp;·&nbsp; **[⚙️ Gereksinimler](#️-gereksinimler)** &nbsp;·&nbsp; **[❓ SSS](#-sss)** &nbsp;·&nbsp; **[🤝 Katkı](#-katkı)**

</div>

<img src="assets/divider.svg" width="100%" alt="">

## 👋 Merhaba

Ben **Hearts of Iron IV** için **alternatif tarih temalı Türkiye modları** yapıyorum. Odak ağaçları, olay zincirleri, kararlar, haritalar ve yerelleştirme dahil her şey **yapay zeka desteğiyle** hazırlanıyor ve **MIT lisansıyla açık kaynak** olarak paylaşılıyor.

> *"Ya Sevr uygulansaydı? Ya 12 Eylül başka türlü gelseydi? Ya Atatürk kurtulsaydı?"*
> Bu soruların her biri bir mod.

<img src="assets/divider.svg" width="100%" alt="">

## 🎮 Modlar

Her mod ayrı bir repo. Karta tıklayarak repo'ya gidebilirsin.

<table>
<tr>
<td width="50%"><a href="https://github.com/KepliLahmacun/12Eylul1980"><img src="assets/card-12eylul.svg" alt="12 Eylül 1980"></a></td>
<td width="50%"><a href="https://github.com/KepliLahmacun/BetterTurkeyNewRise"><img src="assets/card-newrise.svg" alt="Better Turkey: New Rise"></a></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/KepliLahmacun/TurkeyMod"><img src="assets/card-sef.svg" alt="Şef'in Yolu"></a></td>
<td width="50%"><a href="https://github.com/KepliLahmacun/Turkey_Eclipse"><img src="assets/card-eclipse.svg" alt="Turkey Eclipse"></a></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/KepliLahmacun/SevrdenDoganTrabzon"><img src="assets/card-trabzon.svg" alt="Sevr'den Doğan Trabzon"></a></td>
<td width="50%"><a href="https://github.com/KepliLahmacun/MakeBetterMoreTurkey"><img src="assets/card-makebetter.svg" alt="Make Better More Turkey"></a></td>
</tr>
</table>

> ⚠️ **Make Better More Turkey** `1.15.*` hedefler. Diğer modlar `1.19.*` (Operation Postern). Sürümleri karıştırma.

<details>
<summary><b>🧭 Hangi modu seçmeliyim?</b></summary>

<br>

| İstediğin | Mod |
|---|---|
| Darbe, MGK ve siyasi gerilim | **12 Eylul 1980** |
| Geniş bir Türkiye gelişim deneyimi | **Better Turkey: New Rise**, **Turkey Eclipse** |
| Birbirini dışlayan ideolojik yollar | **Şef'in Yolu** |
| Alternatif harita ve farklı başlangıç | **Sevr'den Doğan Trabzon** |
| Eski sürümde (1.15) oynamak | **Make Better More Turkey** |

</details>

<img src="assets/divider.svg" width="100%" alt="">

## 🧬 Şef'in Yolu Mimarisi

`TurkeyMod` ortak bir gövde üzerinde, birbirini dışlayan **4 yol** ve yeni bir **`kemalism`** ideolojisi kullanır.

```mermaid
flowchart LR
    A([🎬 Atatürk kurtulur]) --> B[Ortak gövde<br/>vanilla Türkiye ağacı +<br/>Fading Father zinciri]
    B --> C{Yol seçimi}
    C --> D1[Yol 1]
    C --> D2[Yol 2]
    C --> D3[Yol 3]
    C --> D4[Yol 4]
    D1 --> E[Yol olayları]
    D2 --> E
    D3 --> E
    D4 --> E
    E --> F([kemalism ideolojisi])

    style A fill:#e30a17,stroke:#e30a17,color:#fff
    style C fill:#1a1a1a,stroke:#e30a17,color:#fff
    style F fill:#a855f7,stroke:#a855f7,color:#fff
```

> Diyagram, repo'daki yapıdan özetlenmiştir. Yolların isimleri için [TurkeyMod](https://github.com/KepliLahmacun/TurkeyMod) README'sine bak.

<img src="assets/divider.svg" width="100%" alt="">

## 📦 Kurulum

Her repo'nun kökü doğrudan **mod klasörüdür**.

**1 · Dosyaları yerine koy**

```text
Documents/Paradox Interactive/Hearts of Iron IV/mod/<REPO_ADI>
```

**2 · `.mod` dosyası oluştur** (aynı `mod/` dizininde, adı `<REPO_ADI>.mod`)

```ini
name="<OYUN_ICI_AD>"
path="mod/<REPO_ADI>"
supported_version="1.19.*"
```

> Hazır `descriptor.mod` içeriği her repo'nun README'sinde. Bu depolarda makineye özel `path=` satırı bulunmaz, kendin eklersin.

**3 · Launcher'da etkinleştir** ve **yeni oyun** başlat.

<details>
<summary><b>⚡ Git ile tek komut</b></summary>

<br>

```bash
cd "Documents/Paradox Interactive/Hearts of Iron IV/mod"
git clone https://github.com/KepliLahmacun/TurkeyMod
```

Güncellemek için repo klasöründe `git pull` yeterli.

</details>

<img src="assets/divider.svg" width="100%" alt="">

## ⚙️ Gereksinimler

| | Detay |
|---|---|
| 🎮 **Oyun** | Hearts of Iron IV (Steam) |
| 🏷️ **Sürüm** | Çoğu mod `1.19.*`; `MakeBetterMoreTurkey` `1.15.*` |
| 💿 **DLC** | **Şef'in Yolu** için *Battle for the Bosporus* gerekli. Diğerleri için repo README'sine bak |
| 🌐 | Çoğu mod `localisation/english` kullanır, içerik Türkçe olabilir. Bazıları `turkish` ekler |

> 🔁 **Vanilla dosyaların üzerine yazan** modlar, oyun güncellenince yeniden eşlenmelidir.

<img src="assets/divider.svg" width="100%" alt="">

## ❓ SSS

<details>
<summary><b>Oyun çöküyor veya mod yüklenmiyor</b></summary>

<br>

1. Modun hedef sürümü oyun sürümünle uyuşuyor mu?
2. `.mod` dosyasındaki `path=` doğru mu?
3. Gerekli DLC'ler yüklü mü?
4. Aynı vanilla dosyaları ezen başka bir mod var mı? Varsa birini kapat.

</details>

<details>
<summary><b>Hata veya kırık referans buldum</b></summary>

<br>

İlgili repo'da **issue** aç. Oyun klasöründeki `error.log` içeriği ve ne yaptığın çok işe yarar.

</details>

<details>
<summary><b>Kodları kendi projemde kullanabilir miyim?</b></summary>

<br>

Evet, kod ve üretilen içerik **MIT** lisanslı. Vanilla Paradox materyalleri ise kendi şartlarına tabidir.

</details>

<img src="assets/divider.svg" width="100%" alt="">

## 🤖 Yapay Zeka Notu

Kod, olay, odak, localisation ve dokümantasyon **yapay zeka desteğiyle** hazırlanmıştır.

> **Kapsamlı oyun içi testten geçmemiş olabilir.** Hatalar, kırık referanslar veya denge sorunları çıkabilir. Bulursan issue açman büyük yardım olur. 🙏

## 🤝 Katkı

- 🐛 **Hata bildir:** ilgili repo'da issue aç
- 💡 **Fikir öner:** yeni odak, olay veya yol fikirleri için issue aç
- 🔧 **Pull request:** düzeltmeler ve iyileştirmeler açık
- ⭐ **Beğendiysen** yıldız bırak

<img src="assets/divider.svg" width="100%" alt="">

<div align="center">

![GitHub istatistikleri](https://github-readme-stats.vercel.app/api?username=KepliLahmacun&show_icons=true&theme=dark&hide_border=true&bg_color=0e1424&title_color=e30a17&icon_color=e30a17)

<br>

**Kod ve üretilen içerik MIT lisanslıdır.** Vanilla Hearts of Iron IV dosyaları ve Paradox Interactive materyalleri kendi şartlarına tabidir.

<sub>Hearts of Iron IV, Paradox Interactive'e aittir. Bu modlar resmî değildir.</sub>

</div>
