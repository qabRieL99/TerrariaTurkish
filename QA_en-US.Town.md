# QA Raporu — `en-US.Town.json` (Kasaba NPC Diyalogları)

## Özet

| Alan | Değer |
|---|---|
| EN kaynak | `İngilizce Dosyalar/Terraria.Localization.Content.en-US.Town.json` |
| TR çeviri | `TerrariaTurkce/Content/Localization/en-US.Town.json` |
| Sözlük | `Terimler.md` |
| Kapsam | 2052 kayıt; eksik/fazla kayıt yok, `{...}` yer tutucu uyumsuzluğu yok. 1043 özdeş (EN==TR) kaydın tamamı özel adlardır (NPC/evcil hayvan adları: `Alfred`, `Molly`…) ve doğru şekilde bırakılmıştır; balçık cıvıltıları (`Burble bubble?` vb.) da bilinçli bırakılmış seslerdir. |
| Toplam bulgu | **24** |

| Önem | Adet |
|---|---|
| CRITICAL | 5 |
| MAJOR | 7 |
| MINOR | 9 |
| STYLE | 3 |
| **Toplam** | **24** |

## Bulgu İndeksi

| # | Önem | Başlık | Tarama |
|---|---|---|---|
| [#1](#b1) | CRITICAL | Yanlış dost sözcük (“kazılar”) | İlk |
| [#2](#b2) | CRITICAL | Deyimin gerçek anlamla çevrilmesi | İlk |
| [#3](#b3) | CRITICAL | Yanlış nesne (“saç tokası”) | İlk |
| [#4](#b4) | CRITICAL | Espri ve anlam kaybı (“clubbing” → “temizlik”) | İlk |
| [#5](#b5) | CRITICAL | Yanlış sözcük (“cümbüş”) | İlk |
| [#6](#b6) | MAJOR | Kelime oyununun yanlış okunması (“wind”) | İlk |
| [#7](#b7) | MAJOR | Cümle içi sen/siz karışması | İlk |
| [#8](#b8) | MAJOR | Uyarı kipinin geçmiş zamana çevrilmesi | İlk |
| [#9](#b9) | MAJOR | Yazım hatası (“san”) | İlk |
| [#10](#b10) | MAJOR | Korsan sesinin düzleşmesi + yanlış terim | İlk |
| [#11](#b11) | MINOR | Dünya nesnesi adı (küçük harf + sözlük) | İlk |
| [#12](#b12) | STYLE | Katı liste anlatımı (Dünya durumu) | İlk |
| [#13](#b13) | MAJOR | “subjects” üç farklı yanlış karşılık (Denek/Konu/Kul) | Yeniden |
| [#14](#b14) | MAJOR | Yanlış nesne/kavram kümesi | Yeniden |
| [#15](#b15) | MINOR | Housing metninde “osuruk böceği” | Yeniden |
| [#16](#b16) | MINOR | Hellforge art arda iki kayıtta çelişkili | Yeniden |
| [#17](#b17) | MINOR | Golf terimlerinde anlam kayıpları | Yeniden |
| [#18](#b18) | MINOR | Deyim/yapı yanlışları (place, hair, magicks) | Yeniden |
| [#19](#b19) | MINOR | Yazım hatası kümesi | Yeniden |
| [#20](#b20) | MINOR | Yer tutucudan sonra boşluklu ek (bu dosyada da) | Yeniden |
| [#21](#b21) | MINOR | Söz dizimi/özne hataları | Yeniden |
| [#22](#b22) | MINOR | landlubber ek kayıtları (#10 genişletmesi) | Yeniden |
| [#23](#b23) | STYLE | Küçük sürçmeler ve hitap sızıntıları | Yeniden |
| [#24](#b24) | STYLE | Atlanan espri düzeltmeleri | Yeniden |

## Bulgular

## CRITICAL

<a id="b1"></a>

#### #1 — Yanlış dost sözcük (“kazılar”)

| EN | TR | Düzeltme |
|---|---|---|
| `These digs are great - loving the personal space.` | `Bu kazılar harika - kişisel alanı seviyorum.` | `Bu ev harika - kişisel alanı seviyorum.` |

**Not:** `Digs` burada konaklama (ev) demektir, kazı değil; Hemşire evini överken çeviri kazıdan söz eder olmuştur.

<a id="b2"></a>

#### #2 — Deyimin gerçek anlamla çevrilmesi

| EN | TR | Düzeltme |
|---|---|---|
| `{NPCName} rubs me the wrong way. Maybe it's the weird clothing?` | `{NPCName} beni yanlış yönlendiriyor. Belki tuhaf kıyafetleridir?` | `{NPCName} sinirime dokunuyor. Belki tuhaf kıyafetlerindendir?` |

**Not:** `Rub someone the wrong way` (sinirine dokunmak) deyimi `yanlış yönlendirmek` diye gerçek anlamıyla çevrilmiş, ruh hali cümlesi ters yöne gitmiştir.

<a id="b3"></a>

#### #3 — Yanlış nesne (“saç tokası”)

| EN | TR | Düzeltme |
|---|---|---|
| `I kinda want to go out there and collect heads of hair for wigs, but I kinda don't want to GO OUT THERE!` | `Oraya gidip peruk için saç tokası toplamak istiyorum gibi de, ama oraya gitmek de istemiyorum gibi!` | `Şu peruklar için dışarı çıkıp tutam tutam saç toplamak istiyorum gibi de, ama DIŞARI ÇIKMAK istemiyorum gibi!` |

**Not:** `Heads of hair` (perukluk saç/tutam) `saç tokası` (toka) ile karıştırılmış, nesne tamamen değişmiştir.

<a id="b4"></a>

#### #4 — Espri ve anlam kaybı (“clubbing” → “temizlik”)

| EN | TR | Düzeltme |
|---|---|---|
| `When I offer you to go clubbing, I don't mean downtown. I mean like, with a five iron?` | `Eline sopayı al dediğimde, sana temizlik yapmanı söylemiyorum. Demeye çalıştığım, sopayı eline al da iki el atalım.` | `Seni kulübe götürmeyi teklif ettiğimde gece kulübünden söz etmiyorum. Golf sopasıyla, hani şu beş numaralı demirle oynamaktan söz ediyorum?` |

**Not:** `Clubbing` (gece kulübü) esprisi `temizlik` diye uydurulmuş, kaynakta olmayan bir anlam eklenmiştir.

<a id="b5"></a>

#### #5 — Yanlış sözcük (“cümbüş”)

| EN | TR | Düzeltme |
|---|---|---|
| `Oops! I better hold on to my tiara, it's rather blustery out today!` | `Ups! Tacıma sarılsam iyi olur, bugün bayağı bir cümbüş burası!` | `Ups! Tacıma sarılsam iyi olur, bugün dışarısı bayağı rüzgarlı!` |

**Not:** `Blustery` (rüzgarlı) `cümbüş` (eğlence) ile karıştırılmış, hava durumu cümlesi anlamsızlaşmıştır.


## MAJOR

<a id="b6"></a>

#### #6 — Kelime oyununun yanlış okunması (“wind”)

| EN | TR | Düzeltme |
|---|---|---|
| `Keep your talismans close... if you wind some, you lose some.` | `Tılsımlarını yakında tut... eğer biraz dolaşırsan, biraz kaybedersin.` | `Tılsımlarına sahip çık... rüzgâra kaptırırsan kaybedersin.` |

**Not:** `Wind` (sarmak) eylemi `dolaşmak` sanılmış; öneri rüzgâr anlamını nötr biçimde korur.

<a id="b7"></a>

#### #7 — Cümle içi sen/siz karışması

| EN | TR | Düzeltme |
|---|---|---|
| `...Perhaps you could even use them any time you wish!` | `...Belki de onları dilediğiniz zaman kullanabilirsin!` | `...Belki de onları dilediğin zaman kullanabilirsin!` |

**Not:** Aynı cümlede `dilediğiniz` (siz) ile `kullanabilirsin` (sen) karışmıştır; Barmen'in geri kalanı `sen` dilindedir.

<a id="b8"></a>

#### #8 — Uyarı kipinin geçmiş zamana çevrilmesi

| EN | TR | Düzeltme |
|---|---|---|
| `Graveyards are spooky and very dangerous. I'd watch your step, kid.` | `Mezarlıklar ürkütücü ve çok tehlikelidir. Adımına dikkat ederdim evlat.` | `Mezarlıklar ürkütücü ve çok tehlikelidir. Adımına dikkat et evlat.` |

**Not:** `I'd watch` (uyarı/öneri) geçmiş zaman kipi `ederdim` ile karşılanmış, uyarı anlamı kaybolmuştur.

<a id="b9"></a>

#### #9 — Yazım hatası (“san”)

| EN | TR | Düzeltme |
|---|---|---|
| `You want boomerang bombs? Throw some out in that gust, they'll come back to you alright!` | `Bumerang bombaları ister misin? Onları bu rüzgara at, san geri döneceklerdir!` | `Bumerang bombası mı istiyorsun? Şu rüzgâra doğru at, sana geri dönecekler!` |

**Not:** `Sana` sözcüğü `san` yazılmış ve `döneceklerdir` resmiyeti konuşma sesini bozmuştur.

<a id="b10"></a>

#### #10 — Korsan sesinin düzleşmesi + yanlış terim

| EN | TR | Düzeltme |
|---|---|---|
| `Hardee harr... the sea be a pirate's graveyard! Ye landlubbers waste ye time!` | `Deniz bir korsan mezarlığıdır! Siz kara avcıları zamanınızı boşa harcıyorsunuz!` | `Harr harr... deniz bir korsanın mezarlığıdır be! Siz kara fareleri vaktinizi boşa harcıyorsunuz!` |

**Not:** `Landlubber` (denize çıkmayan kişi) `kara avcısı` değildir ve gerekçesiz `siz` dili dosyanın `sen` baskın düzenini bozmaktadır.

<a id="b13"></a>

#### #13 — “subjects” üç farklı yanlış karşılık (Denek/Konu/Kul)

| EN | TR | Düzeltme |
|---|---|---|
| `I am so fabulously grateful for my subjects!` (PrincessChatter.Chatter_6) | `Deneklerim için inanılmaz derecede minnettarım!` | `Tebaama inanılmaz derecede minnettarım!` |
| `It brings me joy residing by my subjects.` (TownNPCMood_Princess.DislikeCrowded) | `Konularımın yanında yaşamak bana keyif veriyor.` | `Tebaamın yanında yaşamak bana keyif veriyor.` |
| `All matters are well at hand, my loyal subject!` (TownNPCMood_Princess.Content) | `Bütün meseleler el altında, sadık kulum!` | `Bütün meseleler yolunda, sadık uyruğum!` |
| `has her subjects searching for a way...` (TownNPCMood_BestiaryGirl.LikeNPC_Princess) | `{NPCName} deneklerine... yol aratıyor!` | `{NPCName} tebaasına... yol aratıyor!` |

**Not:** `Denek` deney öznesi, `konu` başlık, `kul` köle demektir; hiçbiri hükümdarın uyruğunu karşılamaz ve aynı kavram dört kayıtta üç ayrı yanlış sözcüğe dağılmıştır.

<a id="b14"></a>

#### #14 — Yanlış nesne/kavram kümesi

| EN | TR | Düzeltme |
|---|---|---|
| `wired a cake with bulbs instead of candles` (MechanicSpecialText.Party) | `mum yerine ampullü soğan yapsam...` | `mum yerine ampullerle donatsam...` (`Bulb` ampuldür; soğan değildir) |
| `use a putter!` (GolferChatter.Chatter_13) | `bir yerleştirici kullan!` | `bir putter kullan!` (golf sopası türüdür; `yerleştirici` yerleştirme aleti demektir) |
| `Singed bones would be bad for my complexion!` (SkeletonMerchantSpecialText.Storm1) | `Nemli kemikler ten rengime zarar verir!` | `Kavrulmuş kemikler tenime zarar verir!` (`Nemli` zıt anlam taşır) |
| `Let's see if you measure up.` (BartenderChatter.Chatter_2) | `Bakalım isme layık mısın?` | `Bakalım hakkını verecek misin?` |
| `picked up your banner` (NurseSpecialText.DeathCountMedium) / `the banner hanging in their house` (GuideHelpText.Help_1065) | `pankartını hangisi aldı` / `evlerindeki bayrağın üzerine...` | `sancağını hangisi aldı` / `evlerindeki sancağın üzerine...` (`Banner→Sancak` kararı; pankart tabela, bayrak ulusal bayraktır) |


## MINOR

<a id="b11"></a>

#### #11 — Dünya nesnesi adı (küçük harf + sözlük)

| EN | TR | Düzeltme |
|---|---|---|
| `If you combine lenses at a crimson altar, you might be able to find a way to summon a powerful monster. You will want to wait until night before using it, though.` | `Mercekleri bir kızıl sunakta birleştirirsen, güçlü bir canavarı çağırmanın bir yolunu bulabilirsin. Yine de kullanmadan önce geceye kadar beklemen gerekecek.` | `Mercekleri bir Kızıl Sunak'ta birleştirirsen, güçlü bir canavarı çağırmanın bir yolunu bulabilirsin. Yine de onu kullanmadan önce geceyi beklemen gerekecek.` |

**Not:** Dünya nesnesi özel ad ister ve sözlük sıfat kuralı gereği `Kızıl Sunak` yazılmalıdır (Bkz. `QA_en-US.Game.md` #2).

<a id="b15"></a>

#### #15 — Housing metninde “osuruk böceği”

| EN | TR | Düzeltme |
|---|---|---|
| `This room is infested by a stinkbug!` (TownNPCHousingFailureReasons.RoomHasAStinkbug ve EchoStinkbug) | `Bu odada bir osuruk böceği istilası var!` | `Bu odada bir kokarca böceği (süne) istilası var!` |

**Not:** Yaratık adı `Süne` olarak çevriliyken konut uyarısı kaba bir uydurma kullanır; iki kayıt da düzeltilmelidir.

<a id="b16"></a>

#### #16 — Hellforge art arda iki kayıtta çelişkili

| EN | TR | Düzeltme |
|---|---|---|
| `Look for a Hellforge in the Underworld...` (Help_1145) | `Cehennemde bir Cehennem Fırını ara...` (doğru) | korunur |
| `Try combining a Hellforge with some adamantite ore.` (Help_1147) / titanyum (.1148) | `Bir Cehennemtaşı'nı biraz adamantit cevheri ile birleştirmeyi dene.` | `Bir Cehennem Fırını'nı biraz adamantit cevheriyle birleştirmeyi dene.` |

**Not:** İstasyon adı ikinci ve üçüncü kayıtta istasyonun ham maddesi (hellstone) ile karıştırılmıştır.

<a id="b17"></a>

#### #17 — Golf terimlerinde anlam kayıpları

| EN | TR | Düzeltme |
|---|---|---|
| `your wedge is your dreamcatcher` (GolferChatter.Chatter_5) | `kama tipi bir sopa kullan` (rüya yakalayıcı esprisi ve gerekçe yok) | `kum kabusun ise, kama sopan rüya yakalayıcındır` |
| `an early hole catches the birdie` (GolferChatter.Chatter_3) | `erken bir delik kuşları yakalar` | `erken bir delik birdie yakalar` (`birdie` golf terimidir) |
| `makes the entire course rough` (GolferSpecialText.Graveyard2) | `tüm parkuru sertleştirir` | `tüm sahayı zorlaştırır` |
| `you are a wedge above the rest` (GolferQuestsChatterJourneyman.1) | `diğerlerinin üzerinde bir sopasın` | `diğerlerinden bir kama (sopası) öndesin` |

<a id="b18"></a>

#### #18 — Deyim/yapı yanlışları (place, hair, magicks)

| EN | TR | Düzeltme |
|---|---|---|
| `I'm not sure how to place it` (WizardSpecialText.LuckIsGood2) | `Nasıl yerleştireceğimi bilmiyorum` | `Nasıl tarif edeceğimi bilmiyorum` |
| `male goblins cannot grow real hair` (TownNPCMood_GoblinTinkerer.HateNPC) | `erkek cincüceler gerçek sakal büyütemezmiş` | `erkek cincüceler gerçek saç uzatamazmış` |
| `The magicks of {BiomeName} are of oppression` (TownNPCMood_WitchDoctor.DislikeBiome) | `{BiomeName} sihirbazları baskı altındadır` | `{BiomeName}'ün büyüsü baskıcıdır` (Bkz. `QA_en-US.Game.md` #19 — aynı hata bu dosyada da vardır) |
| `cranking out a spyglass` (TownNPCMood_Clothier.FarFromHome) | `Bir dürbün açıp evimi aramak...` | `Bir dürbün yapıp evimi aramak... sıkıcı bir işlemdir.` |

<a id="b19"></a>

#### #19 — Yazım hatası kümesi

| EN | TR | Düzeltme |
|---|---|---|
| `a party girl will surely move in` (Help_1111) | `...kesinlike taşınacaktır` | `...kesinlikle taşınacaktır` |
| `Lightning is no joke` (GuideSpecialText.Storm2) | `Yıldırım şakaya alıncak bir şey değil` | `Yıldırım şakaya alınacak bir şey değil` |
| `some good steam engines` (TownNPCMood_Steampunker.LoveSpace) | `birkaç iyi buhar makinelesi` | `birkaç iyi buhar makinesi` |
| `Just because your house blows down...` (TaxCollectorSpecialText.Windy1) | `Sırf evininin yıkılması...` | `Sırf evinin yıkılması...` |
| `Do you have some coin?` (TravellingMerchantSpecialText.Rain1) | `Biraz sikken var mı?` | `Paran var mı?` (`sikken` yazımı bozuktur) |
| `(Caught in Surface Hallow)` (Quest_Pixiefish) | `(Yüzey Kutsallık'ınde bulunur)` | `(Yüzey Kutsallık'ında bulunur)` |
| `when you're THAT close` (GolferChatter.Chatter_13) | `...olduğununda topları uçurma` | `...olduğunda topları uçurma` |

<a id="b20"></a>

#### #20 — Yer tutucudan sonra boşluklu ek (bu dosyada da)

| EN | TR | Düzeltme |
|---|---|---|
| `{NPCName} brings ye best bottle o' rum` (TownNPCMood_Pirate.LikeNPC) | `{NPCName} 'in bana en iyi rom şişesini getirmesini seviyorum` | `{NPCName}'in bana...` |
| `I love how unique... {NPCName} truly is` (TownNPCMood_Steampunker.LoveNPC) | `{NPCName} 'in ne kadar benzersiz... olduğunu seviyorum` | `{NPCName}'in ne kadar...` |

**Not:** Bkz. `QA_en-US.Legacy.md` #8 — aynı yazım hatası iki dosyada da vardır.

<a id="b21"></a>

#### #21 — Söz dizimi/özne hataları

| EN | TR | Düzeltme |
|---|---|---|
| `Eternia Crystal will release some of this mana` (BartenderHelpText.Help_8) | `...bu sihrin bir kısmını serbest bırakılır` | `...bu sihrin bir kısmını serbest bırakır` |
| `I don't like doin' my deals here` (TownNPCMood_ArmsDealer.DislikeCrowded) | `...burada anlaşmalarımı yapmaktan hoşlanmıyorlar` | `...burada anlaşmalarımı yapmaktan hoşlanmıyorum` (özne değişmiştir) |
| `why my predecessor spontaneously burst into flames` (GuideChatter.Chatter_2) | `...benden öncekini neden bir anda alev topuna dönüştü` | `...benden öncekinin neden bir anda alev aldığını merak ediyorum` |

<a id="b22"></a>

#### #22 — landlubber ek kayıtları (#10 genişletmesi)

| EN | TR | Düzeltme |
|---|---|---|
| `Avast! Too many landlubbers on me ship...` (TownNPCMood_Pirate.DislikeCrowded) | `Gemimde çok fazla tecrübesiz denizci...` | `Gemimde çok fazla kara faresi...` |
| `me takes {NPCName} under me wing, landlubber` (TownNPCMood_Pirate.LoveNPC) | `{NPCName}'i kanadımın altına alıyorum, tecrübesiz denizci` | `{NPCName}'i kanadımın altına alıyorum, kara faresi` |

**Not:** Karar tablosundaki `kara faresi` hükmü bu iki kayda da uygulanmalıdır.


## STYLE

<a id="b12"></a>

#### #12 — Katı liste anlatımı (Dünya durumu)

| EN | TR | Düzeltme |
|---|---|---|
| `{0} is {1}% hallow, {2}% corrupt, and {3}% crimson.` | `{0} dünyası, %{1} kutsallık, %{2} yozlaşma ve %{3} kızıllık içeriyor.` | `{0} dünyası: %{1} Kutsal, %{2} Yoz ve %{3} Kızıl.` |

**Not:** Sözlük notu gereği sıfat konumunda `Kutsal/Yoz/Kızıl` kullanılmalı; `%` konumu Türkçede doğrudur, yalnızca liste serttir (`WorldStatusHallow/Corrupt/Crimson` kardeş kayıtlar da aynı karara tabidir).

<a id="b23"></a>

#### #23 — Küçük sürçmeler ve hitap sızıntıları

| EN | TR | Düzeltme |
|---|---|---|
| `I love having so mush room to myself` (TownNPCMood_Truffle.LoveSpace) | `Kendime bu kadar çok yer mantarlamayı seviyorum` | `Kendime bu kadar çok alanım olmasını seviyorum` |
| `Oh, are you all wet?` (PartyGirlSpecialText.Rain2, tekil oyuncuya) | `Oh, hepiniz ıslandınız mı?` | `Islandın mı?` |
| `you cannot always judge a person by their... origins` (TownNPCMood_DD2Bartender.LikeNPC) | `...yargılayamayacağınızı gösteriyor` | `...yargılayamayacağınızı` yerine `...yargılayamayacağını gösteriyor` |
| `Begone!` (TownNPCMood_TaxCollector.FarFromHome) | `Kaçıl!` | `Defol!` |

<a id="b24"></a>

#### #24 — Atlanan espri düzeltmeleri

| EN | TR | Düzeltme |
|---|---|---|
| `there's not mushroom` (TruffleSpecialText.Party) | `ama mantar yok` | Kelime oyunu (room/mushroom) korunmalı: `ama yer yok... pardon, mantar yok` |
| `where I'm from, a Blood Moon is actually just an excuse to get some fresh air` doğru iken kardeş kayıt `CyborgSpecialText.Party` | `Bu parti çılgın olacak, hatta belki cıvata!` (yarım tümce) | `Bu parti çılgın olacak, belki cıvatalı bile!` |

## Terminoloji Kararları

| Terim | Çeviriler (grep) | Karar |
|---|---|---|
| Hitap (sen/siz) | ezici çoğunluk `sen` / #7, #10 `siz` sızıntısı | Karar: tüm NPC diyaloglarında `sen` — #7 ve #10 düzeltilecek. |
| digs (konaklama) | `kazılar` (#1) | Karar: `ev/mekân`, asla `kazı` değil. |
| landlubber | `kara avcıları` (#10) | Karar: `kara faresi` (denizci kayıt). |
| blustery | `cümbüş` (#5) | Karar: `rüzgarlı`. |
| heads of hair | `saç tokası` (#3) | Karar: `tutam saç`. |
| Crimson Altar | `kızıl sunak` (#11) | Karar: `Kızıl Sunak`. |
| Dryad (ad) | `Dryad` (bırakılmış) | Karar: özel ad olarak `Dryad` kalır (Bkz. `QA_en-US.NPCs.md`); sözlükte kayıt açılmayacak. |
| subjects (Princess) | `Denek/Konu/Kul` (#13) | Karar: `Tebaam/Uyruğum` — dört kayıt düzeltilecek. |
| Banner (bu dosya) | `Pankart/Bayrak` (#14) / `Sancak` (Help_1131) | Karar: `Sancak` — #14 kayıtları düzeltilecek. |
| Stinkbug | `Süne` (NPC adı) / `osuruk böceği` (#15) | Karar: `Süne` — konut uyarıları düzeltilecek. |
| Hellforge | `Cehennem Fırını` (.1145) / `Cehennemtaşı` (.1147/.1148, #16) | Karar: `Cehennem Fırını`. |

## Notlar

- Sayı/yüzde ve `{NPCName}` göndermeleri sağlamdır; `%` öneki Türkçede doğrudur.
- Dosyanın genel sesi ve `sen` tutarlılığı iyidir; espri/deyim cümleleri (#1–#6) yeniden yazım gerektirir.
- Kalan iş: `Terimler.md` dosyasına `kara faresi`, `tutam saç`, `Kızıl Sunak` kayıtları işlenecek.
- Yeniden tarama notları: 2052 kaydın eksiksizliği ve yer tutucu bütünlüğü doğrulandı (0 uyumsuzluk; `{?Koşul}` blokları ve `{NPCName}` ekleri korunmuştur). Özdeş 1043 kaydın tamamı özel adlar, evcil hayvan adları ve balçık cıvıltılarıdır (31 kayıt), hata değildir. Mevcut #1–#12 bulgularının tamamı güncel dosyada birebir doğrulanmıştır. Diyalogların genel `sen` düzeni yeniden tarandı; yeni karışmalar yalnızca #23'teki iki kayıtla sınırlıdır (Stilist'in tutarlı `siz` hitabı Legacy dosyasında olduğu gibi karakter sesi sayılabilir).
