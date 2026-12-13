# QA Raporu — `en-US.Items.json` (Eşyalar / İpotoraklar / Ön Ekler)

## Özet

| Alan | Değer |
|---|---|
| EN kaynak | `İngilizce Dosyalar/Terraria.Localization.Content.en-US.Items.json` |
| TR çeviri | `TerrariaTurkce/Content/Localization/en-US.Items.json` |
| Sözlük | `Terimler.md` |
| Kapsam | 9209 kayıt; eksik/fazla kayıt yok, `{...}` yer tutucu uyumsuzluğu yok. Özdeş kayıtların çoğu doğrudur (ressam imzaları, `{$CommonItemTooltip}` göndermeleri, `CombineFormat` kalıpları); `ItemName` altında kalan 60 özdeş adın çoğu özel ad niteliğindedir. |
| Toplam bulgu | **23** |

| Önem | Adet |
|---|---|
| MAJOR | 6 |
| MINOR | 16 |
| STYLE | 1 |
| **Toplam** | **23** |

## Bulgu İndeksi

| # | Önem | Başlık | Tarama |
|---|---|---|---|
| [#1](#b1) | MAJOR | Tablo resmi adında anlam kayması | İlk |
| [#2](#b2) | MAJOR | İki satırın birleştirilmesi, ikinci % kaybı | İlk |
| [#3](#b3) | MAJOR | Ön ek çakışması (iki farklı ön eke aynı ad) | İlk |
| [#4](#b4) | MAJOR | Yanlış işlev fiili (“yapar”) | İlk |
| [#5](#b5) | MINOR | Sözlük çakışması (Adept = Uzman) | İlk |
| [#6](#b6) | MINOR | Yanlış kavram (“Kanlı”) | İlk |
| [#7](#b7) | MINOR | Kaba kayıt (“Manyak”) | İlk |
| [#8](#b8) | MINOR | Sistematik tutarsızlık (Bolt → “Ok”) | İlk |
| [#9](#b9) | MINOR | Sayı biçimi ve yerelleşmemiş ad | İlk |
| [#10](#b10) | MINOR | İpucu satır sırasının ters çevrilmesi | İlk |
| [#11](#b11) | MINOR | Uydurma sözcük (“Mitsel”) | İlk |
| [#12](#b12) | MAJOR | “Maden Kamyonu” (24 eşya adı, sözlük ihlali) | Yeniden |
| [#13](#b13) | MAJOR | İşlevsel ad çakışmaları (Dye/Paint ve kardeşleri) | Yeniden |
| [#14](#b14) | MINOR | Lava/Lav yazımı (kesme işaretsiz dative) | Yeniden |
| [#15](#b15) | MINOR | İpucunda siz sızıntıları | Yeniden |
| [#16](#b16) | MINOR | Spawn terimi bu dosyada da (“doğma noktası”) | Yeniden |
| [#17](#b17) | MINOR | Sentry terimi (“bekçi”) | Yeniden |
| [#18](#b18) | MINOR | Ortak kalıpta yanlış sözcükler (Topaz / loft) | Yeniden |
| [#19](#b19) | MINOR | Magic/Enchanted ayrımının kaybı + Lantern tutarsızlığı | Yeniden |
| [#20](#b20) | MINOR | Eşya adında yanlış hayvan / yazım hatası | Yeniden |
| [#21](#b21) | MINOR | Ad kararlarının dosya içi kanıtları (Harpi / Lihzahrd) | Yeniden |
| [#22](#b22) | MINOR | Çevrilmemiş tek platform adı | Yeniden |
| [#23](#b23) | STYLE | Belirsiz ipucu tümcesi | Yeniden |

## Bulgular

## MAJOR

<a id="b1"></a>

#### #1 — Tablo resmi adında anlam kayması

| EN | TR | Düzeltme |
|---|---|---|
| `Living Gore` | `Yaşayan Cinayet` | `Yaşayan Vahşet` |

**Not:** `Gore` kan/vahşet imgeleri demektir, `cinayet` (murder) değildir; de-DE (`Lebendiges Blut`), fr-FR (`Carnage vivant`), es-ES (`Sangre viviente`) de kan/vahşet sözcüğü kullanır.

<a id="b2"></a>

#### #2 — İki satırın birleştirilmesi, ikinci % kaybı

| EN | TR | Düzeltme |
|---|---|---|
| `20% increased summon damage and melee critical strike chance\n20% increased movement speed` | `%20 artırılmış çağrı hasarı ile yakın dövüş kritik vuruş olasılığı ve hareket hızı` | `Çağrı hasarını ve yakın dövüş kritik vuruş olasılığını %20 artırır\nHareket hızını %20 artırır` |

**Not:** İki İngilizce satır tek satırda birleştirilmiş, ikinci `%20` kapsamı kaybolmuştur (kardeş kayıt `ApprenticeAltPants` doğru şekilde iki satırdır).

<a id="b3"></a>

#### #3 — Ön ek çakışması (iki farklı ön eke aynı ad)

| EN | TR | Düzeltme |
|---|---|---|
| `Sighted` | `Keskin` | `İsabetli` |
| `Sharp` | `Keskin` | `Keskin` (korunur) |

**Not:** İki farklı ön ek aynı `Keskin` adını taşıyınca menzil/yakın dövüş ayrımı oyunda ayırt edilemez.

<a id="b4"></a>

#### #4 — Yanlış işlev fiili (“yapar”)

| EN | TR | Düzeltme |
|---|---|---|
| `Places sandcastles using Sand Blocks\n{$CommonItemTooltip.PlacementStyle}` | `Kum Bloklarını kullanarak kumdan kale yapar\n{$CommonItemTooltip.PlacementStyle}` | `Kum Blokları kullanarak kumdan kale yerleştirir\n{$CommonItemTooltip.PlacementStyle}` |

**Not:** `Places X` kalıbı dosyanın her yerinde `yerleştirir` ile karşılanırken burada `yapar` yazılmış, yerleştirilebilir eşya kuralı bozulmuştur.

<a id="b12"></a>

#### #12 — “Maden Kamyonu” (24 eşya adı, sözlük ihlali)

| EN | TR | Düzeltme |
|---|---|---|
| `Minecart` / `Desert Minecart` / `Mechanical Cart` vb. (Minecart ailesi, 24 kayıt) | `Maden Kamyonu` / `Çöl Maden Kamyonu` / `Mekanik Maden Kamyonu` | `Maden Arabası` / `Çöl Maden Arabası` / `Mekanik Maden Arabası` |
| `Minecart Track` / `Minecart Upgrade Kit` | `Maden Kamyonu Rayı` / `Maden Kamyonu Yükseltme Kiti` | `Maden Arabası Rayı` / `Maden Arabası Yükseltme Kiti` |

**Not:** Sözlük `Minecart→Maden Arabası` der; kök dosya (`UI.EnableSuperCart`) ve Game güçlendirmesi (`Maden Arabası sürüyorsun`) doğru kullanırken eşya adlarının tamamı raylı arabayı kamyona çevirmiştir (Bkz. `QA_en-US.md` #12, `QA_en-US.Game.md` #28 — aynı hata üç dosyada da vardır).

<a id="b13"></a>

#### #13 — İşlevsel ad çakışmaları (Dye/Paint ve kardeşleri)

| EN | TR | Düzeltme |
|---|---|---|
| `Red Dye` / `Red Paint` (ve 15 renk çifti daha: Orange, Yellow, Lime, Green, Teal, Cyan, Sky Blue, Blue, Purple, Violet, Pink, Black, Brown, Shadow, Negative) | ikisi de `Kırmızı Boya` | Karar verilecek — örn. duvar boyası `Boya`, giysi/saç boyası `Renk Boyası` (16 çift aynı adı taşır) |
| `Gold Watch` / `Golden Clock` | ikisi de `Altın Saat` | `Altın Kol Saati` / `Altın Duvar Saati` |
| `Poison Staff` / `Venom Staff` | ikisi de `Zehir Asası` | `Zehir Asası` / `Venom Asası` (veya tersi; ayrım korunmalı) |
| `Stinger` / `Stynger` | ikisi de `Arı İğnesi` | `Stinger→Arı İğnesi`, `Stynger→İğneyeğen` (karar tablosuna bakınız; Bkz. `QA_en-US.Projectiles.md`) |

**Not:** `Dye` (kumaş/saç) ile `Paint` (duvar) farklı tarif ve kullanıma sahiptir; envanterde ayırt edilemezler. `Crimstone/Crimtane→Kızıltaş` birleşimi sözlükte bilinçli kayıtlıdır, bu kümeye dahil değildir.


## MINOR

<a id="b5"></a>

#### #5 — Sözlük çakışması (Adept = Uzman)

| EN | TR | Düzeltme |
|---|---|---|
| `Adept` | `Uzman` | `Yetkin` |

**Not:** Sözlük `Expert→Uzman` dediği için büyü ön eki zorluk kademesiyle aynı adı taşımıştır; de/fr de ikisini ayrı tutar.

<a id="b6"></a>

#### #6 — Yanlış kavram (“Kanlı”)

| EN | TR | Düzeltme |
|---|---|---|
| `Murderous` | `Kanlı` | `Gaddar` |

**Not:** `Kanlı` (Bloody) ayrı bir kavramdır, `Murderous` katil ruhlu demektir; diğer diller cinayet türevi kullanır.

<a id="b7"></a>

#### #7 — Kaba kayıt (“Manyak”)

| EN | TR | Düzeltme |
|---|---|---|
| `Manic` | `Manyak` | `Manik` |

**Not:** Diğer tüm ön ekler yansız sıfatken argo/kaba sözcük kayıt kırmıştır; `Manik` standart Türkçe terimdir.

<a id="b8"></a>

#### #8 — Sistematik tutarsızlık (Bolt → “Ok”)

| EN | TR | Düzeltme |
|---|---|---|
| `Amber Bolt` | `Kehribar Ok` | `Kehribar Cıvata` |
| `Amethyst Bolt` | `Ametist Oku` (grep ile doğrulanan eğilim) | `Ametist Cıvata` |
| `Water Bolt` | `Su Oku` (grep ile doğrulanan eğilim) | `Su Cıvatası` |

**Not:** `Ok` yay mermisidir, büyü mermisi `Cıvata` olmalıdır; dosya zaten 6/10 mücevher mermisinde `Cıvata` kullanır (`Elmas Cıvata` vb.), azınlık kayıtlar buna çekilmelidir (Bkz. `QA_en-US.Projectiles.md` #5 — aynı kural mermi adlarında da geçerlidir).

<a id="b9"></a>

#### #9 — Sayı biçimi ve yerelleşmemiş ad

| EN | TR | Düzeltme |
|---|---|---|
| `Provides 7 seconds of immunity to lava` | `Lava karşı yedi saniyelik bağışıklık sağlar` | `Lav karşısında 7 saniyelik bağışıklık sağlar` |

**Not:** Eşya adı `Lav Tılsımı` diye çevrilmişken açıklamada `Lava` kalmış ve 350+ ipucunda rakam kullanılırken burada sayı yazıyla yazılmıştır.

<a id="b10"></a>

#### #10 — İpucu satır sırasının ters çevrilmesi

| EN | TR | Düzeltme |
|---|---|---|
| `...minions by 1 / ...sentries by 1 / ...damage by 22%` (`StardustHelmet`) | `Azami yardakçı sayısını 1 artırır / Çağrı hasarını %22 artırır / Azami nöbetçi sayısını 1 artırır` | Kaynak sırası korunmalı: `Azami yardakçı sayısını 1 artırır / Azami nöbetçi sayısını 1 artırır / Çağrı hasarını %22 artırır` |

**Not:** Satır sırası kaynaktan sapmış, set bonusu okunurken karışıklığa yol açabilir.

<a id="b11"></a>

#### #11 — Uydurma sözcük (“Mitsel”)

| EN | TR | Düzeltme |
|---|---|---|
| `Mythical` | `Mitsel` | `Efsunlu` (sözlük kararına bakınız) |

**Not:** `Mitril` madeninden türetilmiş uydurma sözcük, `Mystic→Gizemli` ile de çakışır; normal mitolojik sıfat kullanılmalıdır.

<a id="b14"></a>

#### #14 — Lava/Lav yazımı (kesme işaretsiz dative)

| EN | TR | Düzeltme |
|---|---|---|
| `Provides immunity to lava` (`ItemTooltip.ObsidianSkinPotion`) | `Lava dayanıklılık sağlar` | `Lav'a karşı bağışıklık sağlar` |
| `Lavaproof Bug Net` / `Lavaproof Fishing Hook` / `Lavaproof Tackle Bag` | `Lava Dayanıklı Böcek Ağı` / `Lava Dayanıklı Olta` / `Lava Dayanıklı Takım Çantası` | `Lav Geçirmez Böcek Ağı` / `Lav Geçirmez Olta` / `Lav Geçirmez Takım Çantası` |

**Not:** Aynı kayıtta iki yazım karışır: `TerrasparkBoots` ipucu `lav üzerinde yürümeyi` derken sonraki satırda `lava 7 saniyelik dayanıklılık` yazar. Toplam 13 kayıt `Lava` kalıbını taşır (Bkz. #9 — aynı hata orada da sürmektedir).

<a id="b15"></a>

#### #15 — İpucunda siz sızıntıları

| EN | TR | Düzeltme |
|---|---|---|
| `Allows you to travel to the underworld at will` (`ItemTooltip.ShellphoneHell`) | `İstediğiniz zaman cehenneme seyahat etmeni sağlar` | `İstediğin zaman cehenneme seyahat etmeni sağlar` |
| `'Conjure masses of astral energy to chase down your foes'` (`ItemTooltip.NebulaArcanum`) | `'Düşmanlarınızı kovalamak için...'` | `'Düşmanlarını kovalamak için...'` |
| `'Not for your everyday cockatiel'` (`ItemTooltip.BirdieRattle`, `Günlük papağanınız için değil`) / `'Magically delicious! Please do not eat.'` (`LuckyClover`, `Lütfen yemeyin`) | siz kipi | sen kipi: `papağanın için değil` / `Lütfen yeme` |

**Not:** Kardeş Shellphone kayıtlarının dördü de doğru `sen` kipindedir; yalnızca Hell varyantı `İstediğiniz` + `etmeni` karışımını taşır (Bkz. `QA_en-US.Town.md` hitap kararı).

<a id="b16"></a>

#### #16 — Spawn terimi bu dosyada da (“doğma noktası”)

| EN | TR | Düzeltme |
|---|---|---|
| `Allows you to set your spawn point...` (`CommonItemTooltip.Bed`) | `...doğma noktanı ayarlamanı sağlar` | `...yeniden doğma noktanı ayarlamanı sağlar` |
| `Shellphone (Spawn)` (`ItemName.ShellphoneSpawn` ve ipucu) | `Kabuk Telefon (Doğum Yeri)` / `doğum yerine geri dönmeni sağlar` | `Kabuk Telefon (Yeniden Doğma)` / `yeniden doğma noktana geri dönmeni sağlar` |

**Not:** Bkz. `QA_en-US.Game.md` #5 ve kök dosya #15 — aynı kavram üç dosyada da `doğum` ile karşılanmaktadır.

<a id="b17"></a>

#### #17 — Sentry terimi (“bekçi”)

| EN | TR | Düzeltme |
|---|---|---|
| `Summons a sentry` (`CommonItemTooltip.Sentry`) | `Bir bekçi çağırır` | `Bir nöbetçi çağırır` |

**Not:** Sözlük `Sentry→Nöbetçi` der ve tüm kule/ipucu kayıtları `nöbetçi` kullanırken ortak kalıp `bekçi` yazılmıştır; kalıp 10 ipucunda yeniden kullanılır.

<a id="b18"></a>

#### #18 — Ortak kalıpta yanlış sözcükler (Topaz / loft)

| EN | TR | Düzeltme |
|---|---|---|
| `Topazes burst brightly` (`CommonItemTooltip.GemEffectTopaz`) | `Topazlar parlak bir şekilde patlar` | `Sarı Yakutlar parlak bir şekilde patlar` (sözlük `Topaz→Sarı Yakut`; kardeş kalıplar `Ametistler/Safirler/Zümrütler` Türkçedir) |
| `Golf balls will carry a good distance with decent vertical loft` (`CommonItemTooltip.GolfIron`) | `...makul bir dikey çatı ile iyi bir mesafeye gider` | `...makul bir dikey kalkışla iyi bir mesafeye gider` |

**Not:** `Loft` (topun yükselme açısı) `çatı` (roof) sanılmıştır.

<a id="b19"></a>

#### #19 — Magic/Enchanted ayrımının kaybı + Lantern tutarsızlığı

| EN | TR | Düzeltme |
|---|---|---|
| `Enchanted Sword` / `Enchanted Boomerang` / `Enchanted Moondial` | `Sihirli Kılıç` / `Sihirli Bumerang` / `Sihirli Ay Saati` | `Büyülü Kılıç` / `Büyülü Bumerang` / `Büyülü Ay Saati` (Bkz. `QA_en-US.Projectiles.md` #10 kararı; `Magic*` eşyaları `Sihirli` kalır) |
| `Magic Lantern` (BuffName, Game) | `Sihirli Lamba` | `Sihirli Fener` (eşya ve mermi adı `Sihirli Fener`dir) |

<a id="b20"></a>

#### #20 — Eşya adında yanlış hayvan / yazım hatası

| EN | TR | Düzeltme |
|---|---|---|
| `Summons a friendly pufferfish` (`ItemTooltip.PufferfishPet`) | `Dostane bir kirpi balığı çağırır` | `Dostane bir balon balığı çağırır` (dosyanın geri kalanı `balon balığı` kullanır; `kirpi balığı` canlı bir tür değildir) |
| `Seashell Hairpin` (`ItemName.SeashellHairpin`) | `Denizkabuğı Saç Tokası` | `Deniz Kabuğu Saç Tokası` |

<a id="b21"></a>

#### #21 — Ad kararlarının dosya içi kanıtları (Harpi / Lihzahrd)

| EN | TR | Düzeltme |
|---|---|---|
| `Harpy Wings` / `Harpy Banner` / `Harpy Statue` vb. (28 kayıt) | `Harpi Kanatları` / `Harpi Sancağı` / `Harpi Heykeli` | korunur — eşya adlandırması `Harpi` kararını zaten uygulamıştır; NPC adındaki `Harpy` kaydı da çekilmelidir (Bkz. `QA_en-US.NPCs.md` #3) |
| `Lihzahrd Platform` (`ItemName.LihzahrdPlatform`) | `Kertenkele Platform` | `Lizahrd Platform` (Bkz. `QA_en-US.Game.md` #27; başarım ve Tapınak biyom kaydı `Lizahrd/Lihzahrd` kullanır) |

<a id="b22"></a>

#### #22 — Çevrilmemiş tek platform adı

| EN | TR | Düzeltme |
|---|---|---|
| `Steampunk Platform` (`ItemName.SteampunkPlatform`) | `Steampunk Platform` | `Steampunk Platformu` |

**Not:** Diğer 50'den fazla platform eşyası sıfatı Türkçeleştirilmiştir (`Cam Platform`, `Gotik Platform` vb.); bu kayıt ham İngilizce bırakılmıştır.


## STYLE

<a id="b23"></a>

#### #23 — Belirsiz ipucu tümcesi

| EN | TR | Düzeltme |
|---|---|---|
| `Three round burst\nOnly the first shot consumes ammo` (`ItemTooltip.ClockworkAssaultRifle`) | `Üçlü atış yapar\nTek kurşun harcar` | `Üçlü atış yapar\nYalnızca ilk atış cephane harcar` |

**Not:** `Tek kurşun harcar` toplam tek kurşun tüketimi gibi okunur; kaynak yalnızca ilk atışın cephane harcadığını söyler.

## Terminoloji Kararları

| Terim | Çeviriler (grep) | Karar |
|---|---|---|
| Bar (külçe) | `Külçe` (tutarlı 20+ kayıt) / sözlük `Kalıp` | Karar: `Külçe` doğrudur, sözlük düzeltilecek (`Bar külçe→Külçe`, mobilya `Bar→Bar`); hiçbir `Külçe` kaydı `Kalıp` yapılmayacak. |
| Bolt (büyü mermisi) | `Cıvata` (çoğunluk) / `Ok` (#8 azınlık) | Karar: `Cıvata` — azınlık kayıtlar düzeltilecek. |
| Sighted / Sharp | ikisi de `Keskin` (#3) | Karar: `Sighted→İsabetli`, `Sharp→Keskin`. |
| Adept | `Uzman` (#5, `Expert` ile çakışır) | Karar: `Yetkin`. |
| Murderous | `Kanlı` (#6) | Karar: `Gaddar`. |
| Mana / Minion / Mount | `Sihir` / `Yardakçı` / `Binek` (tutarlı) | Karar: korunacak. |
| Madenler / Ahşaplar | `Klorofit/Adamantit/Mitril/Orikalkum` / `Abanoz/Akahşap/Gölgeahşap` (tutarlı) | Karar: korunacak. |
| Minecart | `Maden Kamyonu` (24 kayıt, #12) / sözlük `Maden Arabası` | Karar: `Maden Arabası` — toplu düzeltilecek. |
| Dye / Paint | ikisi de `Boya` (16 çift, #13) | Karar: ayrım sözlükte verilecek. |
| Sentry | `Nöbetçi` (çoğunluk) / `bekçi` (ortak kalıp, #17) | Karar: `Nöbetçi` — kalıp düzeltilecek. |
| Magic / Enchanted | ikisi de `Sihirli` (#19) | Karar: `Magic→Sihirli`, `Enchanted→Büyülü` (Bkz. Projectiles #10). |
| Topaz | `Sarı Yakut` (sözlük/eşya) / `Topazlar` (ortak kalıp, #18) | Karar: `Sarı Yakut` — kalıp düzeltilecek. |
| Harpy | `Harpi` (eşyalar, #21) / `Harpy` (NPC adı) | Karar: `Harpi` — Bkz. `QA_en-US.NPCs.md` #3. |

## Notlar

- Sayı/yüzde bütünlüğü örneklemde sağlamdır (SDMG %66, Mısır Şekeri %33 vb. korunmuş); `{$...}` göndermeleri çevrilmemeli.
- Çağırma/yerleştirme/ateşleme fiilleri tutarlıdır (#4 tek istisnadır).
- Kalan iş: #8 `Bolt→Cıvata` toplu geçişi, `Terimler.md` güncellemesi (`Bar→Külçe` düzeltmesi, `Yetkin/Gaddar/Manik/İsabetli/Efsunlu` kayıtları).
- Yeniden tarama notları: 9209 kaydın eksiksizliği ve yer tutucu bütünlüğü doğrulandı (0 uyumsuzluk). Özdeş 1102 ipucunun 1100'ü yalnızca `{$...}` göndermelerinden oluşur (hata değildir); kalan ikisi alıntı şiir satırıdır (`LongRainbowTrailWings` içindeki `'The more you know'`, `GolfPainting4` Fransızca alıntısı). `Mana` sözcüğü bu dosyada hiç İngilizce kalmamıştır (`Sihir` tutarlıdır). Satır sayısı farkı bildiren 5 kayıttan taş aileleri (CelestialStone/SunStone/MoonStone/CelestialShell) yalnızca yeniden akıtılmıştır (3→2 satır); anlam kaybı taşıyan tek kayıt #2'deki `SquireAltPants`tır. Sayı farkı veren `CogWall` posteri (`200%→iki katına çıktı`) duvar yazısı esprisi olarak bırakılabilir.
