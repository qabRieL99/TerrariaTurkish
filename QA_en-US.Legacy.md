# QA Raporu — `en-US.Legacy.json` (Klasik Menü / Arayüz / Diyalog)

## Özet

| Alan | Değer |
|---|---|
| EN kaynak | `İngilizce Dosyalar/Terraria.Localization.Content.en-US.Legacy.json` |
| TR çeviri | `TerrariaTurkce/Content/Localization/en-US.Legacy.json` |
| Sözlük | `Terimler.md` |
| Kapsam | 1216 kayıt; eksik/fazla kayıt yok, `{...}` yer tutucu uyumsuzluğu yok. 81 özdeş kaydın tamamı doğrudur (simgeler `←/→`, klavye düzeni `abc / ABC / !@#`, sohbet komutları `/playing//players//roll`, `{$ItemName.*}` göndermeleri). `LegacyDialog` (392), `LegacyInterface` (126), `LegacyWorldGen` (94) altlarında özdeş kayıt yoktur; örneklemde ton, emir kipleri ve espriler korunmuştur (`Toprak bloklarıma bi' bak`). |
| Toplam bulgu | **12** |

| Önem | Adet |
|---|---|
| MAJOR | 1 |
| MINOR | 7 |
| STYLE | 4 |
| **Toplam** | **12** |

## Bulgu İndeksi

