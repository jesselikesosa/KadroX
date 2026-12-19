[![KadroX • Kadronu kur. Sahaya çık.](docs/images/hero.svg)](https://jesselikesosa.github.io/mac-gunu/)

# KadroX

Halı saha grubun için maç oluştur, davet bağlantısını paylaş ve iki takımı sahada düzenle. Maçtan sonra herkes kendi hesabından oy versin. Farklı gruplarla oynasan da rating’in, kartın ve MVP başarıların aynı profilde biriksin.

**[KadroX’u aç ↗](https://jesselikesosa.github.io/mac-gunu/)** · [Maç kurma](#mac-kurma) · [Oylama](#oylama) · [Kartlar](#kartlar) · [Kariyer](#kariyer) · [Revizyonlar](#revizyonlar)

> **Web beta** · Telefon ve bilgisayar tarayıcısından kullanabilirsin. Aşağıdaki görseller uygulamanın tasarımı ve kart şablonlarıyla hazırlanmış temsili örneklerdir. Oyuncu adları ve puanlar örnektir.

<a id="mac-kurma"></a>

## 01 · Maç kurma ve kadro paylaşımı

![Cuma gecesi için iki takımın 3-2-1 dizilişiyle yerleştiği 7×7 saha](docs/images/pitch.svg)

| Maçı düzenliyorsan | Davet aldıysan |
| --- | --- |
| **Maçlarım → Maç oluştur** bölümünden maç adını ve takım başına oyuncu sayısını seç. | Davet bağlantısını aç. Hesabınla giriş yap veya kaydol. |
| **Kadroyu oluştur** düğmesine bastığında o maçın yöneticisi olursun. | Bağlantıyı daha önce kopyaladıysan **Maçlarım → Maça katıl** alanına yapıştır. |
| Daveti gruba gönder. Takım ortalamalarını karşılaştırıp **Yer değiştir** ile iki oyuncunun yerini değiştir. | Kadroda bir oyuncuya dokunarak profilini, kartını ve kaç kez MVP seçildiğini gör. |

**Desteklenen formatlar** · 5×5, 6×6, 7×7, 8×8, 9×9 ve 11×11.

**Davet bağlantısı** oyuncuların maça katılmasını sağlar. **Kadroyu paylaş → PNG indir** ile son dizilişi görsel olarak gruba gönderebilirsin. Cihaz destekliyorsa doğrudan paylaşım da açılır.

<a id="oylama"></a>

## 02 · Kim kime oy verebilir?

**Aynı maçtaysanız ek istek gerekmez.** Sahada takım arkadaşının veya rakibinin kartını açıp **Oy ver** seçeneğine dokun. Aynı maçta yeniden puan verirsen önceki değerlendirmen güncellenir. Kendine oy veremezsin.

**Maç dışında** arkadaşının onayı gerekir. **Maçlarım → Oyuncu ara** bölümünde tam kullanıcı adını yaz. Arkadaşın **İstekler** bölümünden onay verdiğinde sen de **Gönderilen → Oy ver** yoluyla puanlayabilirsin.

![Oyuncu arama, onay ve altı kaydırıcıyla arkadaş değerlendirmesi](docs/images/vote.svg)

- Onay tek yönlüdür. Alıcı, oy gönderilene kadar izni geri çekebilir.
- Maç dışında aynı oyuncuya bir kez oy verebilirsin. Gönderilen puan değiştirilemez.
- İstek reddedilir veya izin geri çekilirse yeni istek için 7 gün beklenir.
- Arkadaş oyları kariyer rating’ine katılır. Maç veya MVP sayısını artırmaz.

### Stat rehberi

Her özelliğe **1–99** arasında puan verilir. Bir oyuncunun rating’i en az **iki farklı kişi** değerlendirme yaptığında görünür.

| Stat | Sahada neye bakılır? |
| --- | --- |
| **PAC · Hız** | İlk adımda hızlanma ve sprint |
| **SHO · Şut** | İsabet, şut gücü ve bitiricilik |
| **PAS · Pas** | Kısa ve uzun paslarda isabet, doğru zamanda doğru oyuncuyu bulma |
| **DRI · Dripling** | İlk kontrol, dar alanda top sürme ve rakip geçme |
| **DEF · Defans** | Pozisyon alma, top kapma ve kalecilerde kurtarış |
| **PHY · Fizik** | Dayanıklılık, denge ve ikili mücadele |

Her stat, o özellik için verilen geçerli oyların ortalamasıdır. Örneğin beş kişinin verdiği **75, 80, 90, 99 ve 50** hız puanları kartta **79 PAC** görünür.

Genel rating hesaplanırken maçtaki mevki dikkate alınır. Örneğin santraforda şut, orta sahada pas daha etkilidir. Maç dışındaki oylarda profilde seçili mevki kullanılır. Mevki boşsa altı stat eşit ağırlık taşır.

<a id="kartlar"></a>

## 03 · Oyuncu kartları ve MVP

![Örnek oyuncu kartları. 47–64 Bronz, 65–74 Gümüş, 75–89 Altın, 90–99 Ejderha ve maçın MVP’si için TOTY](docs/images/cards.svg)

| Genel rating | Kart |
| --- | --- |
| Henüz puan yok veya 47’nin altında | Standart profil |
| 47–64 | Bronz |
| 65–74 | Gümüş |
| 75–89 | Altın |
| 90–99 | Ejderha |

Kart seviyesi toplam rating değiştikçe otomatik güncellenir. **64 → 65** geçişinde Bronz kart Gümüş olur. Rating tekrar 64’e düşerse Bronz kart geri gelir.

**Maçın yıldızı** ayrı bir oylamayla seçilir. Maç bitince yönetici oylamayı açar. Her oyuncu kendisi dışında bir kişiyi seçer. Eşitlik olursa liderler arasında yeni tur açılır. Kazanan o maçta **TOTY** kartıyla görünür. Profilde kaç kez MVP seçildiği gösterilir.

<a id="kariyer"></a>

## 04 · Profil ve kariyer gelişimi

![Dört örnek maçtaki toplam rating’in 64’ten 65’e, ardından 67’ye yükselip 66’ya düşmesi](docs/images/career.svg)

**Profilim → Kariyer gelişimi** ekranında genel rating’i veya tek bir statı seç. Grafikteki bir noktaya dokunarak ilgili maçın adını, tarihi ve o ana kadarki toplam değerlendirme sayısını görebilirsin. Maç dışındaki oylar **Arkadaş değerlendirmesi** olarak görünür.

- **Profilim → Profili düzenle** bölümünde kendi fotoğrafını, adını, benzersiz kullanıcı adını ve mevkini düzenleyebilirsin. Mevki seçenekleri KL (Kaleci), DF (Defans), OS (Orta saha) ve ST (Santrafor).
- Kart açıldığında tarayıcı fotoğrafın arka planını cihazda temizlemeyi dener. İşlem başarısız olursa orijinal fotoğraf kullanılır. **Kartı indir** ile PNG kopyasını alabilirsin.
- Girişte kullanıcı adını veya doğrulanmış e-postanı kullanabilirsin. **Şifremi unuttum** ve **Kullanıcı adımı unuttum** seçenekleri giriş ekranındadır. Şifre yenileme mevcut hesabı korur.

<a id="revizyonlar"></a>

## 05 · Eklenen özellikler ve revizyonlar

En yeni değişiklikler üstte yer alır. Kayıt bağlantıları ilgili kod değişikliğini açar.

| Tarih (UTC) | Değişiklik | Kayıt |
| --- | --- | --- |
| 19 Aralık 2026 | Oyuncu arama, tek yönlü onay, maç dışı puanlama ve stat rehberi eklendi. | [`0baed75`](https://github.com/jesselikesosa/mac-gunu/commit/0baed75eac72c7c1a6794d377f333c2cbc92870e) |
| 19 Aralık 2026 | 90 ve üzeri rating için Ejderha kartı ve cihazda portre işleme eklendi. | [`c70a2ff`](https://github.com/jesselikesosa/mac-gunu/commit/c70a2ff079649e5dadeaedaf16bf6965761f15a2) |
| 19 Aralık 2026 | Bronz, Gümüş ve Altın kartlara ayrı görseller geldi. Açık profillerin oylarla güncellenmesi sağlandı. | [`84d4e92`](https://github.com/jesselikesosa/mac-gunu/commit/84d4e92a5cc44d809d54b99f9e46fc49b0188344) |
| 19 Aralık 2026 | ST etiketi Santrafor olarak düzeltildi. Karşılama ekranından örnek maç kaldırıldı. | [`2002b68`](https://github.com/jesselikesosa/mac-gunu/commit/2002b6846a767f166251b114e68106790dc7c78a) |
| 19 Aralık 2026 | Profilde mevki seçimi ve Maçlarım ekranında bağlantıyla katılma eklendi. Eski giriş seçenekleri kaldırıldı. | [`4641a5f`](https://github.com/jesselikesosa/mac-gunu/commit/4641a5ff289da2fd76feaacc051e888ae788c031) |
| 19 Aralık 2026 | Masaüstü düzeni, e-postayla giriş ve kullanıcı adı hatırlatma eklendi. | [`3e20aaa`](https://github.com/jesselikesosa/mac-gunu/commit/3e20aaac6655ff18818345ef3b6cacd1341a00d0) |
| 19 Aralık 2026 | E-posta doğrulaması, mevcut hesaba e-posta bağlama ve tek kullanımlık kodla şifre yenileme eklendi. | [`2bdb1a9`](https://github.com/jesselikesosa/mac-gunu/commit/2bdb1a9e007b0851be9f6f33410275f2d6c6612c) |
| 19 Aralık 2026 | Maç Günü adı KadroX olarak değişti. Mevcut davet bağlantıları korundu. | [`658317c`](https://github.com/jesselikesosa/mac-gunu/commit/658317c4b1b819e2b733f83842c286be1a643eeb) |
| 18 Aralık 2026 | Ortak hesaplar, cihazlar arası profil ve maç davetleri eklendi. Yeni sayfa açılışında giriş zorunlu oldu. | [`40be210`](https://github.com/jesselikesosa/mac-gunu/commit/40be210ad0d0f9d2178bc12366e267a3a7ab20b6) · [`81b3ebf`](https://github.com/jesselikesosa/mac-gunu/commit/81b3ebf650bce42ccf8192d29427c567e886f8ba) |
| 18 Aralık 2026 | Mobil demo yayımlandı. Kadrodan Maçlarım ekranına dönüş eklendi. | [`dd4119f`](https://github.com/jesselikesosa/mac-gunu/commit/dd4119f00efde42e11d216ca1ab06ea8bd2f56e3) · [`2ec85a0`](https://github.com/jesselikesosa/mac-gunu/commit/2ec85a0986a2fa528c11c2e80a12c1b42cd59c36) |

[Değişiklik geçmişinin tamamı](https://github.com/jesselikesosa/mac-gunu/commits/main/)

## 06 · Teknik yapı ve test durumu

| Katman | Görevi |
| --- | --- |
| [index.html](./index.html) · HTML, CSS, JavaScript ve Canvas | Mobil ve masaüstü arayüzü, saha çizimi, kartlar ve PNG çıktıları |
| GitHub Pages | Web uygulamasının yayını |
| Supabase Edge Functions ve PostgreSQL | Oturumlar, maç üyeliği, oy izinleri ve kariyer hesapları |
| Brevo | Doğrulama ve hesap kurtarma e-postaları |

Bu depo web istemcisini içerir. Hesap ve maç işlemleri çalışan sunucuya bağlıdır. Yerel bir HTML kopyası, bağımsız bir KadroX kurulumu sağlamaz.

**Simülasyonda kontrol edildi** · 7×7 ve 11×11 kadrolarda 644 doğrudan değerlendirme, izinsiz oyların engellenmesi, kart geçişleri ve kariyer ortalamaları.

**Saha testinde doğrulanacak** · 14–22 kişinin aynı anda kullanımı, farklı telefonlarda portre kalitesi ve gerçek hesaplarla davet akışı.

---

**[KadroX’u aç ve ilk maçını oluştur →](https://jesselikesosa.github.io/mac-gunu/)**
