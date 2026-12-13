# QA Raporu — `en-US.json` (Kök UI / Dünya Adı Üretici / Başlıklar / Jenerik)

## Özet

| Alan | Değer |
|---|---|
| EN kaynak | `İngilizce Dosyalar/Terraria.Localization.Content.en-US.json` |
| TR çeviri | `TerrariaTurkce/Content/Localization/en-US.json` |
| Sözlük | `Terimler.md` |
| Kapsam | EN 3756 / TR 3699 kayıt; **TR'de 57 eksik kayıt var** (28 `Crossplay.*`, 28 yeni `UI.*` çevrimiçi/ekleme kaydı, 1 `SecretSeedDescription.manySpiderCaves` — bkz. #11), fazla kayıt yok, ortak kayıtlarda `{...}` yer tutucu uyumsuzluğu yok. 2412 özdeş kaydın çoğu doğrudur (komutlar `help/clear/exit`, kişi adları, `RandomWorldName_Composition` kalıpları, `DeathText '{0}.'`); ancak aşağıda belgelenen üç toplu liste + çekirdek düğmeler haksız yere İngilizce bırakılmıştır. *(Yeniden tarama: EN kaynak büyümüş, TR senkronize edilmemiş; sayı uyumsuzluklarının tamamı incelendi — `10,000→10.000`, `26.2 mil→42 kilometre`, `7:30pm→19:30` dönüşümleri doğrudur, hata değildir.)* |
| Toplam bulgu | **23** |

| Önem | Adet |
|---|---|
| CRITICAL | 2 |
| MAJOR | 9 |
| MINOR | 11 |
| STYLE | 1 |
| **Toplam** | **23** |

## Bulgu İndeksi

