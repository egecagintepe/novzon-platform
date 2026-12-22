<div align="center">

<img src="assets/banner.svg" alt="NovZon" width="100%"/>

### Hikâyenin yeni evi.

Roman, özgün kurgu, anime, çizgi roman, haber ve topluluk — **tek hesap, tek kütüphane, tek evren.**

[**🌐 novzon.net**](https://novzon.net) · [**📱 Android**](https://novzon.net/android/) · [**🧩 Geliştirici Portalı**](https://novzon.net/developers/)

![Platform](https://img.shields.io/badge/platform-Web%20%7C%20Android-1f6feb?style=flat-square)
![Dil](https://img.shields.io/badge/dil-T%C3%BCrk%C3%A7e%20%7C%20English-e5484d?style=flat-square)
![Ürün](https://img.shields.io/badge/%C3%BCr%C3%BCn-11%20ba%C4%9Flant%C4%B1l%C4%B1%20deneyim-f5a623?style=flat-square)
![Durum](https://img.shields.io/badge/durum-canl%C4%B1-2ea043?style=flat-square)
![Repo](https://img.shields.io/badge/repo-vitrin%20(kaynak%20kod%20i%C3%A7ermez)-6e7781?style=flat-square)

</div>

> **Bu repo bir vitrindir.** NovZon'u bir ürünün kutusu gibi gösterir: dış tasarım, yetenekler, büyük resim.
> Kaynak kod, iç mimari, altyapı ve operasyon ayrıntıları bilinçli olarak burada **yoktur** — bir telefonun kutusunda ekranı ve kamerayı görüp devre kartını görmemeniz gibi.

---

## İçindekiler

1. [Neden NovZon?](#neden-novzon)
2. [Evren haritası](#evren-haritası)
3. [Ürünlere yakından bakış](#ürünlere-yakından-bakış)
4. [Yolculuk: okurdan yazara](#yolculuk-okurdan-yazara)
5. [Büyük resim mimari](#büyük-resim-mimari)
6. [Bir içeriğin hayatı](#bir-içeriğin-hayatı)
7. [Cihazlar arası senkron](#cihazlar-arası-senkron)
8. [Akıllı katman — matematiksel sezgi](#akıllı-katman--matematiksel-sezgi)
9. [Tasarım ilkeleri](#tasarım-ilkeleri)
10. [Teknoloji — çok kısa](#teknoloji--çok-kısa)
11. [Güven ve gizlilik](#güven-ve-gizlilik)
12. [Sık sorulanlar](#sık-sorulanlar)
13. [Yol haritası](#yol-haritası)
14. [İletişim](#iletişim)

---

## Neden NovZon?

Bugün bir hikâyeyi sevmek için birkaç farklı uygulama, birkaç farklı hesap ve dağınık bir topluluk gerekiyor.
NovZon bu parçaları **tek bir yerde** birleştirir.

| Dağınık dünya | NovZon |
|---|---|
| Her içerik türü için ayrı uygulama | Tek evren, tek giriş |
| Kütüphane ve ilerleme cihaza bağlı | Web ve Android'de aynı ilerleme |
| Okur ve yazar ayrı dünyalar | Aynı kapıdan hem okur hem yazar |
| Tartışma başka platformda | Tartışma içeriğin hemen yanında |
| Yabancı içerik, yabancı arayüz | Türkçe öncelikli deneyim |

```mermaid
mindmap
  root((NovZon))
    Oku
      Romanlar
      Özgün Kurgu
      Çizgi Roman
    İzle
      Anime
      Bölüm Takibi
    Yaz
      Yazar Stüdyosu
      Akademi
    Konuş
      Topluluk
      Okuma Odaları
      Discord
    Haberdar Ol
      Eğlence Haberleri
```

---

## Evren haritası

| Ürün | Ne yapar? | Nerede? |
|---|---|---|
| 📖 **NovZon / ReaderZon** | Roman ve seri keşfi, bölüm okuma, kütüphane, ilerleme | Web · Android |
| ✍️ **OriZon & Studio** | Özgün kurgu yayımlama, yazar çalışma alanı | Web |
| 🎞️ **AniZon** | Anime keşfi, yayın takvimi, izleme listesi, tartışma | Web |
| 🖋️ **Fansub Stüdyosu** | Katkıcılar için çeviri ve altyazı iş akışları | Yetkili kullanıcılar |
| 🗂️ **ComiZon** | Manga, manhwa, webtoon okuma ve yayın | Web |
| 📰 **ZonNews** | Eğlence dünyasından haberler | Web |
| 💬 **NEXA** | Tartışma, yanıt, oylama, topluluk | Web · Android |
| 🎓 **Academy** | Yazarlık kursları, alıştırmalar, değerlendirme | Web |
| 🛋️ **Okuma Odaları** | Birlikte okuma, canlı sohbet | Web |
| 🤖 **Zonış** | Discord hesap bağlama, topluluk asistanı | Discord |
| 📱 **NovZon Mobile** | Okuma, keşif, kütüphane, NEXA, profil | Android |

```mermaid
quadrantChart
    title Ürünlerin odağı
    x-axis Tüketmek --> Üretmek
    y-axis Bireysel --> Topluluk
    quadrant-1 Birlikte üret
    quadrant-2 Birlikte tüket
    quadrant-3 Tek başına tüket
    quadrant-4 Tek başına üret
    NovZon Okuma: [0.18, 0.30]
    AniZon: [0.22, 0.50]
    ZonNews: [0.15, 0.25]
    NEXA: [0.45, 0.90]
    Okuma Odaları: [0.20, 0.85]
    OriZon Studio: [0.88, 0.55]
    Fansub: [0.75, 0.75]
    Academy: [0.80, 0.30]
```

> Konumlar ürün felsefesini anlatan yaklaşık yerleşimlerdir, ölçüm değildir.

---

## Ürünlere yakından bakış

<details open>
<summary><b>📖 NovZon / ReaderZon — okuma çekirdeği</b></summary>

- Seri → Roman → Bölüm hiyerarşisiyle düzenli keşif
- Rahat okuma: yazı boyutu, tema ve satır aralığı ayarları
- Kişisel kütüphane ve kaldığın yerden devam
- Web ve Android'de aynı ilerleme
</details>

<details>
<summary><b>✍️ OriZon & Studio — yazarlar için</b></summary>

- Özgün kurgu için ayrı vitrin: OriZon
- Yetkili yazarlara özel çalışma alanı: Studio
- Bölüm bölüm yayın, okur geri bildirimi
- Yazarın içeriği yazarındır
</details>

<details>
<summary><b>🎞️ AniZon — anime evi</b></summary>

- Keşif, sezon takvimi, izleme listesi
- Bölüm sayfaları ve puanlama
- Her bölümün altında tartışma
- Katkıcılar için Fansub Stüdyosu
</details>

<details>
<summary><b>🗂️ ComiZon — görsel hikâyeler</b></summary>

- Manga, manhwa ve webtoon okuma
- Dikey kaydırmaya uygun okuyucu
- Yayın iş akışları
</details>

<details>
<summary><b>💬 NEXA — topluluk</b></summary>

- Konular, yanıtlar, oylama
- Adil sıralama (bkz. [Wilson skoru](#4-topluluk-sıralaması))
- Türkçe ve İngilizce varyantlar
- Mobil entegrasyon
</details>

<details>
<summary><b>🎓 Academy · 🛋️ Okuma Odaları · 🤖 Zonış · 📰 ZonNews</b></summary>

- **Academy:** kurslar, alıştırmalar ve yardımcı değerlendirme
- **Okuma Odaları:** aynı bölümü birlikte oku, canlı sohbet et
- **Zonış:** Discord hesabını bağla, toplulukta asistan al
- **ZonNews:** eğlence haberleri, kategoriler, akışlar
</details>

---

## Yolculuk: okurdan yazara

NovZon'un temel iddiası: **tüketici ile üretici aynı kapıdan girer.**

```mermaid
journey
    title Bir NovZon kullanıcısının yolculuğu
    section Keşfet
      Ana sayfada seri bul: 5: Okur
      Bölüm önizlemesi oku: 5: Okur
    section Bağlan
      Kütüphaneye ekle: 5: Okur
      Topluluğa katıl: 4: Okur
    section Üret
      İlk hikâyeni yayımla: 4: Yazar
      Geri bildirim al: 5: Yazar
```

```mermaid
flowchart LR
    A([Ziyaretçi]) --> B[Keşfet]
    B --> C[Hesap oluştur]
    C --> D[Kütüphane]
    D --> E[Oku / İzle]
    E --> F[Tartış]
    F --> G{Yazmak ister mi?}
    G -- Evet --> H[Stüdyo]
    H --> I[Yayımla]
    I --> B
    G -- Hayır --> E
```

---

## Büyük resim mimari

Yalnızca **katmanların adı** ve aralarındaki **yön**. İç yapı, servisler ve altyapı paylaşılmaz.

```mermaid
flowchart TB
    subgraph Istemciler["Deneyim Katmanı"]
        W[Web Uygulamaları]
        M[Android Uygulaması]
        D[Discord]
    end

    subgraph Cekirdek["Platform Çekirdeği"]
        K[Kimlik ve Hesap]
        I[İçerik ve Yayın]
        T[Topluluk]
        Z[Akıllı Katman]
    end

    subgraph Temel["Temel"]
        V[(Veri)]
        S[Medya ve Depolama]
    end

    W --> K
    M --> K
    D --> K
    K --> I
    K --> T
    I --> Z
    T --> Z
    I --> V
    T --> V
    I --> S
```

| İlke | Anlamı |
|---|---|
| **Tek kimlik** | Bir hesap, her ürün |
| **Ortak çekirdek** | Ürünler birbirinden öğrenir, yeniden icat etmez |
| **Çok istemci** | Web, mobil ve topluluk araçları aynı gerçeği görür |
| **Güvenli varsayılan** | Yeni özellikler önce kapalı, hazır olunca açık |

---

## Bir içeriğin hayatı

Bir bölüm, yazarın taslağından okurun ekranına kadar şu durumlardan geçer:

```mermaid
stateDiagram-v2
    [*] --> Taslak
    Taslak --> Incelemede: Yazar gönderir
    Incelemede --> Taslak: Düzeltme istenir
    Incelemede --> Yayinda: Onaylanır
    Yayinda --> Guncellendi: Yazar düzenler
    Guncellendi --> Yayinda
    Yayinda --> Arsivde: Kaldırılır
    Arsivde --> [*]
```

---

## Cihazlar arası senkron

Telefonda bıraktığın yerden bilgisayarda devam etmek, sıradan görünür ama arkasında net bir kural vardır.

```mermaid
sequenceDiagram
    autonumber
    actor Okur
    participant Mobil as Android
    participant Cekirdek as NovZon Çekirdeği
    participant Web as Web

    Okur->>Mobil: Bölüm 12'yi %60 okur
    Mobil->>Cekirdek: İlerleme kaydı
    Cekirdek-->>Mobil: Onay
    Okur->>Web: Giriş yapar
    Web->>Cekirdek: Son ilerleme?
    Cekirdek-->>Web: Bölüm 12, %60
    Web-->>Okur: "Kaldığın yerden devam et"
```

---

## Akıllı katman — matematiksel sezgi

NovZon'un "sana göre" hissi, birkaç sade fikre dayanır.
Aşağıdakiler **kavramsal modellerdir**: mantığı anlatır, üretimdeki gerçek parametre ve ağırlıkları temsil etmez.

### 1) Keşif skoru

Bir içeriğin sizin için uygunluğu, birkaç sinyalin ağırlıklı birleşimidir:

$$
S(u,i)=\alpha\,\text{ilgi}(u,i)+\beta\,\text{taze}(i)+\gamma\,\text{kalite}(i)+\delta\,\text{sosyal}(u,i),\qquad \alpha+\beta+\gamma+\delta=1
$$

| Terim | Ne ölçer? |
|---|---|
| $\text{ilgi}$ | Zevkine yakınlık |
| $\text{taze}$ | Ne kadar yeni |
| $\text{kalite}$ | Genel beğeni |
| $\text{sosyal}$ | Çevrenin ilgisi |

### 2) Tazelik: zamanla sönen ilgi

$$
\text{taze}(i)=e^{-\lambda\,\Delta t_i},\qquad t_{1/2}=\frac{\ln 2}{\lambda}
$$

Örnek: $\lambda=0.1$ ve $\Delta t$ gün cinsinden olsun. Yarı ömür $\approx 6{,}93$ gündür.

```mermaid
xychart-beta
    title "Tazelik eğrisi, λ = 0.1"
    x-axis "Gün" [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    y-axis "taze(i)" 0 --> 1
    line [1, 0.905, 0.819, 0.741, 0.670, 0.607, 0.549, 0.497, 0.449, 0.407, 0.368]
```

### 3) Okuma ilerlemesi

$$
p_{\text{bölüm}}=\frac{\text{okunan}}{\text{toplam}},\qquad
P_{\text{seri}}=\frac{1}{N}\sum_{k=1}^{N}p_k
$$

Cihazlar çakışırsa "son yazan" değil, **en ileri okunan** kazanır:

$$
p^{*}=\max\left(p_{\text{web}},\,p_{\text{mobil}}\right)
$$

### 4) Topluluk sıralaması

Yalnızca oy sayısı yanıltıcıdır: 1 oyla %100 olumlu bir yanıt, 100 oyla %80 olumlu bir yanıttan iyi sayılmamalı.
Bu yüzden güven aralığının alt sınırı (Wilson) kullanılır:

$$
W=\frac{\hat p+\dfrac{z^2}{2n}-z\sqrt{\dfrac{\hat p(1-\hat p)}{n}+\dfrac{z^2}{4n^2}}}{1+\dfrac{z^2}{n}}
$$

$\hat p$ olumlu oy oranı, $n$ toplam oy, $z=1{,}96$ (%95 güven). Hesaplanmış örnekler:

| Olumlu / Toplam | Ham oran | Wilson $W$ | Sıra |
|---|---|---|---|
| 80 / 100 | %80 | **0,711** | 1 |
| 8 / 10 | %80 | **0,490** | 2 |
| 2 / 2 | %100 | **0,342** | 3 |
| 1 / 1 | %100 | **0,207** | 4 |

Sonuç: **çok ve net oy**, **az ve şanslı oya** karşı adil biçimde öne geçer.

### 5) Benzer içerik

İki içerik, tür/etiket vektörleri arasındaki açıyla karşılaştırılır:

$$
\text{benzerlik}(a,b)=\cos\theta=\frac{\vec a\cdot\vec b}{\lVert\vec a\rVert\,\lVert\vec b\rVert}
$$

Örnek: eksenler (fantezi, aksiyon, romantik) olsun. $\vec a=(1,1,0)$, $\vec b=(1,1,1)$ için

$$
\cos\theta=\frac{2}{\sqrt2\cdot\sqrt3}\approx 0{,}816
$$

### 6) Hepsi bir arada

```mermaid
flowchart LR
    A[Okuma ve izleme sinyalleri] --> F[Skor S]
    B["Tazelik e^(-λt)"] --> F
    C["Topluluk güveni W"] --> F
    D["Benzerlik cos θ"] --> F
    F --> R[Sana özel sıralama]
```

---

## Tasarım ilkeleri

| İlke | Uygulama |
|---|---|
| **Önce okuma** | Arayüz içeriğin önüne geçmez; tipografi ve boşluk önceliklidir |
| **Tutarlı kimlik** | Tüm ürünler aynı dili konuşur, her biri kendi karakterini taşır |
| **Her durumda dayanıklılık** | Yükleniyor, boş, hata ve dar ekran halleri baştan düşünülür |
| **Erişilebilirlik** | Okunabilir kontrast, klavye ve ekran okuyucu desteği hedeflenir |
| **Hız hissi** | Önce içerik, sonra süs |

---

## Teknoloji — çok kısa

| Katman | Kısaca |
|---|---|
| Sunucu | Python tabanlı güçlü bir web çatısı |
| Web | Modern, bileşen tabanlı arayüz teknolojileri |
| Mobil | Flutter ile yerel Android deneyimi |
| Veri | İlişkisel veritabanı ve önbellek |
| Akıllı özellikler | Yapay zekâ destekli içerik araçları |

> Ayrıntılar kasıtlı olarak paylaşılmaz. Bu bölüm "kutunun üstündeki özellik listesi" düzeyindedir.

---

## Güven ve gizlilik

- Kullanıcı verisi **ürünün kendisi için** kullanılır.
- Kimlik bilgileri ve gizli anahtarlar hiçbir zaman herkese açık depolarda tutulmaz.
- Yeni ve hassas özellikler, hazır oluncaya kadar **kapalı** bekler.
- Yazarların içeriği yazarlarınındır.

---

## Sık sorulanlar

<details>
<summary><b>NovZon ücretsiz mi?</b></summary>

Güncel kapsam ve seçenekler için [novzon.net](https://novzon.net) adresine bakın.
</details>

<details>
<summary><b>iOS uygulaması var mı?</b></summary>

Mobil uygulama şu an Android içindir. Güncel bilgi: [novzon.net/android](https://novzon.net/android/).
</details>

<details>
<summary><b>Kaynak kod açık mı?</b></summary>

Hayır. Bu depo tanıtım amaçlıdır ve açık kaynak lisansı sunmaz.
</details>

<details>
<summary><b>Yazar olmak için ne gerekir?</b></summary>

Bir hesap yeterli bir başlangıçtır. Studio erişimi ve yayın kuralları site üzerinde açıklanır.
</details>

<details>
<summary><b>Bir sorun ya da öneri bildirmek istiyorum.</b></summary>

[novzon.net](https://novzon.net) üzerindeki iletişim kanallarını kullanabilirsiniz.
</details>

---

## Yol haritası

```mermaid
timeline
    title NovZon yönü
    Bugün : Okuma ve yayın çekirdeği
          : Anime ve topluluk
          : Android uygulaması
    Sıradaki : Daha derin kişiselleştirme
             : Gelişmiş okuma deneyimi
    Ufukta : Daha zengin yazar araçları
           : Yeni medya türleri
```

> Yol haritası bir **niyet beyanıdır**, takvim taahhüdü değildir.

---

## İletişim

| | |
|---|---|
| 🌐 Web | [novzon.net](https://novzon.net) |
| 📱 Android | [novzon.net/android](https://novzon.net/android/) |
| 🧩 Geliştirici | [novzon.net/developers](https://novzon.net/developers/) |

<div align="center">

**NovZon** — hikâyeler burada buluşur.

<sub>© NovZon. Bu depo tanıtım amaçlıdır; kaynak kod içermez ve açık kaynak lisansı sunmaz.</sub>

</div>