| # | Önem | Başlık | Tarama |
|---|---|---|---|
| [#1](#b1) | MINOR | Düşen port yuvası | İlk |
| [#2](#b2) | MINOR | Tutarsız yuva sözcüğü | İlk |
| [#3](#b3) | STYLE | Tuş adı (bilinçli bırakma, işlemsiz) | İlk |
| [#4](#b4) | MAJOR | Item yerine “öğe” (LegacyInterface sistematiği) | Yeniden |
| [#5](#b5) | MINOR | Yazım hatası kümesi | Yeniden |
| [#6](#b6) | MINOR | Diyalogda yanlış sözcükler (espri/nesne kayıpları) | Yeniden |
| [#7](#b7) | MINOR | #2 genişletmesi: sosyal yuva terimi üçüncü kez sapıyor | Yeniden |
| [#8](#b8) | MINOR | Yer tutucudan sonra boşluklu ek | Yeniden |
| [#9](#b9) | MINOR | Sözlükten sapmalar (bu dosyaya özgü istisnalar) | Yeniden |
| [#10](#b10) | STYLE | Sayıların yazıyla yazılması | Yeniden |
| [#11](#b11) | STYLE | Radial/Hotbar tutarsızlığı | Yeniden |
| [#12](#b12) | STYLE | Crimson seçim etiketinde sıfat/ad uyumsuzluğu (karar gözden geçirme) | Yeniden |

## Bulgular

## MAJOR

<a id="b4"></a>

#### #4 — Item yerine “öğe” (LegacyInterface sistematiği)

| EN | TR | Düzeltme |
|---|---|---|
| `Items` / `Highlight New Items On` / `Drop Item` / `Sort Items` / `Quest Item` / `Place an item here...` (LegacyInterface.37/116/117/121/122/65/20) | `Öğeler` / `Yeni Öğeleri Belirt Açık` / `Öğeyi Bırak` / `Öğeyi Sırala` / `Görev Öğesi` / `Öğeyi geliştirmek için...` | `Eşyalar` / `Yeni Eşyaları Vurgula: Açık` / `Eşyayı Bırak` / `Eşyaları Sırala` / `Görev Eşyası` / `Eşyayı geliştirmek için...` |
| `Mediumcore characters drop items on death.` (LegacyMenu.30) | `Orta karakterler öldüklerinde öğelerini düşürür` | `Orta karakterler öldüklerinde eşyalarını düşürür` |

**Not:** `Öğe` Türkçe'de element demektir; projenin geri kalanında eşya her yerde `eşya`dır (bu dosyada da 11 kayıt). Ayrıca `Sort Items` çoğulu tekil `Öğeyi` olmuştur. Aynı dosyada `LegacyInterface.93` (`Minecart→Maden Kamyonu`) da bu sistematiğin parçasıdır — Bkz. `QA_en-US.Items.md` #12.


## MINOR

<a id="b1"></a>

#### #1 — Düşen port yuvası

| EN | TR | Düzeltme |
|---|---|---|
| `Running on port ` | `Portta çalışıyor` | `Şu portta çalışıyor: ` |

**Not:** Kaynak sondaki boşlukla port numarasının ekleneceğini gösterir; mevcut çeviri birleştirme noktasını düşürmüştür (çok oyunculu barındırma ekranında denetlenecek — Bağlam Gerekli).

<a id="b2"></a>

#### #2 — Tutarsız yuva sözcüğü

| EN | TR | Düzeltme |
|---|---|---|
| `Equipped in social slot` | `Sosyal kısmında kuşanıldı` | `Sosyal yuvada kuşanıldı` |

**Not:** Oyun başka yerde `yuva` kullanırken (`Görünüş yuvası`) burada `kısım` yazılmış, tutarlılık bozulmuştur.

<a id="b5"></a>

#### #5 — Yazım hatası kümesi

| EN | TR | Düzeltme |
|---|---|---|
| `...buy some more healing potions.` (LegacyDialog.2) | `...iyileştirme ikisiri alsan...` | `...iyileştirme iksiri alsan...` |
| `You can create a furnace out of torches, wood, and stone.` (LegacyDialog.185) | `Meşale, odun ve taş kullanrak bir ocak işleyebilirsin.` | `Meşale, odun ve taş kullanarak bir ocak işleyebilirsin.` |
| `I wish {ArmsDealer} would stop flirting...` (LegacyDialog.70) | `Keşle {ArmsDealer}...` | `Keşke {ArmsDealer}...` |
| `Fifteen hearts...` (LegacyDialog.214) | `Onbeş kalp...` | `On beş kalp...` |
| `...just moments ago...` (LegacyDialog.393) | `...paramın bir kısımını aldın...` | `...paramın bir kısmını aldın...` |
| `...door, a chair, a table...` (LegacyDialog.192) | `...bir kapıya,bir sandalyeye...` | `...bir kapıya, bir sandalyeye...` |
| ` is/are throwing a party` (LegacyMisc.97/98) | ` parti yapıyora` | ` parti yapıyor` (iki kayıt da kesik yazılmıştır) |
| `I wonder what happens if I...` (LegacyDialog.107) | `Şöyle yaparsam ne olur merak ediyo...` | `Şöyle yaparsam ne olur merak ediyorum...` |

<a id="b6"></a>

#### #6 — Diyalogda yanlış sözcükler (espri/nesne kayıpları)

| EN | TR | Düzeltme |
|---|---|---|
| `I'd like to put a few rounds in it.` (LegacyDialog.58, Guide oyuncağına ateş etmek) | `Birkaç tur denemek isterdim.` | `Birkaç mermi sıkmak isterdim.` |
| `I see you're eyeballin' the Minishark` (LegacyDialog.66) | `Miniköpekbalığımı kestiğini görüyorum` | `Mini Köpekbalığı'ma göz diktiğini görüyorum` (eşya adı `Mini Köpekbalığı`) |
| `take some of these maggots off my hands` (LegacyDialog.357) | `elimdeki bu ıvır zıvırları almaya geldi` | `elimdeki bu kurtçukları almaya geldi` |
| `purification powder on the crimstone...` / `vile powder` (LegacyDialog.205/332) | `pislik tozunu...` | `Kötü Toz'u...` (eşya adı `Kötü Toz`dur) |
| `I'm all out of titanium white` (LegacyDialog.253) | `Titan beyazı kalmadı elimde` | `Titanyum beyazı kalmadı elimde` |
| `Which doctor am I? The Witch Doctor am I.` (LegacyDialog.261) | `Hangi doktor muyum? Efsuncu Doktor'um.` | `Hangi doktorum ben? Cadı Doktor'um.` (sözlük/NPC adı) |
| `the clothier chewing on my foot` (LegacyDialog.236) | `tuhafiyeci ayağımı kemiriyor` | `terzi ayağımı kemiriyor` (NPC adı `Terzi`) |
| `*Yarr Blarr Harrdarr*` (LegacyDialog.279) | `Yabıyosun ya şen şalak...` | Anlaşılmaz uydurma yerine ses taklidi korunmalı: `*Yarr, blarr, harrdarr*` |

<a id="b7"></a>

#### #7 — #2 genişletmesi: sosyal yuva terimi üçüncü kez sapıyor

| EN | TR | Düzeltme |
|---|---|---|
| `Not functional in social slot` (`LegacyTooltip.61`) | `Sosyal bölmede işlevsiz` | `Sosyal yuvada işlevsiz` |

**Not:** Aynı kavram dosyada `kısım` (#2), `bölme` (bu kayıt) ve doğru `yuva` biçimleriyle üç kez yazılmıştır; karar `yuva`dır.

<a id="b8"></a>

#### #8 — Yer tutucudan sonra boşluklu ek

| EN | TR | Düzeltme |
|---|---|---|
| `{Nurse}` (`LegacyDialog.112`), `{Mechanic}`/`{Nurse}` (LegacyDialog.13) | `{Nurse} 'e çıkma teklif ederdim` / `{Nurse} 'ın tartışma sesleri` | `{Nurse}'e...` / `{Nurse}'ın...` |

**Not:** Ek kesme ile bitişik yazılmalıdır; boşluk oyun içinde ad ile ek arasında açık gedik bırakır (aynı dosyada `{Truffle}'ın` biçimi doğru kullanılmıştır).

<a id="b9"></a>

#### #9 — Sözlükten sapmalar (bu dosyaya özgü istisnalar)

| EN | TR | Düzeltme |
|---|---|---|
| `The Moon Lord has awoken!` (`LegacyMisc.47`) | `Ay Lordu uyandı!` | `Ay Efendisi uyandı!` (sözlük ve tüm boss kayıtları `Ay Efendisi`) |
| `blessed with Mythril!` (`LegacyMisc.13`) | `Dünyan Mithril ile kutsandı!` | `Dünyan Mitril ile kutsandı!` (sözlük/eşya adı `Mitril`) |
| `Helmet` (`LegacyInterface.12`) | `Miğfer` | `Kask` (sözlük ve eşya adları `Kask`) |
| `Ammo` (`LegacyInterface.27`) | `Kurşun` | `Cephane` (sözlük `Ammo→Cephane`; kardeş kayıt `LegacyTooltip.34` doğrudur) |
| `Life Crystals...` bağlamında `gathering more life crystals` (`LegacyDialog.211`) | `hayat kristali toplamaya...` | `Yaşam Kristali toplamaya...` (eşya adı) |


## STYLE

<a id="b3"></a>

#### #3 — Tuş adı (bilinçli bırakma, işlemsiz)

| EN | TR | Düzeltme |
|---|---|---|
| `Backspace` | `Backspace` | Değişiklik yok (isteğe bağlı: `Geri Al (Backspace)`) |

**Not:** de (`Rücktaste`), fr (`Retour arrière`) çevirmiş olsa da TR klavyelerde `Backspace` yazdığı için bırakılması doğrudur; yalnızca tamlık için listelenmiştir.

<a id="b10"></a>

#### #10 — Sayıların yazıyla yazılması

| EN | TR | Düzeltme |
|---|---|---|
| `gather 5 fallen stars` (LegacyDialog.189) / `50 silver coins` (.195) / `3 chains` (.207) / `25 minutes` (.314) | `Beş tane...` / `Elli gümüş sikke...` / `üç adet zincirden...` / `yirmi beş dakika sonra...` | Rakam kullanılmalı: `5`, `50`, `3`, `25 dakika` |

**Not:** Projenin geri kalanında sayılar rakamla yazılır; düzyazıda yazıyla yazım hata değildir ancak tutarlılık için rakam önerilir. (Kayıt .218'deki `twenty hearts` kaynakta da yazıyla olduğu için TR karşılığı doğrudur.)

<a id="b11"></a>

#### #11 — Radial/Hotbar tutarsızlığı

| EN | TR | Düzeltme |
|---|---|---|
| `Radial Hotbar` (LegacyMenu.190) / `Radial Quickbar` (.244) | `Dairesel Çubuk` / `Radyal Hızlı Çubuk` | İkisi de `Radyal Çubuk` (veya ikisi de `Dairesel`) |
| `Hotbar Scroll Time To Radial: On/Off` (.227/.228) | `Hotbar Kaydırma Süresi Radyal: Açık` | `Kısayol Kaydırma Süresi Radyale: Açık` (dosyanın geri kalanı `Hotbar→Kısayol` kullanır) |
| `Skin` (LegacyMenu.20) | `Deri` | `Ten` (.40 `Skin Color→Ten Rengi` ve kök dosya ile uyumlu) |
| `Undershirt` (LegacyMenu.34) | `Atlet` | `İç Gömlek` (kök dosya `UI.PlayerCreateCategoryUndershirtColor→İç Gömlek`) |

<a id="b12"></a>

#### #12 — Crimson seçim etiketinde sıfat/ad uyumsuzluğu (karar gözden geçirme)

| EN | TR | Düzeltme |
|---|---|---|
| `Pick world evil` altında `Corruption` / `Crimson` (LegacyMisc.100–102) | `Yozlaşma` / `Kızıl` | Paralellik için ikisi de ad olmalı: `Yozlaşma` / `Kızıllık` |

**Not:** Karar tablosu bu çifti örnek doğru saymıştı; ancak iki kayıt aynı seçim listesinin iki ad koludur ve `Kızıl` sıfat biçimi listedeki `Yozlaşma` adıyla asimetrik durur. Sözlük sıfat kuralı (adken `Kızıllık`, sıfatken `Kızıl`) burada ad konumunu işaret eder.

## Terminoloji Kararları

| Terim | Çeviriler (grep) | Karar |
|---|---|---|
| Corruption / Crimson (sıfat) | `Yozlaşma` / `Kızıl` (LegacyMisc.101–102) | Karar: mevcut kullanım örnek niteliğinde doğrudur (ad `Kızıllık/Yozlaşma`, sıfat `Kızıl/Yoz`); korunacak (Bkz. `QA_en-US.Game.md`). |
| Goblin | `Cincüce` (tutarlı, örn. `cincüce ordusu`) | Karar: korunacak. |
| Dresser / Chest | `Şifonyer` / `Sandık` (tutarlı) | Karar: korunacak. |
| slot | `yuva` (çoğunluk) / `kısım` (#2) / `bölme` (#7) | Karar: `yuva` — #2/#7 düzeltilecek, sözlüğe `slot→yuva` işlenecek. |
| Item (bu dosyada) | `Eşya` (11 kayıt) / `Öğe` (10 kayıt, #4) | Karar: `Eşya` — `Öğe` kayıtları düzeltilecek. |
| Moon Lord / Mythril / Helmet / Ammo | `Ay Lordu/Mithril/Miğfer/Kurşun` (#9) | Karar: `Ay Efendisi/Mitril/Kask/Cephane` (sözlük). |
| Corruption / Crimson (seçim etiketi) | `Yozlaşma/Kızıl` (#12) | Karar gözden geçirilecek: ad konumuysa `Yozlaşma/Kızıllık`. |

## Notlar

- Bu dosya projenin en iyi çevrilmiş dosyasıdır; toplu boşluk yoktur, yer tutucu bütünlüğü tamdır.
- Kalan iş yoktur (#1 yalnızca oyun içi birleştirme denetimi ister); sözlüğe `slot→yuva` kaydı önerilir.
- Yeniden tarama notları: 1216 kaydın eksiksizliği ve yer tutucu bütünlüğü doğrulandı (0 uyumsuzluk). Özdeş 81 kaydın tamamı gönderme/sembol/komuttur, hata değildir. `LegacyDialog.293/.300`'deki Stilist'in tutarlı `siz` hitabı (Size... efendim, berberiniz) karakter sesi olarak bırakılabilir; cümle içi karışma değildir. Sayı farkı veren 4 kaydın tamamı #10'daki yazıyla yazımlardır.