| # | Önem | Başlık | Tarama |
|---|---|---|---|
| [#1](#b1) | CRITICAL | Çevrilmemiş toplu liste (Dünya adı sözcükleri, ~2082 kayıt) | İlk |
| [#2](#b2) | MAJOR | Çevrilmemiş çekirdek düğme | İlk |
| [#3](#b3) | MAJOR | Çevrilmemiş toplu liste (Oyun başlığı esprileri, 75 kayıt) | İlk |
| [#4](#b4) | MAJOR | Eylem düğmesinde ad kullanımı | İlk |
| [#5](#b5) | MAJOR | Anlam kaybı + yinelenen ad (zorluk kademeleri) | İlk |
| [#6](#b6) | MAJOR | Anlaşılmaz uydurma sözcük (Favori) | İlk |
| [#7](#b7) | MINOR | Çevrilmemiş dizgide çevirmen yazım hatası | İlk |
| [#8](#b8) | MINOR | Çevrilmemiş çerçeve/tohum adları | İlk |
| [#9](#b9) | MINOR | Sözlük kayması (Usta/Bayrak/Afiş) | İlk |
| [#10](#b10) | MINOR | Belirsiz yerleşim terimi | İlk |
| [#11](#b11) | CRITICAL | EN'de var, TR'de yok: 57 eksik kayıt (yeni Crossplay / bağlantı ekranı) | Yeniden |
| [#12](#b12) | MAJOR | Yanlış araç (“maden kamyonu”) | Yeniden |
| [#13](#b13) | MAJOR | Yanlış sıfat (“gece kabusu”) | Yeniden |
| [#14](#b14) | MAJOR | Boss teriminin sistematik üç farklı karşılığı | Yeniden |
| [#15](#b15) | MAJOR | Spawn teriminin kök dosyadaki karşılıkları (#5/Game #5 genişletmesi) | Yeniden |
| [#16](#b16) | MINOR | sen/siz karışması + sözdizimi (TIN_FOIL_HATTER) | Yeniden |
| [#17](#b17) | MINOR | Yanlış sözcükler (ölümsüz / pile / sayı) | Yeniden |
| [#18](#b18) | MINOR | İngilizce kalan sunucu hile mesajları | Yeniden |
| [#19](#b19) | MINOR | Bilgi kaybı + siz kipi (bellek hatası) | Yeniden |
| [#20](#b20) | MINOR | Davul terimlerinde tutarsızlık | Yeniden |
| [#21](#b21) | MINOR | Ay evreleri adlandırma tutarsızlığı | Yeniden |
| [#22](#b22) | MINOR | #8 genişletmesi: Valkyrie ve Get Good tohumu | Yeniden |
| [#23](#b23) | STYLE | Küçük yazım/sözdizimi sürçmeleri | Yeniden |

## Bulgular

## CRITICAL

<a id="b1"></a>

#### #1 — Çevrilmemiş toplu liste (Dünya adı sözcükleri, ~2082 kayıt)

| EN | TR | Düzeltme |
|---|---|---|
| `Abandoned` | `Abandoned` | `Terk Edilmiş` |
| `Abode` | `Abode` | `Mesken` |
| `Ability` | `Ability` | `Yetenek` |
| `Abyss` | `Abyss` | `Dipsiz` |
| `Bliss` | `Bliss` (grep eğilimi) | `Mutluluk` |

**Not:** Tablo temsilîdir; `RandomWorldName_Adjective` (~720), `RandomWorldName_Location` (~490), `RandomWorldName_Noun` (~872) altındaki 2000+ kayıt İngilizce bırakılmışken de-DE (`Verlassen`), fr-FR (`solitaire`), es-ES (`Abandonado`), ru-RU (`Заброшенный`) tamamını çevirmiştir (yalnızca ~11 maden adı `Adamantit` vb. çevrilmiş).

<a id="b11"></a>

#### #11 — EN'de var, TR'de yok: 57 eksik kayıt (yeni Crossplay / bağlantı ekranı)

| EN | TR | Düzeltme |
|---|---|---|
| `Crossplay.*` (28 kayıt; örn. `InviteRemoteServerIPText`: `Hey, come play Terraria with me!\nThe server address is {0}.\nThe server port is {1}.`) | *kayıt yok* | Tamamı çevrilecek; `[c/FF77DD:{0}]` renk etiketleri ve `{0}/{1}/{2}` yer tutucuları korunacak |
| `UI.LobbyCategoryJoin`, `UI.Connect` (`Add Server`), `UI.ConnectionPassword` (`Password:`) vb. (28 kayıt) | *kayıt yok* | Tamamı çevrilecek |
| `SecretSeedDescription.manySpiderCaves`: `A brimming cup of spiders. (World has more spider caves)` | *kayıt yok* | `Ağzına kadar örümcek dolu bir kupa. (Dünyada daha fazla örümcek mağarası vardır)` |

**Not:** Bu kayıtlar önceki kapsam sayımından (3699) sonra EN kaynağa eklenmiştir; oyun bu ekranlarda İngilizceye (ya da eksik metne) düşecektir. #1'deki toplu listelerle birlikte önceliklidir.


## MAJOR

<a id="b2"></a>

#### #2 — Çevrilmemiş çekirdek düğme

| EN | TR | Düzeltme |
|---|---|---|
| `Enter` | `Enter` | `Gir` |

**Not:** de `Eingabe`, fr `Saisir`, es `Aceptar`, it `Inserisci`, pl `Wprowadź`, ru `Вход` çevirmişken TR bırakmıştır; menü tutarlılığı bozulmuştur.

<a id="b3"></a>

#### #3 — Çevrilmemiş toplu liste (Oyun başlığı esprileri, 75 kayıt)

| EN | TR | Düzeltme |
|---|---|---|
| `Terraria: Dig Peon, Dig!` | `Terraria: Dig Peon, Dig!` | `Terraria: Kaz Köylü, Kaz!` (`Terraria:` öneki korunur) |
| `Terraria: Epic Dirt` | `Terraria: Epic Dirt` | `Terraria: Destansı Toprak!` |

**Not:** Tablo temsilîdir; `GameTitle.*` 75/76 kayıt İngilizce bırakılmışken de (`Terraria: Epischer Dreck`), fr (`Terre épique`), es (`¡Cava, peón! ¡Cava!`), ru (`Копай, раб, копай!`) çevirmiştir; her yükleme ekranında görünür.

<a id="b4"></a>

#### #4 — Eylem düğmesinde ad kullanımı

| EN | TR | Düzeltme |
|---|---|---|
| `Save` | `Kayıt` | `Kaydet` |

**Not:** Düğme eylem ister; aynı ekranlardaki `Oluştur/Sil/Uygula` eylemken `Kayıt` ad olarak kalmış, tutarlılık bozulmuştur.

<a id="b5"></a>

#### #5 — Anlam kaybı + yinelenen ad (zorluk kademeleri)

| EN | TR | Düzeltme |
|---|---|---|
| `Hardcore` | `Zor` | `Zorlu` |
| `Mediumcore` | `Orta` | `Orta Derece` (karar tablosuna bakınız) |
| `Softcore` | `Klasik` | `Klasik` (korunur) |
| `Normal` | `Klasik` | `Normal` (yinelenen `Klasik` kaldırılmalı) |

**Not:** `-core` (ölüm cezası kademesi) anlamı kaybolmuş ve `Softcore` ile `Normal` birebir aynı `Klasik` adını taşıyınca oyuncular iki kipi ayırt edemez.

<a id="b6"></a>

#### #6 — Anlaşılmaz uydurma sözcük (Favori)

| EN | TR | Düzeltme |
|---|---|---|
| `Favorite` | `Gözdele` | `Favori` |
| `Unfavorite` | `Gözdeden Çıkar` | `Favorilerden Çıkar` |

**Not:** `Gözdele` düğme için uzun ve belirsiz bir uydurmadır; diğer diller `Favorit/Favori` kökenini korur.

<a id="b12"></a>

#### #12 — Yanlış araç (“maden kamyonu”)

| EN | TR | Düzeltme |
|---|---|---|
| `Defeat an enemy by running it over with a minecart.` (`Achievements.VEHICULAR_MANSLAUGHTER_Description`) | `Bir düşmanı üzerinden maden kamyonu ile geçerek öldür.` | `Bir düşmanı maden arabasıyla ezerek öldür.` |

**Not:** Sözlük `Minecart→Maden Arabası` der ve aynı dosyada `UI.EnableSuperCart` doğru kullanılırken başarım açıklamasında raylı araç kamyona çevrilmiştir.

<a id="b13"></a>

#### #13 — Yanlış sıfat (“gece kabusu”)

| EN | TR | Düzeltme |
|---|---|---|
| `Defeat the Eye of Cthulhu, an ocular menace who only appears at night.` | `Yalnızca geceleri ortaya çıkan bir gece kabusu olan Cthulhu'nun Gözü'nü bozguna uğrat.` | `Yalnızca geceleri ortaya çıkan gözle ilgili bir tehdit olan Cthulhu'nun Gözü'nü bozguna uğrat.` |

**Not:** `Ocular` (gözle ilgili) sözcüğü `gece` (night) ile karıştırılmış; başarım adı ve göz esprisi kaybolmuştur.

<a id="b14"></a>

#### #14 — Boss teriminin sistematik üç farklı karşılığı

| EN | TR | Düzeltme |
|---|---|---|
| `Defeat every boss in Terraria.` | `Terraria'daki tüm patronları bozguna uğrat.` | `Terraria'daki tüm bossları bozguna uğrat.` |
| `Obtain a boss-summoning item.` | `Bir bölüm sonu canavarı çağırma eşyası elde et.` | `Bir boss çağırma eşyası elde et.` |
| `Boss Health Bar Numbers: On` / `Boss Summoning Disabled` | `Patron Sağlık Çubuğu Numaraları: Açık` / `Patron Çağırma Devre Dışı` | `Boss Sağlık Çubuğu Numaraları: Açık` / `Boss Çağırma Devre Dışı` |

**Not:** `Patron` işveren demektir (Bkz. `QA_en-US.Game.md` #11 — UI etiketlerinde `Boss` korunacak kararı); dosya ek olarak `bölüm sonu canavarı` karşılığını da üretmiştir. Üç kullanım da aynı karara çekilmelidir.

<a id="b15"></a>

#### #15 — Spawn teriminin kök dosyadaki karşılıkları (#5/Game #5 genişletmesi)

| EN | TR | Düzeltme |
|---|---|---|
| `Spawn` (`UI.SpawnPoint`) | `Doğum Yeri` | `Yeniden Doğma` |
| `Starting spawn point in a random location` (`SecretSeedDescription.randomSpawn`) | `Başlangıç doğma noktası rastgele bir konumdadır` | `Başlangıç yeniden doğma noktası rastgele bir konumdadır` |
| `Player spawns are specific to team colors` (`SecretSeedDescription.teamBasedSpawns`) | `Oyuncu doğma noktaları takım renklerine özeldir` | `Oyuncu yeniden doğma noktaları takım renklerine özeldir` |

Not: Aynı dosyada `UI.TeamSpawnPoint` doğru şekilde `Takım Başlangıç Noktası` kullanılırken `SpawnPoint` başlığı `Doğum Yeri` kalmıştır; iki kayıt da `yeniden doğma noktası` ailesine çekilmelidir (Bkz. `QA_en-US.Game.md` #5).


## MINOR

<a id="b7"></a>

#### #7 — Çevrilmemiş dizgide çevirmen yazım hatası

| EN | TR | Düzeltme |
|---|---|---|
| `Terraria: Suspicious Looking Eyeballs` | `Terraria: Suspicous Looking Eyeballs` | `Terraria: Şüpheli Bakışlı Gözler` |

**Not:** Kayıt çevrilmediği gibi kaynakta olmayan `Suspicous` yazım hatası üretilmiş, inceleme eksikliğini kanıtlamıştır (#3 kapsamında yerelleştirilecek).

<a id="b8"></a>

#### #8 — Çevrilmemiş çerçeve/tohum adları

| EN | TR | Düzeltme |
|---|---|---|
| `Stone Gold` (MinimapFrame) | `Stone Gold` | `Taş Altın` |
| `Twig Leaf` (MinimapFrame) | `Twig Leaf` | `Dal Yaprak` |
| `Skyblock` (Seed) | `Skyblock` | `Gökada` |
| `The Constant` (Seed) | `The Constant` | `Değişmez` |

**Not:** de (`Steingold`, `Walküre`), es (`Piedra dorada`, `Valquiria`) bu adları çevirmişken TR bırakmıştır (`Remix/Normal/Xbox` adları doğru bırakılmıştır).

<a id="b9"></a>

#### #9 — Sözlük kayması (Usta/Bayrak/Afiş)

| EN | TR | Düzeltme |
|---|---|---|
| `Master` | `Usta` | Sözlük `Efendi` diyor — karar tablosuna bakınız |
| `Banners` (GameUI.BannersTitle) | `Bayraklar` | `Sancaklar` (sözlük `Banner→Sancak`) |

**Not:** Sözlükten sapılmıştır; oyun içi sancak sistemi `Sancak` kullanırken burada `Bayrak/Afiş` yazılmıştır.

<a id="b10"></a>

#### #10 — Belirsiz yerleşim terimi

| EN | TR | Düzeltme |
|---|---|---|
| `Town` (UI.EmoteCategoryTownNPCs) | `Semt` | `Kasaba` |
| `Housing` (UI.NPCHousing) | `Yerleşim` | `Konaklama` (sözlük `Housing→Konaklama`) |

**Not:** `Semt` (ilçe) yeni oyuncu için belirsizdir; sözlük kararı da gözden geçirilmelidir.

<a id="b16"></a>

#### #16 — sen/siz karışması + sözdizimi (TIN_FOIL_HATTER)

| EN | TR | Düzeltme |
|---|---|---|
| `Triumph over a martian invasion, when beings from out of this world come to scramble your brains and probe you in uncomfortable places.` | `Bu dünyanın dışından beyinlerinizi bulandırmaya ve sizi rahatsız edici şekillerde dürtmeye gelen varlıklar olan Marslı İstilası'na karşı zafer kazan.` | `Beyinlerinizi bulandırıp sizi rahatsız edici yerlerde dürtmeye gelen başka dünyalardan varlıkların yer aldığı Marslı İstilası'na karşı zafer kazan.` |

**Not:** Tanımların tamamı `sen` emir kipindeyken (`ilk ağacını kes` vb.) bu kayıt `siz` kipine (`beyinlerinizi/sizi`) geçer ve iç tümce yapısı düğümlenmiştir.

<a id="b17"></a>

#### #17 — Yanlış sözcükler (ölümsüz / pile / sayı)

| EN | TR | Düzeltme |
|---|---|---|
| `undead denizens` (`Achievements.DUNGEON_HEIST_Description`) | `ölümsüz sakinleri` | `yaşayan ölü sakinleri` |
| `{0} was turned into a battery.` (`DeathText.Electrocuted_2`) | `{0} pile döndü.` | `{0} bir pile dönüştü.` |
| `expected ({NeededWidth}, {NeededHeight})` (`AssetRejections.BadSize`) | `beklenen sayı şöyledir` | `beklenen boyut şöyledir` |

**Not:** `Ölümsüz` ölümsüzlük demektir, yaşayan ölüyü değil (Bkz. `QA_en-US.Game.md` #14); `pile` yazımı sömürge döneminden kalma battaniye kumaşını çağrıştırır, pil `pil`dir; `sayı` boyutun yerine geçmiştir. Ayrıca `Achievements.FUNKYTOWN_Description`'daki `oluştur veya hazırıyla karşılaş` tümcesi de bozuk sözdizimlidir.

<a id="b18"></a>

#### #18 — İngilizce kalan sunucu hile mesajları

| EN | TR | Düzeltme |
|---|---|---|
| `Cheating attempt detected: Projectile spam` (ve `Add tile spam`, `Remove tile spam`, `Liquid spam`, `Invalid kick-out`) | `Hile girişimi algılandı: Projectile spam` (sonrası tamamen İngilizce) | `Hile girişimi algılandı: Mermi spamı` (kalan dördü de yerelleştirilecek) |
| `Sending player data...` | `Oyuncu verilerini gönderiliyor...` | `Oyuncu verisi gönderiliyor...` |

**Not:** Mesajın ilk yarısı çevrilip ikinci yarısı bırakıldığı için kayıt yarı İngilizce görünür; ikinci kayıtta edilgen çatı ek uyumsuzdur.

<a id="b19"></a>

#### #19 — Bilgi kaybı + siz kipi (bellek hatası)

| EN | TR | Düzeltme |
|---|---|---|
| `Ran out of memory when trying to capture. Reduce the capture size or try restarting the game.` (`Error.CaptureOutOfMemory`) | `Yakalama yapılamadı. Yakalama boyutunu azaltın veya oyunu yeniden başlatın.` | `Yakalama sırasında bellek doldu. Yakalama boyutunu azalt veya oyunu yeniden başlat.` |

**Not:** Neden (`bellek dolması`) düşmüş ve dosyadaki `sen` düzenine aykırı `siz` emirleri (`azaltın/başlatın`) kullanılmıştır.

<a id="b20"></a>

#### #20 — Davul terimlerinde tutarsızlık

| EN | TR | Düzeltme |
|---|---|---|
| `Kick` (`GameUI.DrumKick`) | `Kros` | `Bas Davul` |
| `Floor Tom` / `Mid Tom` | `Floor Tom` / `Mid Tom` (bırakılmış) | `Yer Tomu` / `Orta Tom` — `High/Low Tom` zaten `Tiz Tom/Pes Tom` çevriliyken bu ikisi bırakılmıştır |

**Not:** `Kros` (cross-country) davulla ilgisizdir; kardeş kayıtların çevrilmesi bu iki kaydın da yerelleştirilmesi gerektiğini gösterir.

<a id="b21"></a>

#### #21 — Ay evreleri adlandırma tutarsızlığı

| EN | TR | Düzeltme |
|---|---|---|
| `Waning Crescent` / `Waxing Crescent` | `Eski Hilal` / `Yeni Hilal` | `Küçülen Hilal` / `Büyüyen Hilal` |
| `Waning Gibbous` / `Waxing Gibbous` | `Küçülen Şişkinay` / `Büyüyen Şişkinay` | korunur (şişkinay doğru karşılıktır) |

**Not:** Hilal çifti `Eski/Yeni`, şişkinay çifti `Küçülen/Büyüyen` kalıbındadır; ikisi aynı kalıba çekilmelidir. (Birim notu: rüzgâr/hız `mph→km/sa` dönüştürülürken `GameUI.PlayerDistance`'taki `({0} ft)` bırakılmıştır — tutarlılık kararı verilecek.)

<a id="b22"></a>

#### #22 — #8 genişletmesi: Valkyrie ve Get Good tohumu

| EN | TR | Düzeltme |
|---|---|---|
| `Valkyrie` (`UI.MinimapFrame_Valkyrie`) | `Valkyrie` | `Valkür` (#8'deki tabloya bu kayıt da eklenmelidir) |
| `Get Good Seed` (`ItemVariantCondition.GetGoodWorld`) | `Get Good Tohumu` | `İyi Ol Tohumu` (karar tablosuna bakınız) |

**Not:** Ayrıca #8 tablosundaki `Stone Gold`/`Twig Leaf` yazımları kaynakta bitişik yazılır (`StoneGold`/`TwigLeaf`); kayıtlar aynıdır, yalnızca alıntı düzeltilmelidir.


## STYLE

<a id="b23"></a>

#### #23 — Küçük yazım/sözdizimi sürçmeleri

| EN | TR | Düzeltme |
|---|---|---|
| `(World is echo coated)` / `(World is illuminant coated)` | `(Dünya yankı kaplamalıdır)` / `(Dünya aydınlatıcı kaplamalıdır)` | `(Dünya yankı kaplıdır)` / `(Dünya aydınlatıcı kaplıdır)` |
| `World has extra Floating Islands` | `Dünyada fazladan Yüzen Adalar vardır` | `Dünyada fazladan Süzülen Adalar vardır` (sözlük `Floating Island→Süzülen Ada`) |

**Not:** `kaplamalıdır` gereklilik kipi (`-malı`) taşıdığı için dünya durumu bildirimi yerine emir/öneri gibi okunur; kardeş kayıtlar `vardır/başlar` kalıbındadır.

## Terminoloji Kararları

| Terim | Çeviriler (grep) | Karar |
|---|---|---|
| RandomWorldName sözcükleri | ~2082 kayıt EN (#1) | Karar: toplu çevrilecek. |
| GameTitle esprileri | 75 kayıt EN (#3, #7) | Karar: `Terraria:` öneki korunarak çevrilecek. |
| Enter (düğme) | `Enter` (#2) | Karar: `Gir`. |
| Save (düğme) | `Kayıt` (#4) | Karar: `Kaydet`. |
| Favorite | `Gözdele` (#6) | Karar: `Favori`. |
| Hardcore/Mediumcore/Softcore/Normal | `Zor/Orta/Klasik/Klasik` (#5) | Karar: `Zorlu/Orta Derece/Klasik/Klasik` — **yeniden tarama düzeltmesi:** EN kaynakta hem `UI.Softcore` hem `UI.Normal` birebir `Classic` yazdığı ve iki kayıt da farklı ekranlarda (karakter tipi / dünya zorluğu) kullanıldığı için yinelenen `Klasik` kaynakla sadık ve korunmalıdır; düzeltilmesi gereken yalnız `Zor→Zorlu`, `Orta→Orta Derece`dir. |
| Master | `Usta` (#9, sözlük `Efendi`) | Karar: bilinçliyse sözlük `Usta` diye güncellenecek, değilse `Efendi` yapılacak. |
| Banner | `Sancak` (sistem) / `Bayrak/Afiş` (#9) | Karar: birleştirilecek — `Sancak`. |
| Town / Housing | `Semt/Yerleşim` (#10) | Karar: `Kasaba/Konaklama`; `Terimler.md` gözden geçirilecek. |
| Seed / Workshop / Loadout | `Tohum/Atölye/Dizilim` (tutarlı) | Karar: korunacak. |
| Crossplay / bağlantı kayıtları | 57 kayıt TR'de yok (#11) | Karar: toplu çevrilecek; `[c/...:{0}]` renk etiketleri korunacak. |
| Boss (bu dosya) | `Patron` / `bölüm sonu canavarı` / `Boss` (karma) (#14) | Karar: `Boss` — Bkz. `QA_en-US.Game.md` #11 kararı. |
| Spawn (bu dosya) | `Doğum Yeri/doğma noktası` (#15) | Karar: `yeniden doğma (noktası)` — Bkz. `QA_en-US.Game.md` #5. |
| Tavernkeep | `Gazinocu` (NPC adı/sözlük) / `Hancı` (`DungeonDefenders2.BartenderWarning`) | Karar: `Gazinocu` — `Hancı` kaydı düzeltilecek. |
| Dryad | `Dryad` (bu dosyada: `PURIFY_ENTIRE_WORLD`, `INTERDIMENSIONAL_RECYCLING`) | **Açık çelişki:** `QA_en-US.NPCs.md` #2 `Driyad` isterken `QA_en-US.Town.md` karar tablosu `Dryad`ın özel ad olarak kalacağını söyler — tek karar verilecek, bu dosyadaki iki kayıt ona çekilecek. |
| Lizahrd | `Lizahrd` (`Achievements.LIHZAHRDIAN_IDOL_Description`) | Karar önerisi: NPCs #7'deki `Lizahrd` çeviriyazımı zaten kullanılıyor; özel ad politikası `Lizahrd` diye kayda bağlanırsa bu kayıt doğrudur. |

## Notlar

- Tarih/saat/sayı biçiminde sorun görülmemiştir; `%` öneki Türkçede doğrudur.
- Ölüm mesajları (`DeathTextGeneric`/`DeathText`, ~150 kayıt) genel olarak başarılıdır (`nalları dikti`, `canavar maması`, `Atlantis'i keşfetti`); yalnızca `Murked→karanlıklar tarafından yok edildi` (uydurma fail) ve `DeathSource` içindeki isteğe bağlı `hem de` renklendirmesi not edilir.
- Kalan iş: #1 (~2082), #3 (75) toplu çevirileri, **#11 (57 yeni kayıt)**, #2/#4–#6 düğme düzeltmeleri, `Terimler.md` güncellemesi; `EmojiName` listesi Game dosyasındadır (Bkz. `QA_en-US.Game.md` #9).
- Yeniden taramada doğrulananlar: yer tutucu uyumsuzluğu 0; sayı farkı bildiren 4 kaydın tamamı doğru yerelleştirmedir (`10.000`, `42 kilometre`, 1st→ilk); etiket farklarının tamamı (`<oyuncu>`, `<Sunucu>`, `<Boş>`) bilinçli yerelleştirmedir. `DeathTextGeneric.Removed` kalıbı (`{1} dünyasından`) ve genel ölüm metinleri yeniden okundu, #Murked notu dışında yeni hata bulunmadı.
