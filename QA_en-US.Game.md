# QA Raporu — `en-US.Game.json` (Game / Bestiary / Buff / Ölüm Dışı Oyun Metinleri)

## Özet

| Alan | Değer |
|---|---|
| EN kaynak | `İngilizce Dosyalar/Terraria.Localization.Content.en-US.Game.json` |
| TR çeviri | `TerrariaTurkce/Content/Localization/en-US.Game.json` |
| Sözlük | `Terimler.md` (kararlarda önceliklidir) |
| Kapsam | 2337 kayıt; eksik/fazla kayıt yok (0/0), `{...}` yer tutucu uyumsuzluğu yok, boş TR kayıtlarının tamamı kaynakta da boş (çevirmen hatası değil). |
| Toplam bulgu | **30** |

| Önem | Adet |
|---|---|
| CRITICAL | 2 |
| MAJOR | 13 |
| MINOR | 13 |
| STYLE | 2 |
| **Toplam** | **30** |

Not: `<Skeletron>` → `<İskeletron>` etiket farkı bilinçli yerelleştirmedir (es-ES de `<Esqueletrón>` kullanıyor; `Terimler.md` `Skeletron→İskeletron` diyor), teknik hata değildir.

## Bulgu İndeksi

| # | Önem | Başlık | Tarama |
|---|---|---|---|
| [#1](#b1) | CRITICAL | Zehir yerine “ağ” yazılması | İlk |
| [#2](#b2) | CRITICAL | Sözlük ihlali + düşman türünün yanlış çevrilmesi | İlk |
| [#3](#b3) | MAJOR | Eklenen yanlış bilgi (“evine”) | İlk |
| [#4](#b4) | MAJOR | Bozuk dilbilgisi (bağışıklık) | İlk |
| [#5](#b5) | MAJOR | Yanlış oyun terimi (“doğum noktası”) | İlk |
| [#6](#b6) | MAJOR | Sözlük ihlali (Hallow temizlenmesi) | İlk |
| [#7](#b7) | MAJOR | Sözlük tutarsızlığı (Skeletron) | İlk |
| [#8](#b8) | MAJOR | Karakter sesi kırılması (sen/siz) | İlk |
| [#9](#b9) | MAJOR | Çevrilmemiş toplu liste (EmojiName, 151 kayıt) | İlk |
| [#10](#b10) | MAJOR | Çevrilmemiş harita nesneleri | İlk |
| [#11](#b11) | MINOR | UI etiketinde yanlış sözcük (“Patron”) | İlk |
| [#12](#b12) | MINOR | Kısaltma kaybı (“Kitap No”) | İlk |
| [#13](#b13) | MINOR | Eklenen bilgi (“rastgele”) | İlk |
| [#14](#b14) | STYLE | Abartılı karşılık (“Ölümsüz”) | İlk |
| [#15](#b15) | MAJOR | Corruption yerine “yolsuzluk” | Yeniden |
| [#16](#b16) | MAJOR | Ters çevrilmiş bilgi (rüzgâr yönü) | Yeniden |
| [#17](#b17) | MAJOR | Boss→“Patron” genişletmesi (#11 aynı hata, yeni kayıtlar) | Yeniden |
| [#18](#b18) | MAJOR | LoadingTips'te NPC adları İngilizce / “Hancı” | Yeniden |
| [#19](#b19) | MAJOR | “magicks” yerine “büyücüler” (sistematik) | Yeniden |
| [#20](#b20) | MINOR | undead→“ölümsüz” kümesi | Yeniden |
| [#21](#b21) | MINOR | unsuspecting→“şüphesiz” kümesi | Yeniden |
| [#22](#b22) | MINOR | Yanlış nesne sözcükleri (sigil / filtre) | Yeniden |
| [#23](#b23) | MINOR | Yazım hatası (“arttır”) + eşya adı uyumsuzlukları | Yeniden |
| [#24](#b24) | MINOR | Düşen tümceler (Gastropod vb.) | Yeniden |
| [#25](#b25) | MINOR | Zıt/yanlış sözcükler (sıcaklık, şarj, öğe, büyülenmiş) | Yeniden |
| [#26](#b26) | MINOR | Buff açıklamalarında yanlış sözcükler | Yeniden |
| [#27](#b27) | MINOR | Lihzahrd→“Kertenkele” (kararsızlık) ve landlubber | Yeniden |
| [#28](#b28) | MINOR | Minecart terim çeşitlemesi (kamyon/vagon) | Yeniden |
| [#29](#b29) | MINOR | İngilizce kalan etiketler ve satır bölünmesi | Yeniden |
| [#30](#b30) | STYLE | Ampul ve sair küçük sürçmeler | Yeniden |

## Bulgular

## CRITICAL

<a id="b1"></a>

#### #1 — Zehir yerine “ağ” yazılması

| EN | TR | Düzeltme |
|---|---|---|
| `Weapon Imbue: Poison` | `Silah Kaplaması: Ağı` | `Silah Kaplaması: Zehir` |

**Not:** `Ağı` balık ağı demektir, zehirle ilgisi yoktur ve oyuncu yanlış eşyayı arayacağı için anlam tamamen bozulmuştur.

<a id="b2"></a>

#### #2 — Sözlük ihlali + düşman türünün yanlış çevrilmesi

| EN | TR | Düzeltme |
|---|---|---|
| `Manipulated through the hive mind of the Crimson, Creepers serve as the brain's eyes and orbit around it for defense in numbers.` | `Crimson'ın kovan zihninde manipüle edilen örümcekler, beynin gözleri olarak hizmet eder ve savunmada sayı üstünlüğü için etrafında dolanır.` | `Kızıllık'ın kovan zihniyle yönlendirilen Sürüngenler, beynin gözleri olarak görev yapar ve savunma için sayı üstünlüğüyle etrafında dolanır.` |

**Not:** `Creeper` tür adı `örümcekler` değildir ve `Crimson` sözlük karşılığı `Kızıllık` dururken İngilizce bırakılmıştır (Bkz. `QA_en-US.Town.md` — `Kızıl Sunak` kararı).


## MAJOR

<a id="b3"></a>

#### #3 — Eklenen yanlış bilgi (“evine”)

| EN | TR | Düzeltme |
|---|---|---|
| `{0} has arrived!` | `{0} evine vardı!` | `{0} geldi!` |

**Not:** Kaynakta olmayan `evine` bilgisi eklenmiştir ve bu metin konaklamayla ilgisiz gelişlerde de kullanıldığı için (diğer 6 dilde de yalnızca “geldi” vardır) yanlıştır.

<a id="b4"></a>

#### #4 — Bozuk dilbilgisi (bağışıklık)

| EN | TR | Düzeltme |
|---|---|---|
| `Immune to lava` | `Lava bağışıklık` | `Lava karşı bağışıklık` |

**Not:** İki ad yan yana getirilmiş, ek ve yönelme bağı kurulmamıştır; ayrıca `Lava` adı eşya adında `Lav` diye çevriliyken burada İngilizce kalmıştır.

<a id="b5"></a>

#### #5 — Yanlış oyun terimi (“doğum noktası”)

| EN | TR | Düzeltme |
|---|---|---|
| `You can change your spawn point by placing and using a bed.` | `Bir yatak yerleştirerek ve kullanarak doğum noktanı değiştirebilirsin.` | `Bir yatak yerleştirip kullanarak yeniden doğma noktanı değiştirebilirsin.` |
| `If you find a Magic Mirror, you can use it to teleport back to your spawn point.` (LoadingTips_Default.6) | `Bir Sihirli Ayna bulursan, doğum noktasına ışınlanmak için kullanabilirsin.` | `Bir Sihirli Ayna bulursan, yeniden doğma noktana ışınlanmak için kullanabilirsin.` |

**Not:** `Doğum noktası` doğum yeri demektir, oyundaki `yeniden doğma (respawn) noktası` kavramını karşılamaz.

<a id="b6"></a>

#### #6 — Sözlük ihlali (Hallow temizlenmesi)

| EN | TR | Düzeltme |
|---|---|---|
| `Ghouls cleansed by the Hallow possess a psychedelic saliva that renders their victims confused and distracted by visions and mirages.` | `Hallow tarafından temizlenen hortlaklar, kurbanlarının hayalleri ve seraplarıyla kafasını karıştıran ve dikkatini dağıtan bir tükürüğe sahiptir.` | `Kutsallık tarafından arındırılan hortlaklar, kurbanlarının zihinlerini hayaller ve seraplarla bulandırıp dikkatlerini dağıtan halüsinojenik bir tükürüğe sahiptir.` |

**Not:** Dosyanın geri kalanında doğru kullanılan `Kutsallık` burada `Hallow` bırakılmış ve `psychedelic` karşılığı düşmüştür.

<a id="b7"></a>

#### #7 — Sözlük tutarsızlığı (Skeletron)

| EN | TR | Düzeltme |
|---|---|---|
| `Mechanically reconstructed for reviving Cthulhu, this Skeletron has more arms than ever before, and a variety of fierce weapons.` | `Cthulhu'yu canlandırmak için mekanik olarak yeniden inşa edilen bu Skeletron, her zamankinden daha fazla kola ve çeşitli sert silahlara sahip.` | `Cthulhu'yu canlandırmak için mekanik olarak yeniden inşa edilen bu İskeletron, her zamankinden daha fazla kola ve çeşitli sert silahlara sahip.` |

**Not:** Aynı dosyadaki `SkeletronText` etiketleri `İskeletron` kullanırken burada `Skeletron` yazılmış, sözlük ve dosya içi tutarlılık bozulmuştur.

<a id="b8"></a>

#### #8 — Karakter sesi kırılması (sen/siz)

| EN | TR | Düzeltme |
|---|---|---|
| `<Skeletron> You can save 15% using code: CHIPPY` | `<İskeletron> Kod kullanarak %15 tasarruf edebilirsiniz: CHIPPY` | `<İskeletron> Kod kullanarak %15 tasarruf edebilirsin: CHIPPY` |

**Not:** Aynı konuşmadaki Taunt1/2 `sen` diliyle (`görüşürüz`, `unutma`) kurulmuşken Taunt3 `siz` diline geçmiştir (Bkz. `QA_en-US.Town.md` — dosya genelinde `sen` kararı).

<a id="b9"></a>

#### #9 — Çevrilmemiş toplu liste (EmojiName, 151 kayıt)

| EN | TR | Düzeltme |
|---|---|---|
| `heart` | `heart` | `kalp` |
| `angry` | `angry` | `kızgın` |
| `cry` | `cry` | `ağlama` |
| `beach` | `beach` | `plaj` |

**Not:** Tablo yalnızca temsilîdir; `EmojiName.*` altındaki 151 kaydın tamamı İngilizce bırakılmışken de-DE (`herz`), fr-FR (`coeur`), es-ES (`corazón`), it-IT (`cuore`), pl-PL (`serce`) tamamını çevirmiştir.

<a id="b10"></a>

#### #10 — Çevrilmemiş harita nesneleri

| EN | TR | Düzeltme |
|---|---|---|
| `Tungsten` | `Tungsten` | `Tungsten` → `Volfram` (karar tablosuna bakınız; en azından tutarlı bir TR karşılık) |
| `Larva` | `Larva` | `Larva` |

**Not:** Diğer dillerin tamamı bu iki adı yerelleştirmiştir (de `Wolfram/Larve`, fr `Tungstène/Larve`, es `Tungsteno/Larva`, ru `Вольфрам/Личинка`), TR olduğu gibi bırakmıştır.

<a id="b15"></a>

#### #15 — Corruption yerine “yolsuzluk”

| EN | TR | Düzeltme |
|---|---|---|
| `Mimics which fall to Corruption grow larger and more powerful as a result.` (`Bestiary_FlavorText.npc_BigMimicCorruption`) | `Yolsuzluğa düşen taklitçiler, sonuç olarak daha büyük ve daha güçlü hale gelirler.` | `Yozlaşma'ya düşen taklitçiler, sonuç olarak daha büyük ve daha güçlü hale gelirler.` |

**Not:** `Yolsuzluk` rüşvet/vazife suistimali demektir; biyom adı sözlükteki `Yozlaşma`dır ve aynı dosyanın geri kalanında doğru kullanılmıştır.

<a id="b16"></a>

#### #16 — Ters çevrilmiş bilgi (rüzgâr yönü)

| EN | TR | Düzeltme |
|---|---|---|
| `They roll faster with the wind than against it.` (`Bestiary_FlavorText.npc_Tumbleweed`) | `Rüzgara karşı daha hızlı yuvarlanırlar.` | `Rüzgârla birlikte, rüzgâra karşı olduklarından daha hızlı yuvarlanırlar.` |

**Not:** Karşılaştırma yönü tersine çevrilmiş, ansiklopedi kaydı yanlış bilgi vermektedir.

<a id="b17"></a>

#### #17 — Boss→“Patron” genişletmesi (#11 aynı hata, yeni kayıtlar)

| EN | TR | Düzeltme |
|---|---|---|
| `Bosses are easier to defeat with friends.` / `Slay a boss to attract a Dryad...` / `Defeat the boss in The Underworld...` (LoadingTips_Default.18/25/29) | `Patronları...` / `Bir Patron öldürerek...` / `...patronu yen.` | `Bossları...` / `Bir boss öldürerek...` / `...bossu yen.` |
| `Drops after defeating any Mech Boss` (Bestiary_ItemDropConditions.BeatAnyMechBoss / YoyosYelets) | `Herhangi bir Mekanik Patron'u yendikten sonra düşer` | `Herhangi bir Mekanik Boss'u yendikten sonra düşer` |
| `Shows recent boss kill contribution` (ChatCommandDescription.BossDamage) | `Son patron öldürme işlemindeki hasar katkısını gösterir` | `Son boss öldürme katkısını gösterir` |

**Not:** Ayrıca `npc_EmpressButterfly`'daki `sleeping tyrant` da `uyuyan bir patron` olmuştur; patron sözcüğü bu dosyada boss/tyrant her iki kavramda da işveren anlamıyla karışmaktadır (Bkz. kök dosya `QA_en-US.md` #14).

<a id="b18"></a>

#### #18 — LoadingTips'te NPC adları İngilizce / “Hancı”

| EN | TR | Düzeltme |
|---|---|---|
| `Friendly Truffles will sometimes make themselves at home...` (LoadingTips_Default.4) | `Dost canlısı Truffle'lar bazen...` | `Dost canlısı Yermantarı bazen...` (`QA_en-US.NPCs.md` #4 kararı) |
| `The Dye Trader can help you...` (.84) / `a Steampunker might move in` (.94) / `the Cyborg may have some for sale` (.95) | `Dye Trader...` / `bir Steampunker...` / `Cyborg'un...` | `Boya Tüccarı...` / `bir Steampunkçı...` / `Siborg'un...` (sözlük adlarına çekilecek) |
| `The Tavernkeep is a guest from a faraway land called Etheria.` (.85) | `Hancı, Etheria denen uzak bir diyardan gelen bir misafir.` | `Gazinocu, Etheria denen uzak bir diyardan gelen bir misafirdir.` |

**Not:** Aynı dosyada `DD2Bartender` açıklaması da `Hancı` kullanır; sözlük ve NPC adı `Gazinocu`dur (Bkz. kök dosya karar tablosu, Tavernkeep satırı).

<a id="b19"></a>

#### #19 — “magicks” yerine “büyücüler” (sistematik)

| EN | TR | Düzeltme |
|---|---|---|
| `Ancient magicks corrupted the minds of...` (`npc_DesertDjinn`) | `Antik büyücüler, ... zihinlerini bozdular` | `Kadim büyüler, ... zihinlerini bozdu` |
| `Powerful magicks can summon them...` (`npc_CultistDragonHead`) | `Güçlü büyücüler, onları... çağırabilir` | `Güçlü büyüler, onları... çağırabilir` |
| `Strengthened by ancient magicks...` (`npc_DuneSplicerHead`) | `Antik büyücüler tarafından güçlendirilen...` | `Kadim büyülerle güçlendirilen...` |

**Not:** `Magicks` (büyüler) kişi sanılmış, cansız güç yapan özneye dönüşmüştür; `ShadowFlameApparition` kaydı da aynı hatayı `Gölgealevi büyücüleri` diye taşır.


## MINOR

<a id="b11"></a>

#### #11 — UI etiketinde yanlış sözcük (“Patron”)

| EN | TR | Düzeltme |
|---|---|---|
| `Boss Enemy` | `Patron` | `Boss` |

**Not:** `Patron` işveren demektir ve filtre etiketinde belirsizdir; diğer dillerin tamamı `Boss` sözcüğünü korumuştur.

<a id="b12"></a>

#### #12 — Kısaltma kaybı (“Kitap No”)

| EN | TR | Düzeltme |
|---|---|---|
| `Bestiary ID` | `Kitap No` | `Yaratık Kitabı No` |

**Not:** Sözlük `Bestiary→Yaratık Kitabı` derken çıplak `Kitap` göndermeyi kaybettirmiştir.

<a id="b13"></a>

#### #13 — Eklenen bilgi (“rastgele”)

| EN | TR | Düzeltme |
|---|---|---|
| `Increased damage, Decreased life regen, Causes status effects` | `Artırılmış hasar, azaltılmış sağlık yenilenmesi, rastgele olumsuz bir etki` | `Artırılmış hasar, azalmış sağlık yenilenmesi, durum etkilerine yol açar` |

**Not:** Kaynakta `rastgele` (random) sözcüğü yoktur, çevirmen tarafından eklenmiştir.

<a id="b20"></a>

#### #20 — undead→“ölümsüz” kümesi

| EN | TR | Düzeltme |
|---|---|---|
| `hunt the undead` / `joined an undead mob` (`npc_TorchZombie`) | `ölümsüzleri avlamak... ölümsüz bir güruha` | `yaşayan ölüleri avlamak... yaşayan ölülerden oluşan bir güruha` |
| `mighty undead knights` (`npc_Paladin`) / `Cursed with undeath` (`CommonBestiaryFlavor.AngryBones`) / `Necromantic Sign` (`CommonBestiaryFlavor.Necromancer`) | `ölümsüz şövalyeler` / `Ölümsüzlükle lanetlenen` / `Ölümsüz İşaret` | `güçlü yaşayan ölü şövalyeler` / `Yaşayan ölü olarak lanetlenen` / `Ölüçagrı İşareti` |

**Not:** `Ölümsüz` ölümsüzlük (ölümsüz olma) demektir; durum ne yaşam ne ölümdür. Aynı kök hata kök dosyadaki `undead denizens→ölümsüz sakinleri` kaydında da vardır (Bkz. `QA_en-US.md` #17).

<a id="b21"></a>

#### #21 — unsuspecting→“şüphesiz” kümesi

| EN | TR | Düzeltme |
|---|---|---|
| `tunneling underneath unsuspecting victims` (`npc_DevourerHead`) | `şüphesiz kurbanlarının altından tünel kazarlar` | `habersiz kurbanlarının altından tünel kazarlar` |
| `wiping the dirt with the faces of unsuspecting Terrarians` (`npc_PirateDeckhand`) / `feast upon an unsuspecting victim` (`npc_WallCreeperWall`, `npc_BlackRecluseWall`) | `şüphesiz Terrarialıların yüzleriyle...` / `şüphesiz bir kurbanı...` | `habersiz Terrarialıların...` / `habersiz bir kurbanı...` |

**Not:** `Şüphesiz` (undoubtedly) ile `habersiz` (unsuspecting) karıştırılmıştır; dört kayıtta da kurbanın habersizliği kaybolur.

<a id="b22"></a>

#### #22 — Yanlış nesne sözcükleri (sigil / filtre)

| EN | TR | Düzeltme |
|---|---|---|
| `They give warning with a tattered sigil.` (`npc_GoblinScout`) | `Geldiklerini yırtık pırtık bir sancakla belli ederler.` | `Geldiklerini yırtık pırtık bir işaretle belli ederler.` |
| `Filters ({Count})` (`BestiaryInfo.Filters`) | `Süzgeç ({Count})` | `Filtre ({Count})` |

**Not:** `Sigil` (işaret/mühür) sancak değildir; `süzgeç` mutfak gerecidir, arayüz filtresi `filtre`dir.

<a id="b23"></a>

#### #23 — Yazım hatası (“arttır”) + eşya adı uyumsuzlukları

| EN | TR | Düzeltme |
|---|---|---|
| `Increased your max number of minions by 1` (BuffDescription.Summoning / Bewitched) ve WarTable, ArmorSetBonus.Tiki (toplam 4 kayıt) | `...sayısı 1 arttırıldı` / `...sayısını 1 arttırır` | `...sayısı 1 artırıldı` / `...sayısını 1 artırır` |
| `Lucky Horseshoe` (LoadingTips_Default.13) | `Şanslı Nal'ın varsa...` | `Şanslı At Nalı'n varsa...` (eşya adı: `Şanslı At Nalı`) |
| `Flameburst effectiveness` (ArmorSetBonus.ApprenticeTier3) | `Alev Patlaması verimliliğini...` | `Alevpatlağı verimliliğini...` (sözlük `Flameburst→Alevpatlağı`, eşya adı da öyledir) |

**Not:** Dosyada 68 kayıt doğru `artır-` kullanırken 4 kayıt `arttır-` yazımını taşır.

<a id="b24"></a>

#### #24 — Düşen tümceler (Gastropod vb.)

| EN | TR | Düzeltme |
|---|---|---|
| `...evolved into a levitating snail-like creature which spits powerful beams of light.` (`npc_Gastropod`) | `...salyangoz benzeri yaratıklara evrilmiştir.` (ışın tümcesi yok) | `...salyangoz benzeri, ışık hüzmeleri püskürten yaratıklara evrilmiştir.` |
| `...taking focused spelunkers by surprise, causing unwanted distress.` (`npc_GiantWormHead`) | `...mağaracıları hazırlıksız yakalar.` (sonuç tümcesi yok) | `...mağaracıları hazırlıksız yakalar ve istenmeyen bir sıkıntıya yol açar.` |
| `arachnids with many legs, many eyes, and a thirst for blood` (`biome_SpiderNest`) | `kan susamış çok ayaklı örümcekler` (gözler yok) | `kan susamış, çok ayaklı, çok gözlü örümcekler` |

<a id="b25"></a>

#### #25 — Zıt/yanlış sözcükler (sıcaklık, şarj, öğe, büyülenmiş)

| EN | TR | Düzeltme |
|---|---|---|
| `Slimes that spent too long in arctic temperatures...` (`npc_IceSlime`) | `Kutup sıcaklıklarda çok uzun süre kalan balçıklar...` | `Kutup soğuklarında çok uzun süre kalan balçıklar...` |
| `will charge at anything that moves` (`npc_SolarCorite`) | `hareket eden her şeyde şarj olur` | `hareket eden her şeye hücum eder` |
| `rewarded random items` (`npc_Angler` — `He rewards random items`) | `rastgele öğelerle ödüllendirir` | `rastgele eşyalarla ödüllendirir` |
| `Ensorcelled by the Crimson collective` (`npc_CrimsonAxe`) | `Kızıllık kolektifi tarafından kuşatılan` | `Kızıllık kolektifi tarafından büyülenen` |

**Not:** `Kuşatılan` (surrounded) ile büyülenmiş karıştırılmıştır; `öğe` (element) eşya değildir; hücum fiili pil şarjına çevrilmiştir.

<a id="b26"></a>

#### #26 — Buff açıklamalarında yanlış sözcükler

| EN | TR | Düzeltme |
|---|---|---|
| `It's fuzzy! And slimy...` (`BuffDescription.GlommerPet`) | `Bulanık! Ve sümüksü...` | `Tüylü! Ve sümüksü...` |
| `The light of the fair folk illuminates all` (`BuffDescription.FairyQueenPet`) | `Adil halkın ışığı her şeyi aydınlatır` | `Peri halkının ışığı her şeyi aydınlatır` |
| `Fresh buffs last longer` (`BuffDescription.DeadCellsPotionStation`) | `Yeni ürünler daha uzun süre dayanır` | `Yeni güçlendirmeler daha uzun sürer` |
| `The baby finch will fight for you` (`BuffDescription.BabyBird`) | `Yavru saka senin adına savaşacak` | `Yavru ispinoz senin adına savaşacak` (`saka` tek bir ispinoz türüdür, genel `finch` karşılığı değildir) |

<a id="b27"></a>

#### #27 — Lihzahrd→“Kertenkele” (kararsızlık) ve landlubber

| EN | TR | Düzeltme |
|---|---|---|
| `Kept as pets and guardians by the Lihzahrd race` (`npc_FlyingSnake`), `npc_WitchDoctor`, `constructed by the Lihzahrd clan` (`npc_Golem`) | `Kertenkele ırkı/klanı tarafından...` | `Lizahrd ırkı/klanı tarafından...` (Bkz. `QA_en-US.NPCs.md` #7; başarım açıklaması zaten `Lizahrd kabilesi` der) |
| `tear the eyes out of any greasy landlubber` (`npc_Parrot`) | `yağlı kara yağmacısının gözlerini çıkaracak` | `yüzsüz kara faresinin gözlerini çıkaracak` (Bkz. `QA_en-US.Town.md` landlubber kararı) |

<a id="b28"></a>

#### #28 — Minecart terim çeşitlemesi (kamyon/vagon)

| EN | TR | Düzeltme |
|---|---|---|
| `The Molecart will dig for you` (`BuffDescription.DiggingMoleMinecart`) | `Maden Kamyonu senin adına kazacak` | `Molen Arabası senin adına kazacak` |
| `Riding Minecarts is one of the best ways...` (LoadingTips_Default.70) | `Maden vagonlarına binmek...` | `Maden arabasına binmek...` (sözlük `Minecart→Maden Arabası`; Bkz. kök dosya #12) |

<a id="b29"></a>

#### #29 — İngilizce kalan etiketler ve satır bölünmesi

| EN | TR | Düzeltme |
|---|---|---|
| `{$ChatCommand.Party} message:` / `{$ChatCommand.Emote} message:` (ChatCommandDescription.Party / Emote) | `{$ChatCommand.Party} message:` (etiket çevrilmemiş) | `{$ChatCommand.Party} mesajı:` |
| `Stole from the rich\nGave to the needy\nMet his end when he got greedy` (`Epitaph.10`) | 4 satır: `Zenginden çaldı\nFakire verdi\nAçgözlü olunca\nSonu geldi` | 3 satırda hizalanmalı: `Zenginden çaldı\nİhtiyaç sahiplerine verdi\nAçgözlülüğünden sonunu buldu` |
| `Open Enemy Spawn Rate Slider` (CreativePowers.NPCSpawnRateSlider_*) | `Düşman Doğma Hızı Kaydırgacını Aç` | `Düşman Ortaya Çıkma Oranı Kaydırgacını Aç` (buff açıklamalarındaki `ortaya çıkma oranı` kalıbı) |


## STYLE

<a id="b14"></a>

#### #14 — Abartılı karşılık (“Ölümsüz”)

| EN | TR | Düzeltme |
|---|---|---|
| `Become invulnerable to damage!` | `Ölümsüz ol!` | `Hasara karşı dokunulmaz ol!` |

**Not:** Tanrı modu hasara dokunulmazlıktır, ölümsüzlük değildir; önerilen ifade mekaniği doğru anlatır.

<a id="b30"></a>

#### #30 — Ampul ve sair küçük sürçmeler

| EN | TR | Düzeltme |
|---|---|---|
| `these bulbs will sprout to spread its spores` (`CommonBestiaryFlavor.FungiBulb`) | `bu ampuller sporlarını... yaymak için filizlenir` | `bu yumrular sporlarını... yaymak için filizlenir` |
| `If Searched For` (`CreativePowers.TabSearch`) | `Aranıyorsa` | Sekme adı olarak `Arama` önerilir |

**Not:** `Ampul` elektrik ampulüdür; mantar yumrusu `yumru/soğan`dır.

## Terminoloji Kararları

| Terim | Çeviriler (grep) | Karar |
|---|---|---|
| Crimson | `Kızıllık` (çoğunluk) / `Crimson` (#2) / `kızıl` (sıfat, doğru) | Karar: `Kızıllık` (ad), sıfatken `Kızıl` — #2 düzeltilecek; `Terimler.md` notuyla uyumlu (Bkz. `QA_en-US.Town.md` `Kızıl Sunak`). |
| Hallow | `Kutsallık` (çoğunluk) / `Hallow` (#6) | Karar: `Kutsallık` — #6 düzeltilecek. |
| Skeletron | `İskeletron` (etiketler) / `Skeletron` (#7) | Karar: `İskeletron` — #7 düzeltilecek. |
| spawn point | `doğum noktası` (#5) | Karar: `yeniden doğma noktası` — LoadingTips 5/6 düzeltilecek. |
| Boss (etiket) | `Patron` (#11) | Karar: UI etiketlerinde `Boss` korunacak. |
| Bestiary | `Yaratık Kitabı` (çoğunluk) / `Kitap` (#12) | Karar: `Yaratık Kitabı`, kısaltılmayacak. |
| EmojiName | tamamı EN (#9) | Karar: çevrilecek (`kalp`, `kızgın` vb.). |
| Tungsten / Larva | tamamı EN (#10) | Karar: TR karşılık verilecek (`Volfram`/`Larva` önerisi sözlüğe işlenecek). |
| Corruption (biyom) | `Yozlaşma` (çoğunluk) / `Yolsuzluk` (#15) | Karar: `Yozlaşma` — #15 düzeltilecek. |
| undead / unsuspecting | `ölümsüz` / `şüphesiz` (#20, #21) | Karar: `yaşayan ölü` / `habersiz`. |
| magicks | `büyüler` olmalıyken `büyücüler` (#19) | Karar: cansız güç `büyüler` yazılacak. |
| Minecart | `Maden Arabası` (sözlük) / `Maden Kamyonu`, `Maden vagonları` (#28) | Karar: `Maden Arabası` — Bkz. kök dosya #12. |
| Boss | `Boss` kararı (#11) / `Patron` (#17: LoadingTips, DropConditions, ChatCommandDescription) | Karar: #11 uygulanacak, bu kayıtlar da çekilecek. |
| Lihzahrd | `Lizahrd` (başarım) / `Kertenkele ırkı` / `Lihzahrd` (Tapınak biyomu) (#27) | Karar: Bkz. `QA_en-US.NPCs.md` #7 özel ad politikası. |
| Slime / Corruption | `Balçık` / `Yozlaşma` (tutarlı) | Karar: mevcut kullanım doğru, korunacak. |

## Notlar

- Sayı/yüzde/yer tutucu bütünlüğü örneklemde sağlamdır (`%15`, `%66.2`, `{0}` korunmuş); `{$...}` göndermeleri çevrilmemeli.
- Ölüm mesajları bu dosyada değil, kök dosyadadır (`DeathTextGeneric`/`DeathText`); oradaki genel kalite iyidir (Bkz. `QA_en-US.md`).
- Kalan iş: #9 EmojiName toplu çevirisi (151 kayıt), #10 harita nesnesi kararı, `Terimler.md` güncellemesi (`yeniden doğma noktası`, `Volfram`).
- Yeniden tarama notları: 2337 kaydın eksiksizliği ve yer tutucu bütünlüğü doğrulandı (0 uyumsuzluk); saat/sayı farkları doğru 24 saat dönüşümleridir (`19:30`, `04:30`, `00:00`). Özdeş 151 `Bestiary_FlavorText` kaydı `{$CommonBestiaryFlavor.*}` göndermeleridir, hata değildir; `EmojiCommand` kayıtları da `EmojiName`e bağlıdır (#9 çözülünce ikisi birden düzelir). Sayı farkı veren `Space Gun costs 0 mana→sihir harcamaz` anlamca doğrudur.
