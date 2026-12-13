# QA Raporu — `en-US.Projectiles.json` (Mermiler / Minyonlar / Binekler)

## Özet

| Alan | Değer |
|---|---|
| EN kaynak | `İngilizce Dosyalar/Terraria.Localization.Content.en-US.Projectiles.json` |
| TR çeviri | `TerrariaTurkce/Content/Localization/en-US.Projectiles.json` |
| Sözlük | `Terimler.md` |
| Kapsam | EN 1037 / TR 1036 kayıt; **1 eksik kayıt** (`ProjectileName.TrapBomb` — bkz. #11), fazla kayıt yok, `{...}` yer tutucu uyumsuzluğu yok. Boş TR kayıtları kaynakta da boştur. `Yoyo`/`UFO`/`Uzi` sınıfı özel adların bırakılması diğer dillerle uyumludur; `{$ItemName.*}`/`{$ProjectileName.*}` göndermeleri doğru korunmuştur. |
| Toplam bulgu | **19** |

| Önem | Adet |
|---|---|
| CRITICAL | 2 |
| MAJOR | 7 |
| MINOR | 9 |
| STYLE | 1 |
| **Toplam** | **19** |

## Bulgu İndeksi

| # | Önem | Başlık | Tarama |
|---|---|---|---|
| [#1](#b1) | CRITICAL | Yanlış ad (“Demir”) | İlk |
| [#2](#b2) | MAJOR | Mermi adının sıfata çevrilmesi | İlk |
| [#3](#b3) | MAJOR | Sözlük ihlali (Daybloom) | İlk |
| [#4](#b4) | MAJOR | Yanlış meslek (“Hazine”) | İlk |
| [#5](#b5) | MAJOR | Sistematik sınıf hatası (Bolt → “Ok”) | İlk |
| [#6](#b6) | MAJOR | Ters çevrilmiş ad (yay ↔ ok) | İlk |
| [#7](#b7) | MAJOR | Adın renk sıfatına çevrilmesi | İlk |
| [#8](#b8) | MINOR | Grup teriminin düzleşmesi (“Kötü”) | İlk |
| [#9](#b9) | MINOR | Yanlış araç (“Çivi”) | İlk |
| [#10](#b10) | MINOR | Sözlük çakışması (“Sihirli”) | İlk |
| [#11](#b11) | CRITICAL | Eksik kayıt (TrapBomb) | Yeniden |
| [#12](#b12) | MAJOR | “Parlak Hava” (Lightning Aura) | Yeniden |
| [#13](#b13) | MINOR | #5 genişletmesi: Bolt→“Ok/Şimşek” ek kayıtları | Yeniden |
| [#14](#b14) | MINOR | #9 genişletmesi: Spike→“Çivi” ek kayıtları | Yeniden |
| [#15](#b15) | MINOR | #8 genişletmesi: Shard→“Kırık” ve kayıt sayıları | Yeniden |
| [#16](#b16) | MINOR | Saucer→“Daire” (bu dosyadaki kayıtlar) | Yeniden |
| [#17](#b17) | MINOR | Uydurma/bozuk adlar | Yeniden |
| [#18](#b18) | MINOR | Çevrilmemiş espri adları | Yeniden |
| [#19](#b19) | STYLE | Küçük tutarsızlıklar | Yeniden |

## Bulgular

## CRITICAL

<a id="b1"></a>

#### #1 — Yanlış ad (“Demir”)

| EN | TR | Düzeltme |
|---|---|---|
| `Anchor` | `Demir` | `Çapa` |

**Not:** Gemi çapası silahı `demir` (metal) diye çevrilmiş, eşya↔mermi bağı kopmuş ve ad bütünüyle yanlıştır.

<a id="b11"></a>

#### #11 — Eksik kayıt (TrapBomb)

| EN | TR | Düzeltme |
|---|---|---|
| `{$ProjectileName.Bomb}` (`ProjectileName.TrapBomb`) | *kayıt yok* | `{$ProjectileName.Bomb}` (EN ile aynı gönderme eklenecek; hedef kayıt `Bomba` olarak çevrilidir) |

**Not:** EN kaynak 1037 kayda çıkmış, TR 1036'da kalmıştır; tuzak bombası mermisi adsız kalır. Dosyadaki diğer tüm göndermeli kayıtlar eksiksizdir.


## MAJOR

<a id="b2"></a>

#### #2 — Mermi adının sıfata çevrilmesi

| EN | TR | Düzeltme |
|---|---|---|
| `Sword Beam` | `Parlak Kılıç` | `Kılıç Işını` |

**Not:** `Beam` (mermi hüzmesi) `parlak` sıfatı sanılmış; kardeş kayıtlar `Terra Işını`/`Gece Işını` düzenindedir ve de `Schwertstrahl`/fr `Rayon d'épée` hüzme anlamını doğrular.

<a id="b3"></a>

#### #3 — Sözlük ihlali (Daybloom)

| EN | TR | Düzeltme |
|---|---|---|
| `Daybloom Pellet` | `Gündoğumu Peleti` | `Gündüzparlayan Peleti` |

**Not:** Sözlük `Daybloom→Gündüzparlayan` derken `Gündoğumu` (sunrise, başka sözcük) yazılmıştır.

<a id="b4"></a>

#### #4 — Yanlış meslek (“Hazine”)

| EN | TR | Düzeltme |
|---|---|---|
| `Spelunker Glowstick` | `Hazine Parlakçubuğu` | `Mağaracı Parlakçubuğu` |

**Not:** `Spelunker` mağaracı/kaşif demektir, hazine değil; de `Höhlengänger`/fr `spéléo`/es `espeleólogo` da mağaracı kullanır (`Parlakçubuk` kısmı doğrudur).

<a id="b5"></a>

#### #5 — Sistematik sınıf hatası (Bolt → “Ok”)

| EN | TR | Düzeltme |
|---|---|---|
| `Amber Bolt` | `Kehribar Ok` | `Kehribar Cıvata` |
| `Diamond Bolt` | `Elmas Cıvata` (doğru, korunur) | `Elmas Cıvata` |

**Not:** `Ok` yay mermisidir, büyü mermisi `Cıvata` olmalıdır; dosya zaten 6/10 mücevher mermisinde `Cıvata` kullanır, azınlık (`Kehribar/Ametist/Su Oku`) buna çekilmelidir (Bkz. `QA_en-US.Items.md` #8 — aynı karar eşya tarafında da geçerlidir).

<a id="b6"></a>

#### #6 — Ters çevrilmiş ad (yay ↔ ok)

| EN | TR | Düzeltme |
|---|---|---|
| `Phantasm` | `Hayali Yay` | `Hayali Ok` |

**Not:** Kayıt ok mermisidir ama `Yay` (bow) yazılmış; kardeş kayıt `PhantasmalBolt→Hayali Cıvata` `Hayali` kısmının doğru olduğunu gösterir, yalnızca ad yanlıştır.

<a id="b7"></a>

#### #7 — Adın renk sıfatına çevrilmesi

| EN | TR | Düzeltme |
|---|---|---|
| `Blood Shot` | `Kan Kırmızı` | `Kanlı Atış` |

**Not:** `Shot` (atış) adı `Kırmızı` renk sıfatı sanılmış; de `Blutschuss`/fr `Tir de sang`/es `Tiro de sangre` atış anlamını korur.

<a id="b12"></a>

#### #12 — “Parlak Hava” (Lightning Aura)

| EN | TR | Düzeltme |
|---|---|---|
| `Lightning Aura` (DD2LightningAuraT1/T2/T3) | `Parlak Hava` | `Yıldırım Aurası` |

**Not:** `Aura` (hava/hale) ile `air` karıştırılmış, yıldırım bileşeni düşmüştür; aynı Aura Game dosyasındaki set bonusunda doğru olarak `Yıldırım Aurası` yazılmıştır.


## MINOR

<a id="b8"></a>

#### #8 — Grup teriminin düzleşmesi (“Kötü”)

| EN | TR | Düzeltme |
|---|---|---|
| `Crystal Vile Shard` | `Kötü Kristal Parçacık` | `Uğursuz Kristal Parça` |

**Not:** `Vile` Yozlaşma grubu terimidir (`Vilethorn`), genel `kötü` sözcüğüne indirgenmiş; ayrıca küçültme eki `Parçacık`, diğer tüm kırık kayıtlarındaki `Parça` (`Kristal Parçası`) ile tutarsızdır.

<a id="b9"></a>

#### #9 — Yanlış araç (“Çivi”)

| EN | TR | Düzeltme |
|---|---|---|
| `Crystal Spike` | `Kristal Çivi` | `Kristal Diken` |
| `Slime Spike` | `Balçık Çivi` | `Balçık Dikeni` |

**Not:** `Çivi` hırdavat demektir, hasar veren diken `Diken` olmalıdır.

<a id="b10"></a>

#### #10 — Sözlük çakışması (“Sihirli”)

| EN | TR | Düzeltme |
|---|---|---|
| `Enchanted Beam` | `Sihirli Işın` | `Büyülü Işın` |

**Not:** `Sihir` sözlükte Mana karşılığıdır; büyülü eşya geleneği `Büyülü` yönündedir, `Sihirli Işın` mana hüzmesi gibi okunur.

<a id="b13"></a>

#### #13 — #5 genişletmesi: Bolt→“Ok/Şimşek” ek kayıtları

| EN | TR | Düzeltme |
|---|---|---|
| `Brain Scrambling Bolt` | `Beyin Karıştıran Ok` | `Beyin Karıştıran Cıvata` |
| `Forbidden Bolt` (`ForbiddenMinionShot`) | `Yasak Şimşek` | `Yasak Cıvata` |

**Not:** Mücevher cıvatalarının çoğunluğu doğru `Cıvata` iken bu iki kayıt da azınlık kalıba katılır (#5'teki Kehribar/Ametist/Su üçlüsüne ek olarak toplam beş sapma).

<a id="b14"></a>

#### #14 — #9 genişletmesi: Spike→“Çivi” ek kayıtları

| EN | TR | Düzeltme |
|---|---|---|
| `Ice Spike` (`IceSpike`, `DeerclopsIceSpike`) | `Buz Çivisi` | `Buz Dikeni` |
| `Jungle Spike` | `Orman Çivisi` | `Orman Dikeni` |
| `Crystal Spike` (`QueenSlimeMinionBlueSpike`) | `Kristal Çivi` | `Kristal Diken` |
| `Tentacle Spike` | `Dokunaç Çivisi` | `Dokunaç Dikeni` |

**Not:** #9'daki iki kayda ek olarak beş kayıt daha aynı hatayı taşır; `RollingCactusSpike→Yuvarlanan Kaktüs Dikeni` ve `SpikyBall→Dikenli Top` doğru karşılıkların dosyada zaten bulunduğunu gösterir.

<a id="b15"></a>

#### #15 — #8 genişletmesi: Shard→“Kırık” ve kayıt sayıları

| EN | TR | Düzeltme |
|---|---|---|
| `Frost Shard` | `Ayaz Kırık` | `Ayaz Parçası` (`Titanium Shard→Titanyum Parçası`, `Crystal Shard→Kristal Parçası` doğru iken) |
| `Crystal Vile Shard` (#8) | `Kötü Kristal Parçacık` (Head + Shaft, 2 kayıt) | `Uğursuz Kristal Parça` (iki kayıt da) |
| `Phantasm` (#6) | `Hayali Yay` (`Phantasm` + `PhantasmArrow`, 2 kayıt) | `Hayali Ok` |
| `Blood Shot` (#7) | `Kan Kırmızı` (`BloodShot` + `BloodNautilusShot`, 2 kayıt) | `Kanlı Atış` |

<a id="b16"></a>

#### #16 — Saucer→“Daire” (bu dosyadaki kayıtlar)

| EN | TR | Düzeltme |
|---|---|---|
| `Saucer Laser` / `Saucer Scrap` | `Daire Lazeri` / `Daire Parçası` | `Uçan Daire Lazeri` / `Uçan Daire Parçası` (Bkz. `QA_en-US.NPCs.md` #8/#14) |

<a id="b17"></a>

#### #17 — Uydurma/bozuk adlar

| EN | TR | Düzeltme |
|---|---|---|
| `Soulscourge Pirate` | `Ruhkamçılıyan Korsan` | `Ruh Kamçısı Korsan` |
| `Arc Surge` | `Ark Dalgası` | `Ark Dalgalanması` (`Ark` Nuh'un Gemisi olarak okunur) |
| `Hurtnado` | `Acıtankasırga` | `Acıtan Kasırga` (kelimeler bitiştirilmiştir) |
| `Alien Goop` | `Uzaylı Çapağı` | `Uzaylı Sümüğü` (`Çapak` göz çapağıdır) |

<a id="b18"></a>

#### #18 — Çevrilmemiş espri adları

| EN | TR | Düzeltme |
|---|---|---|
| `Drippler Crippler` (2 kayıt: ana mermi + ExtraBall) | `Drippler Crippler` | `Damlatıcı Sakatlayıcı` |
| `Lil' Harpy` | `Minik Harpy` | `Minik Harpi` (eşya adları `Harpi` kullanır; Bkz. `QA_en-US.Items.md` #21) |


## STYLE

<a id="b19"></a>

#### #19 — Küçük tutarsızlıklar

| EN | TR | Düzeltme |
|---|---|---|
| `Bullet` (`SilverBullet`) | `Mermi` | `Kurşun` (dosyanın geri kalanındaki tüm mermiler `Kurşun`dur) |
| `Infused Fertilizer` | `Demlenmiş Gübre` | `Büyülü Gübre` önerilir (`Demlenmiş` çay demleme çağrışımı yapar; `Infused` burada büyüyle aşılanmadır) |

## Terminoloji Kararları

| Terim | Çeviriler (grep) | Karar |
|---|---|---|
| Bolt (büyü mermisi) | `Cıvata` (çoğunluk) / `Ok` (#5 azınlık) | Karar: `Cıvata` — azınlık düzeltilecek (Bkz. `QA_en-US.Items.md` #8). |
| Arrow | `Ok` (tutarlı) | Karar: korunacak; #6 `Yay` hatası düzeltilecek. |
| Spike (diken) | `Çivi` (#9) | Karar: `Diken`. |
| Shard | `Parça(sı)` (çoğunluk) / `Parçacık` (#8) | Karar: `Parça`. |
| Slime | `Balçık` (tutarlı: `Yavru Balçık`, `Balçık Kırbacı/Kancası`) | Karar: korunacak. |
| Beam | `Işını` (çoğunluk) / `Parlak` (#2) | Karar: `Işın(ı)` — #2 düzeltilecek. |
| Daybloom | `Gündüzparlayan` (sözlük) / `Gündoğumu` (#3) | Karar: `Gündüzparlayan`. |
| Glowstick | `Parlakçubuk` (tutarlı) | Karar: korunacak; #4 yalnızca ön ad düzeltilecek. |

## Notlar

- Sayı ve gönderme bütünlüğü sağlamdır; `{$...}` kalıpları çevrilmemeli.
- Bu dosya, eşya dosyasından zayıftır; #1–#7 düzeltilmeden sürüme alınmamalıdır.
- Kalan iş: `Bolt=Cıvata` ve `Spike=Diken` toplu standardizasyonu, `Terimler.md` güncellemesi (`Çapa`, `Kılıç Işını`, `Mağaracı`).
- Yeniden tarama notları: 1037 kaydın tamamı okundu; yer tutucu uyumsuzluğu yoktur, boş kayıtlar kaynakla aynıdır. Özdeş kayıtların çoğunluğu aynı EN adını paylaşan varyantlardır (`Yoyo`, `Rocket`, `Golf Ball` aileleri) ve kaynakla sadıktır. `Ball 'O Hurt→Acı Topu` çevirisi doğrudur. Not: `Nebula Blaze` / `Nebula Blaze Ex` çifti EN'de farklıyken TR'de ikisi de `Bulutsu Ateşi` olmuştur (`Ex` eki düşmüştür) — küçük çakışma olarak düzeltme listesine eklenebilir.
