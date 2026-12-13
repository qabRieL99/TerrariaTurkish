# QA Raporu — `en-US.NPCs.json` (NPC Adları)

## Özet

| Alan | Değer |
|---|---|
| EN kaynak | `İngilizce Dosyalar/Terraria.Localization.Content.en-US.NPCs.json` |
| TR çeviri | `TerrariaTurkce/Content/Localization/en-US.NPCs.json` |
| Sözlük | `Terimler.md` |
| Kapsam | 730 kayıt; eksik/fazla kayıt yok, yer tutucu uyumsuzluğu yok. ~51 özdeş kaydın bir kısmı doğrudur (`Tim`, `Fritz`, `Frankenstein`, `Lamia`, `Golem`, `Medusa`, `Paladin`, `Yeti`, `Krampus`, `Plantera` — tüm diller özel ad diye bırakır); ancak aşağıdaki tür adları diğer diller çevirmişken TR bırakmıştır. Olumlu: `Nymph→Orman Perisi`, `Mothron→Güvetron`, `DukeFishron→Dük Balıkejder`, `Skeletron→İskeletron`, tüm balçık adları `* Balçık` (`Kaka Balçık` dahil) sözlükle uyumludur. |
| Toplam bulgu | **17** |

| Önem | Adet |
|---|---|
| MAJOR | 4 |
| MINOR | 12 |
| STYLE | 1 |
| **Toplam** | **17** |

## Bulgu İndeksi

| # | Önem | Başlık | Tarama |
|---|---|---|---|
| [#1](#b1) | MAJOR | Anlamsız ad (“Yaprakçığlığı”) | İlk |
| [#2](#b2) | MAJOR | Çevrilmemiş simgesel ad (Dryad) | İlk |
| [#3](#b3) | MAJOR | Çevrilmemiş tür adı (Harpy) | İlk |
| [#4](#b4) | MAJOR | Kısaltılmış dost adı (Trüf) | İlk |
| [#5](#b5) | MINOR | Çevrilmemiş espri adı (Eyezor) | İlk |
| [#6](#b6) | MINOR | Çevrilmemiş kelime oyunu (Herpling/Derpling) | İlk |
| [#7](#b7) | MINOR | Çevrilmemiş tür adları (Wyvern/Lihzahrd) | İlk |
| [#8](#b8) | MINOR | Yanlış araç (“Daire”) | İlk |
| [#9](#b9) | MINOR | Çevrilmemiş ad (Cyborg) | İlk |
| [#10](#b10) | MINOR | Elemental yerine “Saf” (sistematik) | Yeniden |
| [#11](#b11) | MINOR | Yanlış sözcük kümesi | Yeniden |
| [#12](#b12) | MINOR | Bozuk ad (“Jackirge”) | Yeniden |
| [#13](#b13) | MINOR | İngilizce kalan tür sıfatları (Topaz / Macaw) | Yeniden |
| [#14](#b14) | MINOR | Ad çakışmaları (üç çift) | Yeniden |
| [#15](#b15) | MINOR | Charger ve Tumbleweed ad uyumsuzlukları | Yeniden |
| [#16](#b16) | MINOR | Tür adında yanlış karşılıklar | Yeniden |
| [#17](#b17) | STYLE | Uydurma/bozuk sözcükler | Yeniden |

## Bulgular

## MAJOR

<a id="b1"></a>

#### #1 — Anlamsız ad (“Yaprakçığlığı”)

| EN | TR | Düzeltme |
|---|---|---|
| `Everscream` | `Yaprakçığlığı` | `Sonsuzçığlık` |

**Not:** Mevcut ad `yaprakçık` yazımına benzeyen anlamsız bir türevdir; de `Immerschrei`/fr `Hurléternel`/es `Gritoeterno` çığlık esprisini korur.

<a id="b2"></a>

#### #2 — Çevrilmemiş simgesel ad (Dryad)

| EN | TR | Düzeltme |
|---|---|---|
| `Dryad` | `Dryad` | `Driyad` |

**Not:** de/fr `Dryade`, es `Dríada`, ru `Дриада` yerelleştirmişken TR bırakmıştır; görünürlüğü yüksek dost NPC'dir.

<a id="b3"></a>

#### #3 — Çevrilmemiş tür adı (Harpy)

| EN | TR | Düzeltme |
|---|---|---|
| `Harpy` | `Harpy` | `Harpi` |

**Not:** Sözlük `Harpy=?` diye açık bırakmıştır; de `Harpyie`/fr `Harpie`/es `Arpía`/ru `Гарпия` çevirmiştir (`HarpyChest/Dresser` kayıtları da bu karara bağlanacaktır).

<a id="b4"></a>

#### #4 — Kısaltılmış dost adı (Trüf)

| EN | TR | Düzeltme |
|---|---|---|
| `Truffle` | `Trüf` | `Yermantarı` |

**Not:** Ad kesilmiş gibidir ve sözlük `Tuffle→Yermantarı` der; dost NPC adı sözlüğe çekilmelidir.


## MINOR

<a id="b5"></a>

#### #5 — Çevrilmemiş espri adı (Eyezor)

| EN | TR | Düzeltme |
|---|---|---|
| `Eyezor` | `Eyezor` | `Gözor` |

**Not:** de `Schandfleck`/fr `Zombolaire`/es `Ojozor`/ru `Глазор` göz+jilet esprisini uyarlamışken TR İngilizce bırakmıştır.

<a id="b6"></a>

#### #6 — Çevrilmemiş kelime oyunu (Herpling/Derpling)

| EN | TR | Düzeltme |
|---|---|---|
| `Herpling` | `Herpling` | `Sersemçik` (karar tablosuna bakınız) |
| `Derpling` | `Derpling` | `Şapşal` (karar tablosuna bakınız) |

**Not:** fr (`Bêta`/`Benêt`), es (`Lerduno`/`Tontuno`), ru (`Дурализень`) çevirmiştir; de bırakmıştır — iki yön de savunulabilir, sözlükte açık karar verilecek.

<a id="b7"></a>

#### #7 — Çevrilmemiş tür adları (Wyvern/Lihzahrd)

| EN | TR | Düzeltme |
|---|---|---|
| `Wyvern` | `Wyvern` | `Viverna` (karar tablosuna bakınız) |
| `Lihzahrd` | `Lihzahrd` | `Lizahrd` (karar tablosuna bakınız) |

**Not:** de `Lindwurm`/fr `Vouivre`/es `Guiverno`/ru `Виверна` yerelleştirmiştir; özel ad politikası sözlükte kayda bağlanacak.

<a id="b8"></a>

#### #8 — Yanlış araç (“Daire”)

| EN | TR | Düzeltme |
|---|---|---|
| `Martian Saucer` | `Marslı Daire` | `Marslı Uçan Dairesi` |

**Not:** `Daire` geometrik şekildir, UFO karşılığı `Uçan Daire` deyimidir; de `Marsianer-UFO`/fr `Soucoupe martienne` bunu doğrular.

<a id="b9"></a>

#### #9 — Çevrilmemiş ad (Cyborg)

| EN | TR | Düzeltme |
|---|---|---|
| `Cyborg` | `Cyborg` | `Siborg` |

**Not:** es `Ciborg`/ru `Киборг` çeviriyazmış, de/fr bırakmıştır; düşük görünürlüklüdür, iki yön de kabul edilir ama karar kayda bağlanacak.

<a id="b10"></a>

#### #10 — Elemental yerine “Saf” (sistematik)

| EN | TR | Düzeltme |
|---|---|---|
| `Chaos Elemental` / `Ice Elemental` / `Granite Elemental` / `Sand Elemental` | `Saf Kaos` / `Saf Buz` / `Saf Granit` / `Saf Kum` | `Kaos Elementi` / `Buz Elementi` / `Granit Elementi` / `Kum Elementi` |

**Not:** `Elemental` bir yaratık türüdür, saflık derecesi değildir; dört kayıt da aynı hatayı taşır ve yaratık adı nitelik adına dönüşür.

<a id="b11"></a>

#### #11 — Yanlış sözcük kümesi

| EN | TR | Düzeltme |
|---|---|---|
| `Martian Walker` | `Marslı Aylak` | `Marslı Yürüyen` (`Aylak` aylak gezen kişi demektir; kayıt gezgin savaş makinesidir) |
| `Antlion Swarmer` / `Giant Antlion Swarmer` | `Sarıcı Karınca Aslanı` / `Dev Karınca Aslanı Sarıcısı` | `Sürücü Karınca Aslanı` / `Dev Sürücü Karınca Aslanı` |
| `Crystal Thresher` (`SandsharkHallow`) | `Kristal Harmanı` | `Kristal Harmanlayıcı` (thresher köpekbalığı türüdür; `harman` harman yeri demektir) |
| `Sluggy` (balçık öncesi larvası) | `Zorlu` | `Sümüklü` (`Zorlu` güçlük demektir, sümüklü böcek değildir) |
| `Squire Slime` | `Kavalye Balçık` | `Yaver Balçık` (`Kavalye` süvari/centilmen demektir; squire yaverdir) |

<a id="b12"></a>

#### #12 — Bozuk ad (“Jackirge”)

| EN | TR | Düzeltme |
|---|---|---|
| `Hoppin' Jack` (`NPCName.HoppinJack`) | `Hoplayan Jackirge` | `Zıplayan Jack` |

**Not:** Son sözcük anlamsız bir türevdir; balkabağı yaratığının zıplama esprisi kaybolmuştur.

<a id="b13"></a>

#### #13 — İngilizce kalan tür sıfatları (Topaz / Macaw)

| EN | TR | Düzeltme |
|---|---|---|
| `Topaz Squirrel` / `Topaz Bunny` | `Topaz Sincap` / `Topaz Tavşan` | `Sarı Yakut Sincap` / `Sarı Yakut Tavşan` (sözlük `Topaz→Sarı Yakut`; kardeş mücevher kayıtları `Mortaş/Safir/Zümrüt/Yakut/Elmas/Kehribar` Türkçedir) |
| `Scarlet Macaw` / `Blue Macaw` | `Kızıl Macaw Papağanı` / `Mavi Macaw Papağanı` | `Kızıl Ara Papağanı` / `Mavi Ara Papağanı` (kök dosya `Misc.Macaw→Ara Papağanı`) |

<a id="b14"></a>

#### #14 — Ad çakışmaları (üç çift)

| EN | TR | Düzeltme |
|---|---|---|
| `Pirate Corsair` / `Pirate Deckhand` | ikisi de `Korsan Tayfa` | `Korsan Yağmacısı` / `Korsan Tayfa` (ayrım korunmalı) |
| `Firefly` / `Lightning Bug` | ikisi de `Ateşböceği` | `Ateşböceği` / `Yıldırım Böceği` (iki ayrı yem yaratığıdır; Bkz. `DD2LightningBugT3` kaydı da `Ateşböceği` taşır) |
| `Gnome` (`NPCName.Gnome`) / `Pygmy` (eşya/mermi adı) | ikisi de `Cüce` | `Gnome→Bahçe Cücesi`, `Pygmy→Cüce` (sözlük kararı) |

<a id="b15"></a>

#### #15 — Charger ve Tumbleweed ad uyumsuzlukları

| EN | TR | Düzeltme |
|---|---|---|
| `Antlion Charger` / `Giant Antlion Charger` | `Karınca Aslanı Savaş Atı` / `Dev Karınca Aslanı Süvarisi` | `Karınca Aslanı Hücumcusu` / `Dev Karınca Aslanı Hücumcusu` (`Savaş Atı` ve `Süvari` aynı kavramın iki farklı, atlı karşılığıdır) |
| `Angry Tumbler` (Tumbleweed) | `Kızgın Horozibiği` | `Kızgın Kırbaç Otu` (Game açıklaması `kırbaç otu` der; `horozibiği` bir süs bitkisidir) |

<a id="b16"></a>

#### #16 — Tür adında yanlış karşılıklar

| EN | TR | Düzeltme |
|---|---|---|
| `Black Recluse` (zehirli örümcek) | `Kara Münzevi` | `Kara Keşiş Örümceği` (`Münzevi` münzevi kişi demektir, tür adı değildir) |
| `Tactical Skeleton` | `Tedbirli İskelet` | `Taktikçi İskelet` |
| `Necromancer` | `Nekromans` | `Nekromantçı` (`Nekromans` uğraşın adıdır, yapanın adı değildir) |


## STYLE

<a id="b17"></a>

#### #17 — Uydurma/bozuk sözcükler

| EN | TR | Düzeltme |
|---|---|---|
| `Shadowflame Apparition` | `Gölge Alevi Cisimlenicisi` | `Gölge Alevi Hayaleti` |
| `World Feeder` (`SeekerHead/Body`) | `Cihan Besleyen` | `Dünya Yiyici` (Eater of Worlds ailesindendir; `Besleyen` fiili ters yönlüdür) |
| `Angry Bones` | `Sinirli Kemik` | `Sinirli Kemikler` (topluluk adı çoğuldur) |
| `Vile Ghoul` / `Tainted Ghoul` | `İğrenç Gulyabani` / `Kusurlu Gulyabani` | `Uğursuz Gulyabani` / `Lekeli Gulyabani` (Bkz. `QA_en-US.Projectiles.md` #8 `Vile→Uğursuz` kararı) |

## Terminoloji Kararları

| Terim | Çeviriler (grep) | Karar |
|---|---|---|
| Everscream | `Yaprakçığlığı` (#1) | Karar: `Sonsuzçığlık`. |
| Dryad | `Dryad` (#2) | Karar: `Driyad` — sözlüğe işlenecek. |
| Harpy | `Harpy` (#3) | Karar: `Harpi` — sözlükteki `?` bu kararla doldurulacak. |
| Truffle | `Trüf` (#4) | Karar: `Yermantarı` (sözlük `Tuffle` kaydı genişletilecek). |
| Eyezor | `Eyezor` (#5) | Karar: `Gözor`. |
| Herpling / Derpling | EN (#6) | Karar: sözlükte açık hüküm (`Sersemçik`/`Şapşal` önerisi veya muafiyet). |
| Wyvern / Lihzahrd | EN (#7) | Karar: özel ad politikası sözlüğe yazılacak (`Viverna`/`Lizahrd` önerisi). |
| Cyborg | `Cyborg` (#9) | Karar: `Siborg` önerisi, düşük öncelik. |
| Slime / Goblin / Cultist | `Balçık` / `Cincüce` / `Tarikatçı` (tutarlı) | Karar: korunacak. |
| Efsanevi adlar (Golem/Medusa/Paladin/Yeti/Krampus/Plantera/Lamia/Tim/Fritz) | EN (doğru) | Karar: İngilizce kalır, düzeltilmeyecek. |
| Elemental | `Saf Kaos/Saf Buz/Saf Granit/Saf Kum` (#10) | Karar: `... Elementi` kalıbı. |
| Topaz (tür sıfatı) | EN `Topaz` (#13) / sözlük `Sarı Yakut` | Karar: `Sarı Yakut` — Bkz. `QA_en-US.Items.md` #18. |
| Martian Saucer | `Marslı Daire` (4 kayıt: Saucer/Cannon/Core/Turret, #8 genişletmesi) | Karar: `Marslı Uçan Dairesi` ailesi — #8'deki tabloya üç kayıt daha eklenmelidir. |

## Notlar

- Dosya ~%93 çevrilidir; balçık ve dost NPC adlandırması örnek düzeydedir.
- Kalan iş: #1–#4 düzeltmeleri, sözlük güncellemesi (`Harpi`, `Driyad`, özel ad politikası, `Martian Saucer→Marslı Uçan Dairesi`).
- Yeniden tarama notları: 730 kaydın tamamı tek tek okundu; eksik/fazla kayıt ve yer tutucu uyumsuzluğu yoktur (0). Çoğu hayvan adı (`Kartal` yerine doğru karşılıklar: Alakarga, Batağan, Süne, Yusufçuk) ve balçık ailesi örnek düzeydedir. `Enchanted Nightcrawler→Efsunlu Yersolucanı` kaydı, `Items` #11'deki `Mythical→Efsunlu` önerisiyle çakışır; iki karardan biri `Büyülü` ailesine çekilmelidir (Bkz. `QA_en-US.Items.md` #19).
