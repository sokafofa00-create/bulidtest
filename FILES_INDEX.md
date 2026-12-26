# فهرس ملفات لعبة Match Monsters

## ملخص

- **إجمالي الملفات:** 1,152 ملف
- **الحجم الكلي:** 68.99 ميجابايت (72,338,506 بايت)
- **حزمة اللعبة (`game/`):** 597 ملف، 9.67 ميجابايت (10,140,999 بايت) — الكود والبيانات والموارد المضمّنة في الحزمة
- **الأصول الديناميكية (`assets/`):** 554 ملف، 54.83 ميجابايت (57,493,874 بايت) — صور وموسيقى وفيديو تُحمّل من الشبكة أثناء اللعب
- **أرشيف المصدر (`bundle.zip`):** الحزمة الأصلية كما نُزّلت من الشبكة قبل فك الضغط

### كيف تُنظَّم اللعبة

- **الكود:** ملف واحد `main.js` (حوالي 1.1 ميجابايت) هو كل منطق اللعبة، إضافة إلى 10 ملفات شيدر GLSL للرسوميات.
- **البيانات والإعدادات:** `dictionary.json` (النصوص والترجمات)، و`data.toml` (القوى والتأثيرات)، و`monsters.json` و`statuses.json` و`weeklyStatus.json` (بيانات الوحوش والحالات)، وملفات قواعد المطابقة في `board/`، وملفات تخطيط المشاهد في `layout/` و`scene-*/`.
- **شهادة التحقق:** `attestation.json` يحمل بصمة SHA-256 لكل ملف من ملفات الحزمة (595 ملفاً).
- **قائمة الأصول:** `__assets.json` يربط كل أصل ديناميكي (مساره المنطقي) ببصمة SHA-1 الخاصة به على شبكة التوزيع.
- **الموارد الديناميكية:** صور الوحوش (webp) وموسيقى المراحل (m4a/mp4) في `assets/`، تُنزَّل من `game-assets-prod.platocdn.com` بالبصمة.
- **رسوم Spine:** بيانات الهياكل (`.json`) والأطلس (`.atlas`) في `game/game/spine/` ومجلدات الوحوش.

### المصدر والتحقق

- **الحزمة:** نُزّلت طازجة من `https://games-prod.platocdn.com/3661657422f1258dc72429b35bc3250b8b0e6954.zip` — الهاش `3661657422f1258dc72429b35bc3250b8b0e6954`، عدد الملفات 597.
- **الأصول:** نُزّلت طازجة من `https://game-assets-prod.platocdn.com/<sha1>` لكل أصل من `__assets.json` — 554 أصلاً، 0 فشل.
- **التحقق من الشهادة (attestation):** 595 ملفاً في القائمة، 595 مطابقاً للبصمة، 0 مفقود، 0 غير مطابق. الملف الوحيد على القرص غير المذكور في القائمة هو `attestation.json` نفسه (متوقع — القائمة لا تذكر نفسها).
- **التحقق من الأصول:** كل ملف من الـ 554 طابق بصمة SHA-1 الخاصة به.
- **أكبر ملف:** `assets/match3battle/stages/forvir_swamp/forvir_swamp_music.mp4` — 3,748,506 بايت. لا يوجد أي ملف أكبر من 100 ميجابايت.

## الكود — 11 ملف، 1.11 ميجابايت (1,166,764 بايت)

كود اللعبة وشيدرات الرسوميات

| اسم الملف | الصيغة | المسار | التصنيف | الحجم (بايت) |
|---|---|---|---|---:|
| `main.js` | js | `game/game/main.js` | كود (JavaScript) | 1,147,356 |
| `CloverShaderFrag.glsl` | glsl | `game/game/shaders/CloverShaderFrag.glsl` | كود (شيدر GLSL) | 3,229 |
| `ColorShaderFrag.glsl` | glsl | `game/game/shaders/ColorShaderFrag.glsl` | كود (شيدر GLSL) | 1,064 |
| `ColorShaderVert.glsl` | glsl | `game/game/shaders/ColorShaderVert.glsl` | كود (شيدر GLSL) | 387 |
| `DebugShaderFrag.glsl` | glsl | `game/game/shaders/DebugShaderFrag.glsl` | كود (شيدر GLSL) | 804 |
| `HyperspaceShaderFrag.glsl` | glsl | `game/game/shaders/HyperspaceShaderFrag.glsl` | كود (شيدر GLSL) | 4,570 |
| `LayoutShaderFrag.glsl` | glsl | `game/game/shaders/LayoutShaderFrag.glsl` | كود (شيدر GLSL) | 796 |
| `PuffShaderFrag.glsl` | glsl | `game/game/shaders/PuffShaderFrag.glsl` | كود (شيدر GLSL) | 629 |
| `PuffShaderVert.glsl` | glsl | `game/game/shaders/PuffShaderVert.glsl` | كود (شيدر GLSL) | 395 |
| `SparksDriftingShaderFrag.glsl` | glsl | `game/game/shaders/SparksDriftingShaderFrag.glsl` | كود (شيدر GLSL) | 6,816 |
| `VignetteShaderFrag.glsl` | glsl | `game/game/shaders/VignetteShaderFrag.glsl` | كود (شيدر GLSL) | 718 |

## البيانات والإعدادات — 193 ملف، 930.7 كيلوبايت (953,029 بايت)

ملفات JSON و TOML: القواميس، قواعد اللعب، بيانات الوحوش، قوائم الأصول، وشهادة التحقق

| اسم الملف | الصيغة | المسار | التصنيف | الحجم (بايت) |
|---|---|---|---|---:|
| `dictionary.json` | json | `game/dictionary.json` | بيانات/إعدادات | 406,471 |
| `__assets.json` | json | `game/game/__assets.json` | بيانات/إعدادات | 56,149 |
| `attestation.json` | json | `game/game/attestation.json` | بيانات/إعدادات | 79,585 |
| `matchRules_FreeMoves.json` | json | `game/game/board/matchRules_FreeMoves.json` | بيانات/إعدادات | 1,130 |
| `matchRules_Normal.json` | json | `game/game/board/matchRules_Normal.json` | بيانات/إعدادات | 784 |
| `data.toml` | toml | `game/game/data.toml` | بيانات/إعدادات | 27,963 |
| `LayoutDeclaration.json` | json | `game/game/layout/LayoutDeclaration.json` | بيانات/إعدادات | 822 |
| `LayoutDeclarationWide.json` | json | `game/game/layout/LayoutDeclarationWide.json` | بيانات/إعدادات | 680 |
| `monsters.json` | json | `game/game/monsters.json` | بيانات/إعدادات | 36,152 |
| `abyssoul.json` | json | `game/game/monsters/abyssoul.json` | بيانات/إعدادات | 1,360 |
| `alpalaine.json` | json | `game/game/monsters/alpalaine.json` | بيانات/إعدادات | 1,615 |
| `armathorn.json` | json | `game/game/monsters/armathorn.json` | بيانات/إعدادات | 5,384 |
| `aromaphant.json` | json | `game/game/monsters/aromaphant.json` | بيانات/إعدادات | 2,370 |
| `axelraze.json` | json | `game/game/monsters/axelraze.json` | بيانات/إعدادات | 807 |
| `axoodle.json` | json | `game/game/monsters/axoodle.json` | بيانات/إعدادات | 1,547 |
| `bandicrook.json` | json | `game/game/monsters/bandicrook.json` | بيانات/إعدادات | 3,345 |
| `barbenin.json` | json | `game/game/monsters/barbenin.json` | بيانات/إعدادات | 1,282 |
| `birchard.json` | json | `game/game/monsters/birchard.json` | بيانات/إعدادات | 538 |
| `birchee.json` | json | `game/game/monsters/birchee.json` | بيانات/إعدادات | 844 |
| `bombit.json` | json | `game/game/monsters/bombit.json` | بيانات/إعدادات | 3,340 |
| `bonzire.json` | json | `game/game/monsters/bonzire.json` | بيانات/إعدادات | 1,145 |
| `bonzumi.json` | json | `game/game/monsters/bonzumi.json` | بيانات/إعدادات | 1,981 |
| `bubball.json` | json | `game/game/monsters/bubball.json` | بيانات/إعدادات | 2,308 |
| `buzzapt.json` | json | `game/game/monsters/buzzapt.json` | بيانات/إعدادات | 641 |
| `buzzeal.json` | json | `game/game/monsters/buzzeal.json` | بيانات/إعدادات | 2,397 |
| `bytepole.json` | json | `game/game/monsters/bytepole.json` | بيانات/إعدادات | 2,404 |
| `cactkid.json` | json | `game/game/monsters/cactkid.json` | بيانات/إعدادات | 5,162 |
| `caplett.json` | json | `game/game/monsters/caplett.json` | بيانات/إعدادات | 892 |
| `captrio.json` | json | `game/game/monsters/captrio.json` | بيانات/إعدادات | 584 |
| `coink.json` | json | `game/game/monsters/coink.json` | بيانات/إعدادات | 2,742 |
| `crescemoth.json` | json | `game/game/monsters/crescemoth.json` | بيانات/إعدادات | 2,517 |
| `criminook.json` | json | `game/game/monsters/criminook.json` | بيانات/إعدادات | 3,764 |
| `djpuff.json` | json | `game/game/monsters/djpuff.json` | بيانات/إعدادات | 755 |
| `doomzy.json` | json | `game/game/monsters/doomzy.json` | بيانات/إعدادات | 568 |
| `dreadhoof.json` | json | `game/game/monsters/dreadhoof.json` | بيانات/إعدادات | 2,465 |
| `echomento.json` | json | `game/game/monsters/echomento.json` | بيانات/إعدادات | 2,015 |
| `echomori.json` | json | `game/game/monsters/echomori.json` | بيانات/إعدادات | 2,269 |
| `eidelf.json` | json | `game/game/monsters/eidelf.json` | بيانات/إعدادات | 566 |
| `elescent.json` | json | `game/game/monsters/elescent.json` | بيانات/إعدادات | 3,170 |
| `elfini.json` | json | `game/game/monsters/elfini.json` | بيانات/إعدادات | 879 |
| `fawnling.json` | json | `game/game/monsters/fawnling.json` | بيانات/إعدادات | 1,108 |
| `ferobite.json` | json | `game/game/monsters/ferobite.json` | بيانات/إعدادات | 920 |
| `flambagant.json` | json | `game/game/monsters/flambagant.json` | بيانات/إعدادات | 700 |
| `frosthart.json` | json | `game/game/monsters/frosthart.json` | بيانات/إعدادات | 855 |
| `frostoyle.json` | json | `game/game/monsters/frostoyle.json` | بيانات/إعدادات | 1,856 |
| `fursway.json` | json | `game/game/monsters/fursway.json` | بيانات/إعدادات | 601 |
| `garbaric.json` | json | `game/game/monsters/garbaric.json` | بيانات/إعدادات | 716 |
| `gargice.json` | json | `game/game/monsters/gargice.json` | بيانات/إعدادات | 2,371 |
| `gleamur.json` | json | `game/game/monsters/gleamur.json` | بيانات/إعدادات | 709 |
| `glowzard.json` | json | `game/game/monsters/glowzard.json` | بيانات/إعدادات | 1,485 |
| `gr1ff-0n.json` | json | `game/game/monsters/gr1ff-0n.json` | بيانات/إعدادات | 1,178 |
| `gr1ff-e.json` | json | `game/game/monsters/gr1ff-e.json` | بيانات/إعدادات | 1,901 |
| `gravetiery.json` | json | `game/game/monsters/gravetiery.json` | بيانات/إعدادات | 945 |
| `grumchum.json` | json | `game/game/monsters/grumchum.json` | بيانات/إعدادات | 1,277 |
| `habibun.json` | json | `game/game/monsters/habibun.json` | بيانات/إعدادات | 1,047 |
| `harebomb.json` | json | `game/game/monsters/harebomb.json` | بيانات/إعدادات | 2,476 |
| `hellkid.json` | json | `game/game/monsters/hellkid.json` | بيانات/إعدادات | 2,610 |
| `hogsworth.json` | json | `game/game/monsters/hogsworth.json` | بيانات/إعدادات | 2,569 |
| `hothoof.json` | json | `game/game/monsters/hothoof.json` | بيانات/إعدادات | 1,164 |
| `inknight.json` | json | `game/game/monsters/inknight.json` | بيانات/إعدادات | 1,157 |
| `karaggon.json` | json | `game/game/monsters/karaggon.json` | بيانات/إعدادات | 1,239 |
| `kittea.json` | json | `game/game/monsters/kittea.json` | بيانات/إعدادات | 4,168 |
| `kyuubi.json` | json | `game/game/monsters/kyuubi.json` | بيانات/إعدادات | 1,335 |
| `lavasteed.json` | json | `game/game/monsters/lavasteed.json` | بيانات/إعدادات | 883 |
| `lilabaa.json` | json | `game/game/monsters/lilabaa.json` | بيانات/إعدادات | 1,535 |
| `lulabaa.json` | json | `game/game/monsters/lulabaa.json` | بيانات/إعدادات | 994 |
| `lunarva.json` | json | `game/game/monsters/lunarva.json` | بيانات/إعدادات | 2,854 |
| `lynix.json` | json | `game/game/monsters/lynix.json` | بيانات/إعدادات | 1,648 |
| `maboobun.json` | json | `game/game/monsters/maboobun.json` | بيانات/إعدادات | 1,001 |
| `madambrella.json` | json | `game/game/monsters/madambrella.json` | بيانات/إعدادات | 1,279 |
| `magnooki.json` | json | `game/game/monsters/magnooki.json` | بيانات/إعدادات | 993 |
| `mcjiggle.json` | json | `game/game/monsters/mcjiggle.json` | بيانات/إعدادات | 1,060 |
| `mirrage.json` | json | `game/game/monsters/mirrage.json` | بيانات/إعدادات | 1,463 |
| `mirrip.json` | json | `game/game/monsters/mirrip.json` | بيانات/إعدادات | 1,742 |
| `missbrella.json` | json | `game/game/monsters/missbrella.json` | بيانات/إعدادات | 1,851 |
| `moodenga.json` | json | `game/game/monsters/moodenga.json` | بيانات/إعدادات | 3,520 |
| `mootabak.json` | json | `game/game/monsters/mootabak.json` | بيانات/إعدادات | 3,087 |
| `mouskrow.json` | json | `game/game/monsters/mouskrow.json` | بيانات/إعدادات | 1,572 |
| `mousummit.json` | json | `game/game/monsters/mousummit.json` | بيانات/إعدادات | 996 |
| `myubi.json` | json | `game/game/monsters/myubi.json` | بيانات/إعدادات | 1,892 |
| `neblin.json` | json | `game/game/monsters/neblin.json` | بيانات/إعدادات | 1,066 |
| `nebulos.json` | json | `game/game/monsters/nebulos.json` | بيانات/إعدادات | 770 |
| `necrogeist.json` | json | `game/game/monsters/necrogeist.json` | بيانات/إعدادات | 601 |
| `nerverack.json` | json | `game/game/monsters/nerverack.json` | بيانات/إعدادات | 1,510 |
| `nextmonster.json` | json | `game/game/monsters/nextmonster.json` | بيانات/إعدادات | 205 |
| `noctynx.json` | json | `game/game/monsters/noctynx.json` | بيانات/إعدادات | 1,142 |
| `nosferax.json` | json | `game/game/monsters/nosferax.json` | بيانات/إعدادات | 1,249 |
| `nosfyretu.json` | json | `game/game/monsters/nosfyretu.json` | بيانات/إعدادات | 723 |
| `ozzy.json` | json | `game/game/monsters/ozzy.json` | بيانات/إعدادات | 833 |
| `pelijet.json` | json | `game/game/monsters/pelijet.json` | بيانات/إعدادات | 2,011 |
| `petirex.json` | json | `game/game/monsters/petirex.json` | بيانات/إعدادات | 3,432 |
| `phirapt.json` | json | `game/game/monsters/phirapt.json` | بيانات/إعدادات | 845 |
| `pinathotlada.json` | json | `game/game/monsters/pinathotlada.json` | بيانات/إعدادات | 1,133 |
| `purrtea.json` | json | `game/game/monsters/purrtea.json` | بيانات/إعدادات | 3,437 |
| `pyrokun.json` | json | `game/game/monsters/pyrokun.json` | بيانات/إعدادات | 1,373 |
| `radiaze.json` | json | `game/game/monsters/radiaze.json` | بيانات/إعدادات | 912 |
| `ranzap.json` | json | `game/game/monsters/ranzap.json` | بيانات/إعدادات | 2,795 |
| `rexsaur.json` | json | `game/game/monsters/rexsaur.json` | بيانات/إعدادات | 2,522 |
| `riffoon.json` | json | `game/game/monsters/riffoon.json` | بيانات/إعدادات | 1,047 |
| `rituki.json` | json | `game/game/monsters/rituki.json` | بيانات/إعدادات | 3,478 |
| `ritukong.json` | json | `game/game/monsters/ritukong.json` | بيانات/إعدادات | 2,933 |
| `rockoon.json` | json | `game/game/monsters/rockoon.json` | بيانات/إعدادات | 757 |
| `sahibun.json` | json | `game/game/monsters/sahibun.json` | بيانات/إعدادات | 1,479 |
| `scoprikon.json` | json | `game/game/monsters/scoprikon.json` | بيانات/إعدادات | 718 |
| `sephanix.json` | json | `game/game/monsters/sephanix.json` | بيانات/إعدادات | 1,192 |
| `serphina.json` | json | `game/game/monsters/serphina.json` | بيانات/إعدادات | 735 |
| `shardivore.json` | json | `game/game/monsters/shardivore.json` | بيانات/إعدادات | 838 |
| `shinopi.json` | json | `game/game/monsters/shinopi.json` | بيانات/إعدادات | 1,947 |
| `sipzap.json` | json | `game/game/monsters/sipzap.json` | بيانات/إعدادات | 2,950 |
| `slickitty.json` | json | `game/game/monsters/slickitty.json` | بيانات/إعدادات | 1,384 |
| `slomail.json` | json | `game/game/monsters/slomail.json` | بيانات/إعدادات | 2,984 |
| `slopost.json` | json | `game/game/monsters/slopost.json` | بيانات/إعدادات | 3,700 |
| `slumbie.json` | json | `game/game/monsters/slumbie.json` | بيانات/إعدادات | 1,861 |
| `slumbro.json` | json | `game/game/monsters/slumbro.json` | بيانات/إعدادات | 1,286 |
| `slythia.json` | json | `game/game/monsters/slythia.json` | بيانات/إعدادات | 905 |
| `snaxolotl.json` | json | `game/game/monsters/snaxolotl.json` | بيانات/إعدادات | 1,118 |
| `sniblet.json` | json | `game/game/monsters/sniblet.json` | بيانات/إعدادات | 1,699 |
| `tadapt.json` | json | `game/game/monsters/tadapt.json` | بيانات/إعدادات | 814 |
| `thornapt.json` | json | `game/game/monsters/thornapt.json` | بيانات/إعدادات | 526 |
| `timingo.json` | json | `game/game/monsters/timingo.json` | بيانات/إعدادات | 1,248 |
| `toadware.json` | json | `game/game/monsters/toadware.json` | بيانات/إعدادات | 1,936 |
| `trashark.json` | json | `game/game/monsters/trashark.json` | بيانات/إعدادات | 1,410 |
| `tropina.json` | json | `game/game/monsters/tropina.json` | بيانات/إعدادات | 1,645 |
| `turtlelisk.json` | json | `game/game/monsters/turtlelisk.json` | بيانات/إعدادات | 1,994 |
| `voidevour.json` | json | `game/game/monsters/voidevour.json` | بيانات/إعدادات | 595 |
| `voltarmour.json` | json | `game/game/monsters/voltarmour.json` | بيانات/إعدادات | 684 |
| `voltshard.json` | json | `game/game/monsters/voltshard.json` | بيانات/إعدادات | 1,274 |
| `vortapt.json` | json | `game/game/monsters/vortapt.json` | بيانات/إعدادات | 676 |
| `winklit.json` | json | `game/game/monsters/winklit.json` | بيانات/إعدادات | 1,269 |
| `woolam.json` | json | `game/game/monsters/woolam.json` | بيانات/إعدادات | 1,270 |
| `wreckore.json` | json | `game/game/monsters/wreckore.json` | بيانات/إعدادات | 936 |
| `zapion.json` | json | `game/game/monsters/zapion.json` | بيانات/إعدادات | 1,383 |
| `player_indicator.json` | json | `game/game/scene-avatars/player_indicator.json` | بيانات/إعدادات | 23,416 |
| `iap_button_dictionary.json` | json | `game/game/scene-ui/IAPButton/iap_button_dictionary.json` | بيانات/إعدادات | 522 |
| `shop_widget_dictionary.json` | json | `game/game/scene-ui/ShopWidget/shop_widget_dictionary.json` | بيانات/إعدادات | 2,850 |
| `statuses.json` | json | `game/game/statuses.json` | بيانات/إعدادات | 428 |
| `anger_flesh.json` | json | `game/game/statuses/anger_flesh.json` | بيانات/إعدادات | 103 |
| `berserk.json` | json | `game/game/statuses/berserk.json` | بيانات/إعدادات | 804 |
| `blackhole.json` | json | `game/game/statuses/blackhole.json` | بيانات/إعدادات | 1,457 |
| `blood_moon.json` | json | `game/game/statuses/blood_moon.json` | بيانات/إعدادات | 1,313 |
| `charge.json` | json | `game/game/statuses/charge.json` | بيانات/إعدادات | 552 |
| `confusion.json` | json | `game/game/statuses/confusion.json` | بيانات/إعدادات | 2,373 |
| `countdown.json` | json | `game/game/statuses/countdown.json` | بيانات/إعدادات | 1,216 |
| `death_mark.json` | json | `game/game/statuses/death_mark.json` | بيانات/إعدادات | 1,581 |
| `dry_well.json` | json | `game/game/statuses/dry_well.json` | بيانات/إعدادات | 1,957 |
| `encore.json` | json | `game/game/statuses/encore.json` | بيانات/إعدادات | 1,182 |
| `encore2.json` | json | `game/game/statuses/encore2.json` | بيانات/إعدادات | 1,184 |
| `eruption.json` | json | `game/game/statuses/eruption.json` | بيانات/إعدادات | 1,351 |
| `evasion.json` | json | `game/game/statuses/evasion.json` | بيانات/إعدادات | 2,129 |
| `finish_him.json` | json | `game/game/statuses/finish_him.json` | بيانات/إعدادات | 1,627 |
| `flash.json` | json | `game/game/statuses/flash.json` | بيانات/إعدادات | 466 |
| `glitch_goo.json` | json | `game/game/statuses/glitch_goo.json` | بيانات/إعدادات | 644 |
| `high_voltage.json` | json | `game/game/statuses/high_voltage.json` | بيانات/إعدادات | 404 |
| `ice_flesh.json` | json | `game/game/statuses/ice_flesh.json` | بيانات/إعدادات | 394 |
| `increase_max_moves.json` | json | `game/game/statuses/increase_max_moves.json` | بيانات/إعدادات | 1,162 |
| `lunar_drain.json` | json | `game/game/statuses/lunar_drain.json` | بيانات/إعدادات | 2,599 |
| `lunar_gain.json` | json | `game/game/statuses/lunar_gain.json` | بيانات/إعدادات | 2,476 |
| `prosper.json` | json | `game/game/statuses/prosper.json` | بيانات/إعدادات | 989 |
| `rejuvenation.json` | json | `game/game/statuses/rejuvenation.json` | بيانات/إعدادات | 960 |
| `return_to_sender.json` | json | `game/game/statuses/return_to_sender.json` | بيانات/إعدادات | 924 |
| `shuffle.json` | json | `game/game/statuses/shuffle.json` | بيانات/إعدادات | 929 |
| `snowfall.json` | json | `game/game/statuses/snowfall.json` | بيانات/إعدادات | 1,103 |
| `tea.json` | json | `game/game/statuses/tea.json` | بيانات/إعدادات | 1,588 |
| `weeklyStatus.json` | json | `game/game/weeklyStatus.json` | بيانات/إعدادات | 669 |
| `all_color_boost.json` | json | `game/game/weeklyStatus/all_color_boost.json` | بيانات/إعدادات | 5,325 |
| `aquatic_week.json` | json | `game/game/weeklyStatus/aquatic_week.json` | بيانات/إعدادات | 4,617 |
| `blue_tradeoff.json` | json | `game/game/weeklyStatus/blue_tradeoff.json` | بيانات/إعدادات | 2,968 |
| `blue_week.json` | json | `game/game/weeklyStatus/blue_week.json` | بيانات/إعدادات | 1,471 |
| `bushytail_week.json` | json | `game/game/weeklyStatus/bushytail_week.json` | بيانات/إعدادات | 5,930 |
| `chillax_week.json` | json | `game/game/weeklyStatus/chillax_week.json` | بيانات/إعدادات | 2,726 |
| `green_tradeoff.json` | json | `game/game/weeklyStatus/green_tradeoff.json` | بيانات/إعدادات | 3,023 |
| `green_week.json` | json | `game/game/weeklyStatus/green_week.json` | بيانات/إعدادات | 1,628 |
| `heavyweight_week.json` | json | `game/game/weeklyStatus/heavyweight_week.json` | بيانات/إعدادات | 5,940 |
| `monsters_cost_1_mana_less.json` | json | `game/game/weeklyStatus/monsters_cost_1_mana_less.json` | بيانات/إعدادات | 1,543 |
| `monsters_cost_1_mana_more.json` | json | `game/game/weeklyStatus/monsters_cost_1_mana_more.json` | بيانات/إعدادات | 1,542 |
| `monsters_start_with_1_mana.json` | json | `game/game/weeklyStatus/monsters_start_with_1_mana.json` | بيانات/إعدادات | 1,026 |
| `monsters_start_with_2_mana.json` | json | `game/game/weeklyStatus/monsters_start_with_2_mana.json` | بيانات/إعدادات | 1,026 |
| `nature_week.json` | json | `game/game/weeklyStatus/nature_week.json` | بيانات/إعدادات | 5,855 |
| `players_start_with_1_berry.json` | json | `game/game/weeklyStatus/players_start_with_1_berry.json` | بيانات/إعدادات | 802 |
| `players_start_with_2_berry.json` | json | `game/game/weeklyStatus/players_start_with_2_berry.json` | بيانات/إعدادات | 802 |
| `players_start_with_minus_five_health.json` | json | `game/game/weeklyStatus/players_start_with_minus_five_health.json` | بيانات/إعدادات | 818 |
| `players_start_with_minus_ten_health.json` | json | `game/game/weeklyStatus/players_start_with_minus_ten_health.json` | بيانات/إعدادات | 817 |
| `players_start_with_plus_five_health.json` | json | `game/game/weeklyStatus/players_start_with_plus_five_health.json` | بيانات/إعدادات | 819 |
| `players_start_with_plus_ten_health.json` | json | `game/game/weeklyStatus/players_start_with_plus_ten_health.json` | بيانات/إعدادات | 818 |
| `purple_tradeoff.json` | json | `game/game/weeklyStatus/purple_tradeoff.json` | بيانات/إعدادات | 2,372 |
| `purple_week.json` | json | `game/game/weeklyStatus/purple_week.json` | بيانات/إعدادات | 2,364 |
| `red_tradeoff.json` | json | `game/game/weeklyStatus/red_tradeoff.json` | بيانات/إعدادات | 2,981 |
| `red_week.json` | json | `game/game/weeklyStatus/red_week.json` | بيانات/إعدادات | 1,591 |
| `shell_week.json` | json | `game/game/weeklyStatus/shell_week.json` | بيانات/إعدادات | 5,165 |
| `undead_week.json` | json | `game/game/weeklyStatus/undead_week.json` | بيانات/إعدادات | 5,832 |
| `wings_week.json` | json | `game/game/weeklyStatus/wings_week.json` | بيانات/إعدادات | 5,798 |
| `yellow_tradeoff.json` | json | `game/game/weeklyStatus/yellow_tradeoff.json` | بيانات/إعدادات | 3,052 |
| `yellow_week.json` | json | `game/game/weeklyStatus/yellow_week.json` | بيانات/إعدادات | 1,647 |

## الموارد — الصور — 632 ملف، 34.43 ميجابايت (36,099,389 بايت)

صور الوحوش والمراحل والواجهة

| اسم الملف | الصيغة | المسار | التصنيف | الحجم (بايت) |
|---|---|---|---|---:|
| `abyssoul_popup.webp` | webp | `assets/match3battle/monsters/abyssoul/abyssoul_popup.webp` | موارد — صور | 37,802 |
| `abyssoul_static.webp` | webp | `assets/match3battle/monsters/abyssoul/abyssoul_static.webp` | موارد — صور | 23,640 |
| `abyysoul_hex.webp` | webp | `assets/match3battle/monsters/abyssoul/abyysoul_hex.webp` | موارد — صور | 6,928 |
| `abyssoul_shadow_hex.webp` | webp | `assets/match3battle/monsters/abyssoul_shadow/abyssoul_shadow_hex.webp` | موارد — صور | 7,044 |
| `abyssoul_shadow_popup.webp` | webp | `assets/match3battle/monsters/abyssoul_shadow/abyssoul_shadow_popup.webp` | موارد — صور | 43,562 |
| `abyssoul_shadow_static.webp` | webp | `assets/match3battle/monsters/abyssoul_shadow/abyssoul_shadow_static.webp` | موارد — صور | 23,640 |
| `alpalaine_static.webp` | webp | `assets/match3battle/monsters/alpalaine/alpalaine_static.webp` | موارد — صور | 29,384 |
| `alpalaine_rococo_static.webp` | webp | `assets/match3battle/monsters/alpalaine_rococo/alpalaine_rococo_static.webp` | موارد — صور | 46,078 |
| `armathorn_static.webp` | webp | `assets/match3battle/monsters/armathorn/armathorn_static.webp` | موارد — صور | 61,736 |
| `aromaphant_static.webp` | webp | `assets/match3battle/monsters/aromaphant/aromaphant_static.webp` | موارد — صور | 47,510 |
| `aromaphant_dreamy_static.webp` | webp | `assets/match3battle/monsters/aromaphant_dreamy/aromaphant_dreamy_static.webp` | موارد — صور | 47,696 |
| `axelraze_static.webp` | webp | `assets/match3battle/monsters/axelraze/axelraze_static.webp` | موارد — صور | 47,362 |
| `axelraze_shadow_static.webp` | webp | `assets/match3battle/monsters/axelraze_shadow/axelraze_shadow_static.webp` | موارد — صور | 42,970 |
| `axoodle_static.webp` | webp | `assets/match3battle/monsters/axoodle/axoodle_static.webp` | موارد — صور | 44,698 |
| `axoodle.webp` | webp | `assets/match3battle/monsters/axoodle/spine/axoodle.webp` | موارد — صور | 49,710 |
| `bandicrook_static.webp` | webp | `assets/match3battle/monsters/bandicrook/bandicrook_static.webp` | موارد — صور | 28,500 |
| `bandicrook_greench_static.webp` | webp | `assets/match3battle/monsters/bandicrook_greench/bandicrook_greench_static.webp` | موارد — صور | 97,938 |
| `bandicrook_greench.webp` | webp | `assets/match3battle/monsters/bandicrook_greench/spine/bandicrook_greench.webp` | موارد — صور | 138,416 |
| `barbenin_hex.webp` | webp | `assets/match3battle/monsters/barbenin/barbenin_hex.webp` | موارد — صور | 6,700 |
| `barbenin_popup.webp` | webp | `assets/match3battle/monsters/barbenin/barbenin_popup.webp` | موارد — صور | 29,940 |
| `barbenin_static.webp` | webp | `assets/match3battle/monsters/barbenin/barbenin_static.webp` | موارد — صور | 19,310 |
| `barbenin_shadow_hex.webp` | webp | `assets/match3battle/monsters/barbenin_shadow/barbenin_shadow_hex.webp` | موارد — صور | 7,338 |
| `barbenin_shadow_popup.webp` | webp | `assets/match3battle/monsters/barbenin_shadow/barbenin_shadow_popup.webp` | موارد — صور | 36,240 |
| `barbenin_shadow_static.webp` | webp | `assets/match3battle/monsters/barbenin_shadow/barbenin_shadow_static.webp` | موارد — صور | 20,696 |
| `birchard_static.webp` | webp | `assets/match3battle/monsters/birchard/birchard_static.webp` | موارد — صور | 47,978 |
| `birchee_hex.webp` | webp | `assets/match3battle/monsters/birchee/birchee_hex.webp` | موارد — صور | 5,998 |
| `birchee_popup.webp` | webp | `assets/match3battle/monsters/birchee/birchee_popup.webp` | موارد — صور | 35,424 |
| `birchee_static.webp` | webp | `assets/match3battle/monsters/birchee/birchee_static.webp` | موارد — صور | 17,776 |
| `bombit_hex.webp` | webp | `assets/match3battle/monsters/bombit/bombit_hex.webp` | موارد — صور | 11,484 |
| `bombit_popup.webp` | webp | `assets/match3battle/monsters/bombit/bombit_popup.webp` | موارد — صور | 47,162 |
| `bombit_static.webp` | webp | `assets/match3battle/monsters/bombit/bombit_static.webp` | موارد — صور | 39,262 |
| `bombit.webp` | webp | `assets/match3battle/monsters/bombit/spine/bombit.webp` | موارد — صور | 183,084 |
| `bonzire_static.webp` | webp | `assets/match3battle/monsters/bonzire/bonzire_static.webp` | موارد — صور | 36,332 |
| `bonzire_clown_static.webp` | webp | `assets/match3battle/monsters/bonzire_clown/bonzire_clown_static.webp` | موارد — صور | 37,750 |
| `bonzire_wukong_static.webp` | webp | `assets/match3battle/monsters/bonzire_wukong/bonzire_wukong_static.webp` | موارد — صور | 55,252 |
| `bonzire_wukong.webp` | webp | `assets/match3battle/monsters/bonzire_wukong/spine/bonzire_wukong.webp` | موارد — صور | 120,426 |
| `bonzumi_hex.webp` | webp | `assets/match3battle/monsters/bonzumi/bonzumi_hex.webp` | موارد — صور | 7,914 |
| `bonzumi_popup.webp` | webp | `assets/match3battle/monsters/bonzumi/bonzumi_popup.webp` | موارد — صور | 37,488 |
| `bonzumi_static.webp` | webp | `assets/match3battle/monsters/bonzumi/bonzumi_static.webp` | موارد — صور | 22,880 |
| `bonzumi_clown_hex.webp` | webp | `assets/match3battle/monsters/bonzumi_clown/bonzumi_clown_hex.webp` | موارد — صور | 9,140 |
| `bonzumi_clown_popup.webp` | webp | `assets/match3battle/monsters/bonzumi_clown/bonzumi_clown_popup.webp` | موارد — صور | 42,564 |
| `bonzumi_clown_static.webp` | webp | `assets/match3battle/monsters/bonzumi_clown/bonzumi_clown_static.webp` | موارد — صور | 25,546 |
| `bonzumi_wukong_hex.webp` | webp | `assets/match3battle/monsters/bonzumi_wukong/bonzumi_wukong_hex.webp` | موارد — صور | 10,092 |
| `bonzumi_wukong_popup.webp` | webp | `assets/match3battle/monsters/bonzumi_wukong/bonzumi_wukong_popup.webp` | موارد — صور | 54,952 |
| `bonzumi_wukong_static.webp` | webp | `assets/match3battle/monsters/bonzumi_wukong/bonzumi_wukong_static.webp` | موارد — صور | 26,428 |
| `bonzumi_wukong.webp` | webp | `assets/match3battle/monsters/bonzumi_wukong/spine/bonzumi_wukong.webp` | موارد — صور | 90,688 |
| `bubball_hex.webp` | webp | `assets/match3battle/monsters/bubball/bubball_hex.webp` | موارد — صور | 9,256 |
| `bubball_popup.webp` | webp | `assets/match3battle/monsters/bubball/bubball_popup.webp` | موارد — صور | 44,898 |
| `bubball_static.webp` | webp | `assets/match3battle/monsters/bubball/bubball_static.webp` | موارد — صور | 31,160 |
| `bubball.webp` | webp | `assets/match3battle/monsters/bubball/spine/bubball.webp` | موارد — صور | 124,804 |
| `buzzapt_static.webp` | webp | `assets/match3battle/monsters/buzzapt/buzzapt_static.webp` | موارد — صور | 46,802 |
| `buzzeal_static.webp` | webp | `assets/match3battle/monsters/buzzeal/buzzeal_static.webp` | موارد — صور | 58,934 |
| `buzzeal.webp` | webp | `assets/match3battle/monsters/buzzeal/spine/buzzeal.webp` | موارد — صور | 142,546 |
| `bytepole_hex.webp` | webp | `assets/match3battle/monsters/bytepole/bytepole_hex.webp` | موارد — صور | 8,224 |
| `bytepole_popup.webp` | webp | `assets/match3battle/monsters/bytepole/bytepole_popup.webp` | موارد — صور | 52,114 |
| `bytepole_static.webp` | webp | `assets/match3battle/monsters/bytepole/bytepole_static.webp` | موارد — صور | 24,262 |
| `bytepole.webp` | webp | `assets/match3battle/monsters/bytepole/spine/bytepole.webp` | موارد — صور | 94,040 |
| `cactkid_hex.webp` | webp | `assets/match3battle/monsters/cactkid/cactkid_hex.webp` | موارد — صور | 7,920 |
| `cactkid_popup.webp` | webp | `assets/match3battle/monsters/cactkid/cactkid_popup.webp` | موارد — صور | 50,830 |
| `cactkid_static.webp` | webp | `assets/match3battle/monsters/cactkid/cactkid_static.webp` | موارد — صور | 22,334 |
| `caplett_hex.webp` | webp | `assets/match3battle/monsters/caplett/caplett_hex.webp` | موارد — صور | 7,804 |
| `caplett_popup.webp` | webp | `assets/match3battle/monsters/caplett/caplett_popup.webp` | موارد — صور | 41,884 |
| `caplett_static.webp` | webp | `assets/match3battle/monsters/caplett/caplett_static.webp` | موارد — صور | 23,010 |
| `captrio_static.webp` | webp | `assets/match3battle/monsters/captrio/captrio_static.webp` | موارد — صور | 52,200 |
| `coink_hex.webp` | webp | `assets/match3battle/monsters/coink/coink_hex.webp` | موارد — صور | 9,014 |
| `coink_popup.webp` | webp | `assets/match3battle/monsters/coink/coink_popup.webp` | موارد — صور | 50,524 |
| `coink_static.webp` | webp | `assets/match3battle/monsters/coink/coink_static.webp` | موارد — صور | 23,604 |
| `coink.webp` | webp | `assets/match3battle/monsters/coink/spine/coink.webp` | موارد — صور | 83,046 |
| `coink_cowboy_hex.webp` | webp | `assets/match3battle/monsters/coink_cowboy/coink_cowboy_hex.webp` | موارد — صور | 9,056 |
| `coink_cowboy_popup.webp` | webp | `assets/match3battle/monsters/coink_cowboy/coink_cowboy_popup.webp` | موارد — صور | 55,844 |
| `coink_cowboy_static.webp` | webp | `assets/match3battle/monsters/coink_cowboy/coink_cowboy_static.webp` | موارد — صور | 34,660 |
| `coink_cowboy.webp` | webp | `assets/match3battle/monsters/coink_cowboy/spine/coink_cowboy.webp` | موارد — صور | 82,458 |
| `crescemoth_static.webp` | webp | `assets/match3battle/monsters/crescemoth/crescemoth_static.webp` | موارد — صور | 63,950 |
| `crescemoth.webp` | webp | `assets/match3battle/monsters/crescemoth/spine/crescemoth.webp` | موارد — صور | 153,222 |
| `crescemoth_rosequartz_static.webp` | webp | `assets/match3battle/monsters/crescemoth_rosequartz/crescemoth_rosequartz_static.webp` | موارد — صور | 68,688 |
| `crescemoth_rosequartz.webp` | webp | `assets/match3battle/monsters/crescemoth_rosequartz/spine/crescemoth_rosequartz.webp` | موارد — صور | 154,606 |
| `criminook_hex.webp` | webp | `assets/match3battle/monsters/criminook/criminook_hex.webp` | موارد — صور | 6,030 |
| `criminook_popup.webp` | webp | `assets/match3battle/monsters/criminook/criminook_popup.webp` | موارد — صور | 27,832 |
| `criminook_static.webp` | webp | `assets/match3battle/monsters/criminook/criminook_static.webp` | موارد — صور | 16,680 |
| `criminook_greench_hex.webp` | webp | `assets/match3battle/monsters/criminook_greench/criminook_greench_hex.webp` | موارد — صور | 9,518 |
| `criminook_greench_popup.webp` | webp | `assets/match3battle/monsters/criminook_greench/criminook_greench_popup.webp` | موارد — صور | 55,472 |
| `criminook_greench_static.webp` | webp | `assets/match3battle/monsters/criminook_greench/criminook_greench_static.webp` | موارد — صور | 45,786 |
| `criminook_greench.webp` | webp | `assets/match3battle/monsters/criminook_greench/spine/criminook_greench.webp` | موارد — صور | 63,940 |
| `djpuff_static.webp` | webp | `assets/match3battle/monsters/djpuff/djpuff_static.webp` | موارد — صور | 70,938 |
| `djpuff.webp` | webp | `assets/match3battle/monsters/djpuff/spine/djpuff.webp` | موارد — صور | 115,726 |
| `doomzy_static.webp` | webp | `assets/match3battle/monsters/doomzy/doomzy_static.webp` | موارد — صور | 59,248 |
| `dreadhoof_static.webp` | webp | `assets/match3battle/monsters/dreadhoof/dreadhoof_static.webp` | موارد — صور | 86,672 |
| `dreadhoof.webp` | webp | `assets/match3battle/monsters/dreadhoof/spine/dreadhoof.webp` | موارد — صور | 263,998 |
| `echomento_static.webp` | webp | `assets/match3battle/monsters/echomento/echomento_static.webp` | موارد — صور | 79,132 |
| `echomento.webp` | webp | `assets/match3battle/monsters/echomento/spine/echomento.webp` | موارد — صور | 81,800 |
| `echomori_hex.webp` | webp | `assets/match3battle/monsters/echomori/echomori_hex.webp` | موارد — صور | 9,230 |
| `echomori_popup.webp` | webp | `assets/match3battle/monsters/echomori/echomori_popup.webp` | موارد — صور | 60,766 |
| `echomori_static.webp` | webp | `assets/match3battle/monsters/echomori/echomori_static.webp` | موارد — صور | 30,304 |
| `echomori.webp` | webp | `assets/match3battle/monsters/echomori/spine/echomori.webp` | موارد — صور | 35,842 |
| `eidelf_static.webp` | webp | `assets/match3battle/monsters/eidelf/eidelf_static.webp` | موارد — صور | 29,184 |
| `elescent_hex.webp` | webp | `assets/match3battle/monsters/elescent/elescent_hex.webp` | موارد — صور | 6,974 |
| `elescent_popup.webp` | webp | `assets/match3battle/monsters/elescent/elescent_popup.webp` | موارد — صور | 31,598 |
| `elescent_static.webp` | webp | `assets/match3battle/monsters/elescent/elescent_static.webp` | موارد — صور | 22,726 |
| `elescent_dreamy_hex.webp` | webp | `assets/match3battle/monsters/elescent_dreamy/elescent_dreamy_hex.webp` | موارد — صور | 7,136 |
| `elescent_dreamy_popup.webp` | webp | `assets/match3battle/monsters/elescent_dreamy/elescent_dreamy_popup.webp` | موارد — صور | 38,306 |
| `elescent_dreamy_static.webp` | webp | `assets/match3battle/monsters/elescent_dreamy/elescent_dreamy_static.webp` | موارد — صور | 20,078 |
| `elfini_hex.webp` | webp | `assets/match3battle/monsters/elfini/elfini_hex.webp` | موارد — صور | 6,976 |
| `elfini_popup.webp` | webp | `assets/match3battle/monsters/elfini/elfini_popup.webp` | موارد — صور | 28,874 |
| `elfini_static.webp` | webp | `assets/match3battle/monsters/elfini/elfini_static.webp` | موارد — صور | 19,704 |
| `fawnling_hex.webp` | webp | `assets/match3battle/monsters/fawnling/fawnling_hex.webp` | موارد — صور | 9,554 |
| `fawnling_popup.webp` | webp | `assets/match3battle/monsters/fawnling/fawnling_popup.webp` | موارد — صور | 57,122 |
| `fawnling_static.webp` | webp | `assets/match3battle/monsters/fawnling/fawnling_static.webp` | موارد — صور | 39,262 |
| `fawnling.webp` | webp | `assets/match3battle/monsters/fawnling/spine/fawnling.webp` | موارد — صور | 121,884 |
| `ferobite_hex.webp` | webp | `assets/match3battle/monsters/ferobite/ferobite_hex.webp` | موارد — صور | 6,896 |
| `ferobite_popup.webp` | webp | `assets/match3battle/monsters/ferobite/ferobite_popup.webp` | موارد — صور | 31,404 |
| `ferobite_static.webp` | webp | `assets/match3battle/monsters/ferobite/ferobite_static.webp` | موارد — صور | 20,082 |
| `flambagant_static.webp` | webp | `assets/match3battle/monsters/flambagant/flambagant_static.webp` | موارد — صور | 32,708 |
| `flambagant_prism_static.webp` | webp | `assets/match3battle/monsters/flambagant_prism/flambagant_prism_static.webp` | موارد — صور | 35,766 |
| `frosthart_static.webp` | webp | `assets/match3battle/monsters/frosthart/frosthart_static.webp` | موارد — صور | 141,502 |
| `frosthart.webp` | webp | `assets/match3battle/monsters/frosthart/spine/frosthart.webp` | موارد — صور | 369,334 |
| `frostoyle_static.webp` | webp | `assets/match3battle/monsters/frostoyle/frostoyle_static.webp` | موارد — صور | 68,212 |
| `fursway_static.webp` | webp | `assets/match3battle/monsters/fursway/fursway_static.webp` | موارد — صور | 40,138 |
| `garbaric_static.webp` | webp | `assets/match3battle/monsters/garbaric/garbaric_static.webp` | موارد — صور | 61,642 |
| `garbaric_shadow_static.webp` | webp | `assets/match3battle/monsters/garbaric_shadow/garbaric_shadow_static.webp` | موارد — صور | 62,360 |
| `gargice_hex.webp` | webp | `assets/match3battle/monsters/gargice/gargice_hex.webp` | موارد — صور | 9,586 |
| `gargice_popup.webp` | webp | `assets/match3battle/monsters/gargice/gargice_popup.webp` | موارد — صور | 51,036 |
| `gargice_static.webp` | webp | `assets/match3battle/monsters/gargice/gargice_static.webp` | موارد — صور | 31,946 |
| `gleamur_static.webp` | webp | `assets/match3battle/monsters/gleamur/gleamur_static.webp` | موارد — صور | 46,480 |
| `gleamur_astro_static.webp` | webp | `assets/match3battle/monsters/gleamur_astro/gleamur_astro_static.webp` | موارد — صور | 48,998 |
| `glowzard_hex.webp` | webp | `assets/match3battle/monsters/glowzard/glowzard_hex.webp` | موارد — صور | 6,996 |
| `glowzard_popup.webp` | webp | `assets/match3battle/monsters/glowzard/glowzard_popup.webp` | موارد — صور | 33,940 |
| `glowzard_static.webp` | webp | `assets/match3battle/monsters/glowzard/glowzard_static.webp` | موارد — صور | 17,678 |
| `glowzard_darkops_hex.webp` | webp | `assets/match3battle/monsters/glowzard_darkops/glowzard_darkops_hex.webp` | موارد — صور | 6,534 |
| `glowzard_darkops_popup.webp` | webp | `assets/match3battle/monsters/glowzard_darkops/glowzard_darkops_popup.webp` | موارد — صور | 33,646 |
| `glowzard_darkops_static.webp` | webp | `assets/match3battle/monsters/glowzard_darkops/glowzard_darkops_static.webp` | موارد — صور | 15,190 |
| `gr1ff-0n_static.webp` | webp | `assets/match3battle/monsters/gr1ff-0n/gr1ff-0n_static.webp` | موارد — صور | 66,626 |
| `gr1ff-0n.webp` | webp | `assets/match3battle/monsters/gr1ff-0n/spine/gr1ff-0n.webp` | موارد — صور | 94,750 |
| `gr1ff-0n_cobalt_static.webp` | webp | `assets/match3battle/monsters/gr1ff-0n_cobalt/gr1ff-0n_cobalt_static.webp` | موارد — صور | 126,520 |
| `gr1ff-0n_cobalt.webp` | webp | `assets/match3battle/monsters/gr1ff-0n_cobalt/spine/gr1ff-0n_cobalt.webp` | موارد — صور | 206,964 |
| `gr1ff-e_hex.webp` | webp | `assets/match3battle/monsters/gr1ff-e/gr1ff-e_hex.webp` | موارد — صور | 11,548 |
| `gr1ff-e_popup.webp` | webp | `assets/match3battle/monsters/gr1ff-e/gr1ff-e_popup.webp` | موارد — صور | 51,246 |
| `gr1ff-e_static.webp` | webp | `assets/match3battle/monsters/gr1ff-e/gr1ff-e_static.webp` | موارد — صور | 42,970 |
| `gr1ff-e.webp` | webp | `assets/match3battle/monsters/gr1ff-e/spine/gr1ff-e.webp` | موارد — صور | 81,102 |
| `gr1ff-e_cobalt_hex.webp` | webp | `assets/match3battle/monsters/gr1ff-e_cobalt/gr1ff-e_cobalt_hex.webp` | موارد — صور | 20,578 |
| `gr1ff-e_cobalt_popup.webp` | webp | `assets/match3battle/monsters/gr1ff-e_cobalt/gr1ff-e_cobalt_popup.webp` | موارد — صور | 62,476 |
| `gr1ff-e_cobalt_static.webp` | webp | `assets/match3battle/monsters/gr1ff-e_cobalt/gr1ff-e_cobalt_static.webp` | موارد — صور | 77,208 |
| `gr1ff-e_cobalt.webp` | webp | `assets/match3battle/monsters/gr1ff-e_cobalt/spine/gr1ff-e_cobalt.webp` | موارد — صور | 95,412 |
| `gravetiery_hex.webp` | webp | `assets/match3battle/monsters/gravetiery/gravetiery_hex.webp` | موارد — صور | 7,344 |
| `gravetiery_popup.webp` | webp | `assets/match3battle/monsters/gravetiery/gravetiery_popup.webp` | موارد — صور | 30,988 |
| `gravetiery_static.webp` | webp | `assets/match3battle/monsters/gravetiery/gravetiery_static.webp` | موارد — صور | 22,876 |
| `grumchum_hex.webp` | webp | `assets/match3battle/monsters/grumchum/grumchum_hex.webp` | موارد — صور | 8,060 |
| `grumchum_popup.webp` | webp | `assets/match3battle/monsters/grumchum/grumchum_popup.webp` | موارد — صور | 39,212 |
| `grumchum_static.webp` | webp | `assets/match3battle/monsters/grumchum/grumchum_static.webp` | موارد — صور | 22,944 |
| `grumchum_shadow_hex.webp` | webp | `assets/match3battle/monsters/grumchum_shadow/grumchum_shadow_hex.webp` | موارد — صور | 8,428 |
| `grumchum_shadow_popup.webp` | webp | `assets/match3battle/monsters/grumchum_shadow/grumchum_shadow_popup.webp` | موارد — صور | 40,234 |
| `grumchum_shadow_static.webp` | webp | `assets/match3battle/monsters/grumchum_shadow/grumchum_shadow_static.webp` | موارد — صور | 24,306 |
| `habibun_static.webp` | webp | `assets/match3battle/monsters/habibun/habibun_static.webp` | موارد — صور | 33,606 |
| `habibun_wedding_static.webp` | webp | `assets/match3battle/monsters/habibun_wedding/habibun_wedding_static.webp` | موارد — صور | 35,134 |
| `habibun_wedding.webp` | webp | `assets/match3battle/monsters/habibun_wedding/spine/habibun_wedding.webp` | موارد — صور | 66,452 |
| `harebomb_static.webp` | webp | `assets/match3battle/monsters/harebomb/harebomb_static.webp` | موارد — صور | 45,486 |
| `harebomb.webp` | webp | `assets/match3battle/monsters/harebomb/spine/harebomb.webp` | موارد — صور | 202,774 |
| `hellkid_hex.webp` | webp | `assets/match3battle/monsters/hellkid/hellkid_hex.webp` | موارد — صور | 10,038 |
| `hellkid_popup.webp` | webp | `assets/match3battle/monsters/hellkid/hellkid_popup.webp` | موارد — صور | 68,262 |
| `hellkid_static.webp` | webp | `assets/match3battle/monsters/hellkid/hellkid_static.webp` | موارد — صور | 40,724 |
| `hellkid.webp` | webp | `assets/match3battle/monsters/hellkid/spine/hellkid.webp` | موارد — صور | 170,770 |
| `hogsworth_static.webp` | webp | `assets/match3battle/monsters/hogsworth/hogsworth_static.webp` | موارد — صور | 73,002 |
| `hogsworth.webp` | webp | `assets/match3battle/monsters/hogsworth/spine/hogsworth.webp` | موارد — صور | 162,106 |
| `hogsworth_cowboy_static.webp` | webp | `assets/match3battle/monsters/hogsworth_cowboy/hogsworth_cowboy_static.webp` | موارد — صور | 71,474 |
| `hogsworth_cowboy.webp` | webp | `assets/match3battle/monsters/hogsworth_cowboy/spine/hogsworth_cowboy.webp` | موارد — صور | 113,098 |
| `hothoof_hex.webp` | webp | `assets/match3battle/monsters/hothoof/hothoof_hex.webp` | موارد — صور | 7,052 |
| `hothoof_popup.webp` | webp | `assets/match3battle/monsters/hothoof/hothoof_popup.webp` | موارد — صور | 54,446 |
| `hothoof_static.webp` | webp | `assets/match3battle/monsters/hothoof/hothoof_static.webp` | موارد — صور | 31,526 |
| `hothoof.webp` | webp | `assets/match3battle/monsters/hothoof/spine/hothoof.webp` | موارد — صور | 210,626 |
| `inknight_static.webp` | webp | `assets/match3battle/monsters/inknight/inknight_static.webp` | موارد — صور | 58,972 |
| `inknight.webp` | webp | `assets/match3battle/monsters/inknight/spine/inknight.webp` | موارد — صور | 111,998 |
| `inknight_prism_static.webp` | webp | `assets/match3battle/monsters/inknight_prism/inknight_prism_static.webp` | موارد — صور | 80,976 |
| `inknight_prism.webp` | webp | `assets/match3battle/monsters/inknight_prism/spine/inknight_prism.webp` | موارد — صور | 125,866 |
| `karaggon_static.webp` | webp | `assets/match3battle/monsters/karaggon/karaggon_static.webp` | موارد — صور | 31,042 |
| `karaggon_hockey_static.webp` | webp | `assets/match3battle/monsters/karaggon_hockey/karaggon_hockey_static.webp` | موارد — صور | 45,098 |
| `karaggon_waverider_static.webp` | webp | `assets/match3battle/monsters/karaggon_waverider/karaggon_waverider_static.webp` | موارد — صور | 117,532 |
| `karaggon_waverider.webp` | webp | `assets/match3battle/monsters/karaggon_waverider/spine/karaggon_waverider.webp` | موارد — صور | 155,942 |
| `kittea_hex.webp` | webp | `assets/match3battle/monsters/kittea/kittea_hex.webp` | موارد — صور | 10,972 |
| `kittea_popup.webp` | webp | `assets/match3battle/monsters/kittea/kittea_popup.webp` | موارد — صور | 43,972 |
| `kittea_static.webp` | webp | `assets/match3battle/monsters/kittea/kittea_static.webp` | موارد — صور | 34,620 |
| `kittea_prism_hex.webp` | webp | `assets/match3battle/monsters/kittea_prism/kittea_prism_hex.webp` | موارد — صور | 11,684 |
| `kittea_prism_popup.webp` | webp | `assets/match3battle/monsters/kittea_prism/kittea_prism_popup.webp` | موارد — صور | 53,654 |
| `kittea_prism_static.webp` | webp | `assets/match3battle/monsters/kittea_prism/kittea_prism_static.webp` | موارد — صور | 40,716 |
| `kyuubi_static.webp` | webp | `assets/match3battle/monsters/kyuubi/kyuubi_static.webp` | موارد — صور | 88,940 |
| `kyuubi.webp` | webp | `assets/match3battle/monsters/kyuubi/spine/kyuubi.webp` | موارد — صور | 171,096 |
| `kyuubi_sakura_static.webp` | webp | `assets/match3battle/monsters/kyuubi_sakura/kyuubi_sakura_static.webp` | موارد — صور | 89,842 |
| `kyuubi_sakura.webp` | webp | `assets/match3battle/monsters/kyuubi_sakura/spine/kyuubi_sakura.webp` | موارد — صور | 173,972 |
| `lavasteed_static.webp` | webp | `assets/match3battle/monsters/lavasteed/lavasteed_static.webp` | موارد — صور | 77,108 |
| `lavasteed.webp` | webp | `assets/match3battle/monsters/lavasteed/spine/lavasteed.webp` | موارد — صور | 317,626 |
| `lilabaa_hex.webp` | webp | `assets/match3battle/monsters/lilabaa/lilabaa_hex.webp` | موارد — صور | 7,882 |
| `lilabaa_popup.webp` | webp | `assets/match3battle/monsters/lilabaa/lilabaa_popup.webp` | موارد — صور | 44,602 |
| `lilabaa_static.webp` | webp | `assets/match3battle/monsters/lilabaa/lilabaa_static.webp` | موارد — صور | 24,044 |
| `lilabaa_oracle_hex.webp` | webp | `assets/match3battle/monsters/lilabaa_oracle/lilabaa_oracle_hex.webp` | موارد — صور | 11,558 |
| `lilabaa_oracle_popup.webp` | webp | `assets/match3battle/monsters/lilabaa_oracle/lilabaa_oracle_popup.webp` | موارد — صور | 67,230 |
| `lilabaa_oracle_static.webp` | webp | `assets/match3battle/monsters/lilabaa_oracle/lilabaa_oracle_static.webp` | موارد — صور | 64,928 |
| `lilabaa_oracle.webp` | webp | `assets/match3battle/monsters/lilabaa_oracle/spine/lilabaa_oracle.webp` | موارد — صور | 109,974 |
| `lulabaa_static.webp` | webp | `assets/match3battle/monsters/lulabaa/lulabaa_static.webp` | موارد — صور | 41,928 |
| `lulabaa_oracle_static.webp` | webp | `assets/match3battle/monsters/lulabaa_oracle/lulabaa_oracle_static.webp` | موارد — صور | 85,774 |
| `lulabaa_oracle.webp` | webp | `assets/match3battle/monsters/lulabaa_oracle/spine/lulabaa_oracle.webp` | موارد — صور | 191,554 |
| `lunarva_hex.webp` | webp | `assets/match3battle/monsters/lunarva/lunarva_hex.webp` | موارد — صور | 7,982 |
| `lunarva_popup.webp` | webp | `assets/match3battle/monsters/lunarva/lunarva_popup.webp` | موارد — صور | 52,706 |
| `lunarva_static.webp` | webp | `assets/match3battle/monsters/lunarva/lunarva_static.webp` | موارد — صور | 20,226 |
| `lunarva.webp` | webp | `assets/match3battle/monsters/lunarva/spine/lunarva.webp` | موارد — صور | 48,944 |
| `lunarva_rosequartz_hex.webp` | webp | `assets/match3battle/monsters/lunarva_rosequartz/lunarva_rosequartz_hex.webp` | موارد — صور | 8,730 |
| `lunarva_rosequartz_popup.webp` | webp | `assets/match3battle/monsters/lunarva_rosequartz/lunarva_rosequartz_popup.webp` | موارد — صور | 56,042 |
| `lunarva_rosequartz_static.webp` | webp | `assets/match3battle/monsters/lunarva_rosequartz/lunarva_rosequartz_static.webp` | موارد — صور | 22,890 |
| `lunarva_rosequartz.webp` | webp | `assets/match3battle/monsters/lunarva_rosequartz/spine/lunarva_rosequartz.webp` | موارد — صور | 51,036 |
| `lynix_hex.webp` | webp | `assets/match3battle/monsters/lynix/lynix_hex.webp` | موارد — صور | 8,944 |
| `lynix_popup.webp` | webp | `assets/match3battle/monsters/lynix/lynix_popup.webp` | موارد — صور | 54,720 |
| `lynix_static.webp` | webp | `assets/match3battle/monsters/lynix/lynix_static.webp` | موارد — صور | 80,240 |
| `lynix.webp` | webp | `assets/match3battle/monsters/lynix/spine/lynix.webp` | موارد — صور | 180,856 |
| `lynix_horangi_hex.webp` | webp | `assets/match3battle/monsters/lynix_horangi/lynix_horangi_hex.webp` | موارد — صور | 10,882 |
| `lynix_horangi_popup.webp` | webp | `assets/match3battle/monsters/lynix_horangi/lynix_horangi_popup.webp` | موارد — صور | 65,278 |
| `lynix_horangi_static.webp` | webp | `assets/match3battle/monsters/lynix_horangi/lynix_horangi_static.webp` | موارد — صور | 93,334 |
| `lynix_horangi.webp` | webp | `assets/match3battle/monsters/lynix_horangi/spine/lynix_horangi.webp` | موارد — صور | 191,858 |
| `maboobun_static.webp` | webp | `assets/match3battle/monsters/maboobun/maboobun_static.webp` | موارد — صور | 37,176 |
| `maboobun_wedding_static.webp` | webp | `assets/match3battle/monsters/maboobun_wedding/maboobun_wedding_static.webp` | موارد — صور | 58,678 |
| `maboobun_wedding.webp` | webp | `assets/match3battle/monsters/maboobun_wedding/spine/maboobun_wedding.webp` | موارد — صور | 112,008 |
| `madambrella_static.webp` | webp | `assets/match3battle/monsters/madambrella/madambrella_static.webp` | موارد — صور | 41,374 |
| `madambrella.webp` | webp | `assets/match3battle/monsters/madambrella/spine/madambrella.webp` | موارد — صور | 111,590 |
| `madambrella_seamaiden_static.webp` | webp | `assets/match3battle/monsters/madambrella_seamaiden/madambrella_seamaiden_static.webp` | موارد — صور | 73,474 |
| `madambrella_seamaiden.webp` | webp | `assets/match3battle/monsters/madambrella_seamaiden/spine/madambrella_seamaiden.webp` | موارد — صور | 126,964 |
| `magnooki_static.webp` | webp | `assets/match3battle/monsters/magnooki/magnooki_static.webp` | موارد — صور | 57,424 |
| `magnooki_shadow_static.webp` | webp | `assets/match3battle/monsters/magnooki_shadow/magnooki_shadow_static.webp` | موارد — صور | 54,680 |
| `mcjiggle_hex.webp` | webp | `assets/match3battle/monsters/mcjiggle/mcjiggle_hex.webp` | موارد — صور | 8,122 |
| `mcjiggle_popup.webp` | webp | `assets/match3battle/monsters/mcjiggle/mcjiggle_popup.webp` | موارد — صور | 53,138 |
| `mcjiggle_static.webp` | webp | `assets/match3battle/monsters/mcjiggle/mcjiggle_static.webp` | موارد — صور | 30,830 |
| `mcjiggle.webp` | webp | `assets/match3battle/monsters/mcjiggle/spine/mcjiggle.webp` | موارد — صور | 44,356 |
| `mirrage_static.webp` | webp | `assets/match3battle/monsters/mirrage/mirrage_static.webp` | موارد — صور | 104,326 |
| `mirrage.webp` | webp | `assets/match3battle/monsters/mirrage/spine/mirrage.webp` | موارد — صور | 199,404 |
| `mirrip_hex.webp` | webp | `assets/match3battle/monsters/mirrip/mirrip_hex.webp` | موارد — صور | 11,420 |
| `mirrip_popup.webp` | webp | `assets/match3battle/monsters/mirrip/mirrip_popup.webp` | موارد — صور | 64,030 |
| `mirrip_static.webp` | webp | `assets/match3battle/monsters/mirrip/mirrip_static.webp` | موارد — صور | 29,840 |
| `mirrip.webp` | webp | `assets/match3battle/monsters/mirrip/spine/mirrip.webp` | موارد — صور | 80,516 |
| `missbrella_hex.webp` | webp | `assets/match3battle/monsters/missbrella/missbrella_hex.webp` | موارد — صور | 8,156 |
| `missbrella_popup.webp` | webp | `assets/match3battle/monsters/missbrella/missbrella_popup.webp` | موارد — صور | 36,386 |
| `missbrella_static.webp` | webp | `assets/match3battle/monsters/missbrella/missbrella_static.webp` | موارد — صور | 26,474 |
| `missbrella.webp` | webp | `assets/match3battle/monsters/missbrella/spine/missbrella.webp` | موارد — صور | 131,080 |
| `missbrella_seamaiden_hex.webp` | webp | `assets/match3battle/monsters/missbrella_seamaiden/missbrella_seamaiden_hex.webp` | موارد — صور | 11,668 |
| `missbrella_seamaiden_popup.webp` | webp | `assets/match3battle/monsters/missbrella_seamaiden/missbrella_seamaiden_popup.webp` | موارد — صور | 60,758 |
| `missbrella_seamaiden_static.webp` | webp | `assets/match3battle/monsters/missbrella_seamaiden/missbrella_seamaiden_static.webp` | موارد — صور | 47,662 |
| `missbrella_seamaiden.webp` | webp | `assets/match3battle/monsters/missbrella_seamaiden/spine/missbrella_seamaiden.webp` | موارد — صور | 47,076 |
| `moodenga_hex.webp` | webp | `assets/match3battle/monsters/moodenga/moodenga_hex.webp` | موارد — صور | 7,674 |
| `moodenga_popup.webp` | webp | `assets/match3battle/monsters/moodenga/moodenga_popup.webp` | موارد — صور | 42,942 |
| `moodenga_static.webp` | webp | `assets/match3battle/monsters/moodenga/moodenga_static.webp` | موارد — صور | 20,614 |
| `moodenga.webp` | webp | `assets/match3battle/monsters/moodenga/spine/moodenga.webp` | موارد — صور | 83,250 |
| `moodenga_melonpan_hex.webp` | webp | `assets/match3battle/monsters/moodenga_melonpan/moodenga_melonpan_hex.webp` | موارد — صور | 8,756 |
| `moodenga_melonpan_popup.webp` | webp | `assets/match3battle/monsters/moodenga_melonpan/moodenga_melonpan_popup.webp` | موارد — صور | 45,074 |
| `moodenga_melonpan_static.webp` | webp | `assets/match3battle/monsters/moodenga_melonpan/moodenga_melonpan_static.webp` | موارد — صور | 25,982 |
| `moodenga_melonpan.webp` | webp | `assets/match3battle/monsters/moodenga_melonpan/spine/moodenga_melonpan.webp` | موارد — صور | 97,138 |
| `mootabak_static.webp` | webp | `assets/match3battle/monsters/mootabak/mootabak_static.webp` | موارد — صور | 54,558 |
| `mootabak.webp` | webp | `assets/match3battle/monsters/mootabak/spine/mootabak.webp` | موارد — صور | 93,746 |
| `mootabak_melonpan_static.webp` | webp | `assets/match3battle/monsters/mootabak_melonpan/mootabak_melonpan_static.webp` | موارد — صور | 56,520 |
| `mootabak_melonpan.webp` | webp | `assets/match3battle/monsters/mootabak_melonpan/spine/mootabak_melonpan.webp` | موارد — صور | 115,410 |
| `mouskrow_hex.webp` | webp | `assets/match3battle/monsters/mouskrow/mouskrow_hex.webp` | موارد — صور | 6,580 |
| `mouskrow_popup.webp` | webp | `assets/match3battle/monsters/mouskrow/mouskrow_popup.webp` | موارد — صور | 39,890 |
| `mouskrow_static.webp` | webp | `assets/match3battle/monsters/mouskrow/mouskrow_static.webp` | موارد — صور | 18,554 |
| `mouskrow_coral_hex.webp` | webp | `assets/match3battle/monsters/mouskrow_coral/mouskrow_coral_hex.webp` | موارد — صور | 9,084 |
| `mouskrow_coral_popup.webp` | webp | `assets/match3battle/monsters/mouskrow_coral/mouskrow_coral_popup.webp` | موارد — صور | 53,488 |
| `mouskrow_coral_static.webp` | webp | `assets/match3battle/monsters/mouskrow_coral/mouskrow_coral_static.webp` | موارد — صور | 47,998 |
| `mouskrow_coral.webp` | webp | `assets/match3battle/monsters/mouskrow_coral/spine/mouskrow_coral.webp` | موارد — صور | 57,542 |
| `mousummit_static.webp` | webp | `assets/match3battle/monsters/mousummit/mousummit_static.webp` | موارد — صور | 50,460 |
| `mousummit_coral_static.webp` | webp | `assets/match3battle/monsters/mousummit_coral/mousummit_coral_static.webp` | موارد — صور | 69,436 |
| `mousummit_coral.webp` | webp | `assets/match3battle/monsters/mousummit_coral/spine/mousummit_coral.webp` | موارد — صور | 148,120 |
| `myubi_hex.webp` | webp | `assets/match3battle/monsters/myubi/myubi_hex.webp` | موارد — صور | 9,998 |
| `myubi_popup.webp` | webp | `assets/match3battle/monsters/myubi/myubi_popup.webp` | موارد — صور | 60,966 |
| `myubi_static.webp` | webp | `assets/match3battle/monsters/myubi/myubi_static.webp` | موارد — صور | 33,238 |
| `myubi.webp` | webp | `assets/match3battle/monsters/myubi/spine/myubi.webp` | موارد — صور | 87,040 |
| `myubi_sakura_hex.webp` | webp | `assets/match3battle/monsters/myubi_sakura/myubi_sakura_hex.webp` | موارد — صور | 9,998 |
| `myubi_sakura_popup.webp` | webp | `assets/match3battle/monsters/myubi_sakura/myubi_sakura_popup.webp` | موارد — صور | 61,722 |
| `myubi_sakura_static.webp` | webp | `assets/match3battle/monsters/myubi_sakura/myubi_sakura_static.webp` | موارد — صور | 34,172 |
| `myubi_sakura.webp` | webp | `assets/match3battle/monsters/myubi_sakura/spine/myubi_sakura.webp` | موارد — صور | 87,764 |
| `neblin_hex.webp` | webp | `assets/match3battle/monsters/neblin/neblin_hex.webp` | موارد — صور | 10,010 |
| `neblin_popup.webp` | webp | `assets/match3battle/monsters/neblin/neblin_popup.webp` | موارد — صور | 80,528 |
| `neblin_static.webp` | webp | `assets/match3battle/monsters/neblin/neblin_static.webp` | موارد — صور | 39,674 |
| `neblin.webp` | webp | `assets/match3battle/monsters/neblin/spine/neblin.webp` | موارد — صور | 70,500 |
| `nebulos_static.webp` | webp | `assets/match3battle/monsters/nebulos/nebulos_static.webp` | موارد — صور | 120,572 |
| `nebulos.webp` | webp | `assets/match3battle/monsters/nebulos/spine/nebulos.webp` | موارد — صور | 349,842 |
| `necrogeist_static.webp` | webp | `assets/match3battle/monsters/necrogeist/necrogeist_static.webp` | موارد — صور | 44,054 |
| `nerverack_hex.webp` | webp | `assets/match3battle/monsters/nerverack/nerverack_hex.webp` | موارد — صور | 5,518 |
| `nerverack_popup.webp` | webp | `assets/match3battle/monsters/nerverack/nerverack_popup.webp` | موارد — صور | 30,160 |
| `nerverack_static.webp` | webp | `assets/match3battle/monsters/nerverack/nerverack_static.webp` | موارد — صور | 20,682 |
| `nerverack_prism_hex.webp` | webp | `assets/match3battle/monsters/nerverack_prism/nerverack_prism_hex.webp` | موارد — صور | 9,764 |
| `nerverack_prism_popup.webp` | webp | `assets/match3battle/monsters/nerverack_prism/nerverack_prism_popup.webp` | موارد — صور | 73,318 |
| `nerverack_prism_static.webp` | webp | `assets/match3battle/monsters/nerverack_prism/nerverack_prism_static.webp` | موارد — صور | 51,330 |
| `nerverack_prism.webp` | webp | `assets/match3battle/monsters/nerverack_prism/spine/nerverack_prism.webp` | موارد — صور | 194,594 |
| `next_monster.webp` | webp | `assets/match3battle/monsters/next_monster.webp` | موارد — صور | 2,940 |
| `noctynx_static.webp` | webp | `assets/match3battle/monsters/noctynx/noctynx_static.webp` | موارد — صور | 123,354 |
| `noctynx.webp` | webp | `assets/match3battle/monsters/noctynx/spine/noctynx.webp` | موارد — صور | 297,394 |
| `noctynx_horangi_static.webp` | webp | `assets/match3battle/monsters/noctynx_horangi/noctynx_horangi_static.webp` | موارد — صور | 139,448 |
| `noctynx_horangi.webp` | webp | `assets/match3battle/monsters/noctynx_horangi/spine/noctynx_horangi.webp` | موارد — صور | 322,086 |
| `nosferax_hex.webp` | webp | `assets/match3battle/monsters/nosferax/nosferax_hex.webp` | موارد — صور | 8,916 |
| `nosferax_popup.webp` | webp | `assets/match3battle/monsters/nosferax/nosferax_popup.webp` | موارد — صور | 54,334 |
| `nosferax_static.webp` | webp | `assets/match3battle/monsters/nosferax/nosferax_static.webp` | موارد — صور | 35,206 |
| `nosferax.webp` | webp | `assets/match3battle/monsters/nosferax/spine/nosferax.webp` | موارد — صور | 128,154 |
| `nosfyretu_static.webp` | webp | `assets/match3battle/monsters/nosfyretu/nosfyretu_static.webp` | موارد — صور | 79,418 |
| `nosfyretu.webp` | webp | `assets/match3battle/monsters/nosfyretu/spine/nosfyretu.webp` | موارد — صور | 211,256 |
| `ozzy_hex.webp` | webp | `assets/match3battle/monsters/ozzy/ozzy_hex.webp` | موارد — صور | 9,594 |
| `ozzy_popup.webp` | webp | `assets/match3battle/monsters/ozzy/ozzy_popup.webp` | موارد — صور | 48,310 |
| `ozzy_static.webp` | webp | `assets/match3battle/monsters/ozzy/ozzy_static.webp` | موارد — صور | 23,172 |
| `pelijet_hex.webp` | webp | `assets/match3battle/monsters/pelijet/pelijet_hex.webp` | موارد — صور | 7,556 |
| `pelijet_popup.webp` | webp | `assets/match3battle/monsters/pelijet/pelijet_popup.webp` | موارد — صور | 52,728 |
| `pelijet_static.webp` | webp | `assets/match3battle/monsters/pelijet/pelijet_static.webp` | موارد — صور | 20,130 |
| `pelijet_garuda_hex.webp` | webp | `assets/match3battle/monsters/pelijet_garuda/pelijet_garuda_hex.webp` | موارد — صور | 10,366 |
| `pelijet_garuda_popup.webp` | webp | `assets/match3battle/monsters/pelijet_garuda/pelijet_garuda_popup.webp` | موارد — صور | 70,110 |
| `pelijet_garuda_static.webp` | webp | `assets/match3battle/monsters/pelijet_garuda/pelijet_garuda_static.webp` | موارد — صور | 28,276 |
| `pelijet_garuda.webp` | webp | `assets/match3battle/monsters/pelijet_garuda/spine/pelijet_garuda.webp` | موارد — صور | 54,898 |
| `pelijet_witch_hex.webp` | webp | `assets/match3battle/monsters/pelijet_witch/pelijet_witch_hex.webp` | موارد — صور | 8,210 |
| `pelijet_witch_popup.webp` | webp | `assets/match3battle/monsters/pelijet_witch/pelijet_witch_popup.webp` | موارد — صور | 57,634 |
| `pelijet_witch_static.webp` | webp | `assets/match3battle/monsters/pelijet_witch/pelijet_witch_static.webp` | موارد — صور | 20,794 |
| `petirex_hex.webp` | webp | `assets/match3battle/monsters/petirex/petirex_hex.webp` | موارد — صور | 8,376 |
| `petirex_popup.webp` | webp | `assets/match3battle/monsters/petirex/petirex_popup.webp` | موارد — صور | 36,716 |
| `petirex_static.webp` | webp | `assets/match3battle/monsters/petirex/petirex_static.webp` | موارد — صور | 20,758 |
| `petirex_bowshi_hex.webp` | webp | `assets/match3battle/monsters/petirex_bowshi/petirex_bowshi_hex.webp` | موارد — صور | 7,230 |
| `petirex_bowshi_popup.webp` | webp | `assets/match3battle/monsters/petirex_bowshi/petirex_bowshi_popup.webp` | موارد — صور | 38,308 |
| `petirex_bowshi_static.webp` | webp | `assets/match3battle/monsters/petirex_bowshi/petirex_bowshi_static.webp` | موارد — صور | 18,540 |
| `petirex_bowshi.webp` | webp | `assets/match3battle/monsters/petirex_bowshi/spine/petirex_bowshi.webp` | موارد — صور | 60,070 |
| `phirapt_static.webp` | webp | `assets/match3battle/monsters/phirapt/phirapt_static.webp` | موارد — صور | 42,600 |
| `pinathotlada_static.webp` | webp | `assets/match3battle/monsters/pinathotlada/pinathotlada_static.webp` | موارد — صور | 32,806 |
| `pinathotlada_badam_static.webp` | webp | `assets/match3battle/monsters/pinathotlada_badam/pinathotlada_badam_static.webp` | موارد — صور | 29,000 |
| `pinathotlada_badam.webp` | webp | `assets/match3battle/monsters/pinathotlada_badam/spine/pinathotlada_badam.webp` | موارد — صور | 55,710 |
| `purrtea_static.webp` | webp | `assets/match3battle/monsters/purrtea/purrtea_static.webp` | موارد — صور | 49,112 |
| `purrtea_prism_static.webp` | webp | `assets/match3battle/monsters/purrtea_prism/purrtea_prism_static.webp` | موارد — صور | 72,734 |
| `pyrokun_hex.webp` | webp | `assets/match3battle/monsters/pyrokun/pyrokun_hex.webp` | موارد — صور | 8,006 |
| `pyrokun_popup.webp` | webp | `assets/match3battle/monsters/pyrokun/pyrokun_popup.webp` | موارد — صور | 42,770 |
| `pyrokun_static.webp` | webp | `assets/match3battle/monsters/pyrokun/pyrokun_static.webp` | موارد — صور | 22,798 |
| `pyrokun_shadow_hex.webp` | webp | `assets/match3battle/monsters/pyrokun_shadow/pyrokun_shadow_hex.webp` | موارد — صور | 7,928 |
| `pyrokun_shadow_popup.webp` | webp | `assets/match3battle/monsters/pyrokun_shadow/pyrokun_shadow_popup.webp` | موارد — صور | 46,058 |
| `pyrokun_shadow_static.webp` | webp | `assets/match3battle/monsters/pyrokun_shadow/pyrokun_shadow_static.webp` | موارد — صور | 21,602 |
| `radiaze_static.webp` | webp | `assets/match3battle/monsters/radiaze/radiaze_static.webp` | موارد — صور | 40,440 |
| `radiaze_darkops_static.webp` | webp | `assets/match3battle/monsters/radiaze_darkops/radiaze_darkops_static.webp` | موارد — صور | 37,348 |
| `ranzap_static.webp` | webp | `assets/match3battle/monsters/ranzap/ranzap_static.webp` | موارد — صور | 48,888 |
| `ranzap_demiurge_static.webp` | webp | `assets/match3battle/monsters/ranzap_demiurge/ranzap_demiurge_static.webp` | موارد — صور | 86,324 |
| `ranzap_demiurge.webp` | webp | `assets/match3battle/monsters/ranzap_demiurge/spine/ranzap_demiurge.webp` | موارد — صور | 196,770 |
| `rexsaur_static.webp` | webp | `assets/match3battle/monsters/rexsaur/rexsaur_static.webp` | موارد — صور | 40,900 |
| `rexsaur_bowshi_static.webp` | webp | `assets/match3battle/monsters/rexsaur_bowshi/rexsaur_bowshi_static.webp` | موارد — صور | 46,790 |
| `rexsaur_bowshi.webp` | webp | `assets/match3battle/monsters/rexsaur_bowshi/spine/rexsaur_bowshi.webp` | موارد — صور | 84,434 |
| `riffoon_hex.webp` | webp | `assets/match3battle/monsters/riffoon/riffoon_hex.webp` | موارد — صور | 10,182 |
| `riffoon_popup.webp` | webp | `assets/match3battle/monsters/riffoon/riffoon_popup.webp` | موارد — صور | 52,564 |
| `riffoon_static.webp` | webp | `assets/match3battle/monsters/riffoon/riffoon_static.webp` | موارد — صور | 35,796 |
| `riffoon.webp` | webp | `assets/match3battle/monsters/riffoon/spine/riffoon.webp` | موارد — صور | 73,768 |
| `rituki_hex.webp` | webp | `assets/match3battle/monsters/rituki/rituki_hex.webp` | موارد — صور | 9,588 |
| `rituki_popup.webp` | webp | `assets/match3battle/monsters/rituki/rituki_popup.webp` | موارد — صور | 47,638 |
| `rituki_static.webp` | webp | `assets/match3battle/monsters/rituki/rituki_static.webp` | موارد — صور | 29,138 |
| `ritukong_static.webp` | webp | `assets/match3battle/monsters/ritukong/ritukong_static.webp` | موارد — صور | 63,628 |
| `rockoon_static.webp` | webp | `assets/match3battle/monsters/rockoon/rockoon_static.webp` | موارد — صور | 68,546 |
| `rockoon.webp` | webp | `assets/match3battle/monsters/rockoon/spine/rockoon.webp` | موارد — صور | 193,066 |
| `sahibun_hex.webp` | webp | `assets/match3battle/monsters/sahibun/sahibun_hex.webp` | موارد — صور | 6,914 |
| `sahibun_popup.webp` | webp | `assets/match3battle/monsters/sahibun/sahibun_popup.webp` | موارد — صور | 44,948 |
| `sahibun_static.webp` | webp | `assets/match3battle/monsters/sahibun/sahibun_static.webp` | موارد — صور | 22,394 |
| `sahibun_wedding_hex.webp` | webp | `assets/match3battle/monsters/sahibun_wedding/sahibun_wedding_hex.webp` | موارد — صور | 10,508 |
| `sahibun_wedding_popup.webp` | webp | `assets/match3battle/monsters/sahibun_wedding/sahibun_wedding_popup.webp` | موارد — صور | 57,694 |
| `sahibun_wedding_static.webp` | webp | `assets/match3battle/monsters/sahibun_wedding/sahibun_wedding_static.webp` | موارد — صور | 34,638 |
| `sahibun_wedding.webp` | webp | `assets/match3battle/monsters/sahibun_wedding/spine/sahibun_wedding.webp` | موارد — صور | 74,522 |
| `scoprikon_static.webp` | webp | `assets/match3battle/monsters/scoprikon/scoprikon_static.webp` | موارد — صور | 33,962 |
| `scoprikon_shadow_static.webp` | webp | `assets/match3battle/monsters/scoprikon_shadow/scoprikon_shadow_static.webp` | موارد — صور | 34,766 |
| `sephanix_static.webp` | webp | `assets/match3battle/monsters/sephanix/sephanix_static.webp` | موارد — صور | 70,312 |
| `sephanix_garuda_static.webp` | webp | `assets/match3battle/monsters/sephanix_garuda/sephanix_garuda_static.webp` | موارد — صور | 103,718 |
| `sephanix_garuda.webp` | webp | `assets/match3battle/monsters/sephanix_garuda/spine/sephanix_garuda.webp` | موارد — صور | 162,478 |
| `sephanix_witch_static.webp` | webp | `assets/match3battle/monsters/sephanix_witch/sephanix_witch_static.webp` | موارد — صور | 83,534 |
| `serphina_static.webp` | webp | `assets/match3battle/monsters/serphina/serphina_static.webp` | موارد — صور | 72,674 |
| `shardivore_static.webp` | webp | `assets/match3battle/monsters/shardivore/shardivore_static.webp` | موارد — صور | 45,498 |
| `shardivore_shadow_static.webp` | webp | `assets/match3battle/monsters/shardivore_shadow/shardivore_shadow_static.webp` | موارد — صور | 47,096 |
| `shinopi_hex.webp` | webp | `assets/match3battle/monsters/shinopi/shinopi_hex.webp` | موارد — صور | 11,070 |
| `shinopi_popup.webp` | webp | `assets/match3battle/monsters/shinopi/shinopi_popup.webp` | موارد — صور | 66,168 |
| `shinopi_static.webp` | webp | `assets/match3battle/monsters/shinopi/shinopi_static.webp` | موارد — صور | 36,078 |
| `shinopi.webp` | webp | `assets/match3battle/monsters/shinopi/spine/shinopi.webp` | موارد — صور | 113,580 |
| `shinopi_subzero_hex.webp` | webp | `assets/match3battle/monsters/shinopi_subzero/shinopi_subzero_hex.webp` | موارد — صور | 10,978 |
| `shinopi_subzero_popup.webp` | webp | `assets/match3battle/monsters/shinopi_subzero/shinopi_subzero_popup.webp` | موارد — صور | 67,836 |
| `shinopi_subzero_static.webp` | webp | `assets/match3battle/monsters/shinopi_subzero/shinopi_subzero_static.webp` | موارد — صور | 37,334 |
| `shinopi_subzero.webp` | webp | `assets/match3battle/monsters/shinopi_subzero/spine/shinopi_subzero.webp` | موارد — صور | 109,488 |
| `sipzap_hex.webp` | webp | `assets/match3battle/monsters/sipzap/sipzap_hex.webp` | موارد — صور | 8,696 |
| `sipzap_popup.webp` | webp | `assets/match3battle/monsters/sipzap/sipzap_popup.webp` | موارد — صور | 44,252 |
| `sipzap_static.webp` | webp | `assets/match3battle/monsters/sipzap/sipzap_static.webp` | موارد — صور | 24,742 |
| `sipzap_demiurge_hex.webp` | webp | `assets/match3battle/monsters/sipzap_demiurge/sipzap_demiurge_hex.webp` | موارد — صور | 8,432 |
| `sipzap_demiurge_popup.webp` | webp | `assets/match3battle/monsters/sipzap_demiurge/sipzap_demiurge_popup.webp` | موارد — صور | 61,350 |
| `sipzap_demiurge_static.webp` | webp | `assets/match3battle/monsters/sipzap_demiurge/sipzap_demiurge_static.webp` | موارد — صور | 20,168 |
| `sipzap_demiurge.webp` | webp | `assets/match3battle/monsters/sipzap_demiurge/spine/sipzap_demiurge.webp` | موارد — صور | 45,304 |
| `slickitty_hex.webp` | webp | `assets/match3battle/monsters/slickitty/slickitty_hex.webp` | موارد — صور | 8,702 |
| `slickitty_popup.webp` | webp | `assets/match3battle/monsters/slickitty/slickitty_popup.webp` | موارد — صور | 43,184 |
| `slickitty_static.webp` | webp | `assets/match3battle/monsters/slickitty/slickitty_static.webp` | موارد — صور | 28,104 |
| `slickitty_shadow_hex.webp` | webp | `assets/match3battle/monsters/slickitty_shadow/slickitty_shadow_hex.webp` | موارد — صور | 8,612 |
| `slickitty_shadow_popup.webp` | webp | `assets/match3battle/monsters/slickitty_shadow/slickitty_shadow_popup.webp` | موارد — صور | 45,900 |
| `slickitty_shadow_static.webp` | webp | `assets/match3battle/monsters/slickitty_shadow/slickitty_shadow_static.webp` | موارد — صور | 26,506 |
| `slomail_hex.webp` | webp | `assets/match3battle/monsters/slomail/slomail_hex.webp` | موارد — صور | 10,208 |
| `slomail_popup.webp` | webp | `assets/match3battle/monsters/slomail/slomail_popup.webp` | موارد — صور | 59,132 |
| `slomail_static.webp` | webp | `assets/match3battle/monsters/slomail/slomail_static.webp` | موارد — صور | 37,216 |
| `slomail.webp` | webp | `assets/match3battle/monsters/slomail/spine/slomail.webp` | موارد — صور | 70,018 |
| `slomail_goalie_hex.webp` | webp | `assets/match3battle/monsters/slomail_goalie/slomail_goalie_hex.webp` | موارد — صور | 9,100 |
| `slomail_goalie_popup.webp` | webp | `assets/match3battle/monsters/slomail_goalie/slomail_goalie_popup.webp` | موارد — صور | 51,652 |
| `slomail_goalie_static.webp` | webp | `assets/match3battle/monsters/slomail_goalie/slomail_goalie_static.webp` | موارد — صور | 25,400 |
| `slomail_goalie.webp` | webp | `assets/match3battle/monsters/slomail_goalie/spine/slomail_goalie.webp` | موارد — صور | 119,046 |
| `slopost_static.webp` | webp | `assets/match3battle/monsters/slopost/slopost_static.webp` | موارد — صور | 113,270 |
| `slopost.webp` | webp | `assets/match3battle/monsters/slopost/spine/slopost.webp` | موارد — صور | 147,892 |
| `slopost_goalie_static.webp` | webp | `assets/match3battle/monsters/slopost_goalie/slopost_goalie_static.webp` | موارد — صور | 56,428 |
| `slopost_goalie.webp` | webp | `assets/match3battle/monsters/slopost_goalie/spine/slopost_goalie.webp` | موارد — صور | 135,138 |
| `slumbie_hex.webp` | webp | `assets/match3battle/monsters/slumbie/slumbie_hex.webp` | موارد — صور | 8,760 |
| `slumbie_popup.webp` | webp | `assets/match3battle/monsters/slumbie/slumbie_popup.webp` | موارد — صور | 41,762 |
| `slumbie_static.webp` | webp | `assets/match3battle/monsters/slumbie/slumbie_static.webp` | موارد — صور | 29,292 |
| `slumbie.webp` | webp | `assets/match3battle/monsters/slumbie/spine/slumbie.webp` | موارد — صور | 47,336 |
| `slumbie_forest_hex.webp` | webp | `assets/match3battle/monsters/slumbie_forest/slumbie_forest_hex.webp` | موارد — صور | 10,014 |
| `slumbie_forest_popup.webp` | webp | `assets/match3battle/monsters/slumbie_forest/slumbie_forest_popup.webp` | موارد — صور | 47,378 |
| `slumbie_forest_static.webp` | webp | `assets/match3battle/monsters/slumbie_forest/slumbie_forest_static.webp` | موارد — صور | 38,208 |
| `slumbie_forest.webp` | webp | `assets/match3battle/monsters/slumbie_forest/spine/slumbie_forest.webp` | موارد — صور | 64,982 |
| `slumbro_static.webp` | webp | `assets/match3battle/monsters/slumbro/slumbro_static.webp` | موارد — صور | 46,508 |
| `slumbro.webp` | webp | `assets/match3battle/monsters/slumbro/spine/slumbro.webp` | موارد — صور | 67,094 |
| `slumbro_forest_static.webp` | webp | `assets/match3battle/monsters/slumbro_forest/slumbro_forest_static.webp` | موارد — صور | 52,916 |
| `slumbro_forest.webp` | webp | `assets/match3battle/monsters/slumbro_forest/spine/slumbro_forest.webp` | موارد — صور | 101,576 |
| `slythia_hex.webp` | webp | `assets/match3battle/monsters/slythia/slythia_hex.webp` | موارد — صور | 8,372 |
| `slythia_popup.webp` | webp | `assets/match3battle/monsters/slythia/slythia_popup.webp` | موارد — صور | 53,996 |
| `slythia_static.webp` | webp | `assets/match3battle/monsters/slythia/slythia_static.webp` | موارد — صور | 23,850 |
| `snaxolotl_hex.webp` | webp | `assets/match3battle/monsters/snaxolotl/snaxolotl_hex.webp` | موارد — صور | 10,490 |
| `snaxolotl_popup.webp` | webp | `assets/match3battle/monsters/snaxolotl/snaxolotl_popup.webp` | موارد — صور | 40,892 |
| `snaxolotl_static.webp` | webp | `assets/match3battle/monsters/snaxolotl/snaxolotl_static.webp` | موارد — صور | 49,406 |
| `snaxolotl.webp` | webp | `assets/match3battle/monsters/snaxolotl/spine/snaxolotl.webp` | موارد — صور | 39,964 |
| `sniblet_hex.webp` | webp | `assets/match3battle/monsters/sniblet/sniblet_hex.webp` | موارد — صور | 8,708 |
| `sniblet_popup.webp` | webp | `assets/match3battle/monsters/sniblet/sniblet_popup.webp` | موارد — صور | 44,598 |
| `sniblet_static.webp` | webp | `assets/match3battle/monsters/sniblet/sniblet_static.webp` | موارد — صور | 28,540 |
| `sniblet.webp` | webp | `assets/match3battle/monsters/sniblet/spine/sniblet.webp` | موارد — صور | 85,202 |
| `sniblet_prism_hex.webp` | webp | `assets/match3battle/monsters/sniblet_prism/sniblet_prism_hex.webp` | موارد — صور | 9,008 |
| `sniblet_prism_popup.webp` | webp | `assets/match3battle/monsters/sniblet_prism/sniblet_prism_popup.webp` | موارد — صور | 52,322 |
| `sniblet_prism_static.webp` | webp | `assets/match3battle/monsters/sniblet_prism/sniblet_prism_static.webp` | موارد — صور | 34,976 |
| `sniblet_prism.webp` | webp | `assets/match3battle/monsters/sniblet_prism/spine/sniblet_prism.webp` | موارد — صور | 100,402 |
| `tadapt_hex.webp` | webp | `assets/match3battle/monsters/tadapt/tadapt_hex.webp` | موارد — صور | 7,246 |
| `tadapt_popup.webp` | webp | `assets/match3battle/monsters/tadapt/tadapt_popup.webp` | موارد — صور | 57,686 |
| `tadapt_static.webp` | webp | `assets/match3battle/monsters/tadapt/tadapt_static.webp` | موارد — صور | 17,256 |
| `thornapt_static.webp` | webp | `assets/match3battle/monsters/thornapt/thornapt_static.webp` | موارد — صور | 42,220 |
| `timingo_hex.webp` | webp | `assets/match3battle/monsters/timingo/timingo_hex.webp` | موارد — صور | 6,552 |
| `timingo_popup.webp` | webp | `assets/match3battle/monsters/timingo/timingo_popup.webp` | موارد — صور | 31,166 |
| `timingo_static.webp` | webp | `assets/match3battle/monsters/timingo/timingo_static.webp` | موارد — صور | 17,832 |
| `timingo_prism_hex.webp` | webp | `assets/match3battle/monsters/timingo_prism/timingo_prism_hex.webp` | موارد — صور | 6,678 |
| `timingo_prism_popup.webp` | webp | `assets/match3battle/monsters/timingo_prism/timingo_prism_popup.webp` | موارد — صور | 38,180 |
| `timingo_prism_static.webp` | webp | `assets/match3battle/monsters/timingo_prism/timingo_prism_static.webp` | موارد — صور | 17,858 |
| `toadware.webp` | webp | `assets/match3battle/monsters/toadware/spine/toadware.webp` | موارد — صور | 208,192 |
| `toadware_static.webp` | webp | `assets/match3battle/monsters/toadware/toadware_static.webp` | موارد — صور | 70,888 |
| `trashark_hex.webp` | webp | `assets/match3battle/monsters/trashark/trashark_hex.webp` | موارد — صور | 6,376 |
| `trashark_popup.webp` | webp | `assets/match3battle/monsters/trashark/trashark_popup.webp` | موارد — صور | 32,876 |
| `trashark_static.webp` | webp | `assets/match3battle/monsters/trashark/trashark_static.webp` | موارد — صور | 19,726 |
| `trashark_shadow_hex.webp` | webp | `assets/match3battle/monsters/trashark_shadow/trashark_shadow_hex.webp` | موارد — صور | 6,664 |
| `trashark_shadow_popup.webp` | webp | `assets/match3battle/monsters/trashark_shadow/trashark_shadow_popup.webp` | موارد — صور | 38,600 |
| `trashark_shadow_static.webp` | webp | `assets/match3battle/monsters/trashark_shadow/trashark_shadow_static.webp` | موارد — صور | 22,290 |
| `tropina_hex.webp` | webp | `assets/match3battle/monsters/tropina/tropina_hex.webp` | موارد — صور | 6,756 |
| `tropina_popup.webp` | webp | `assets/match3battle/monsters/tropina/tropina_popup.webp` | موارد — صور | 32,056 |
| `tropina_static.webp` | webp | `assets/match3battle/monsters/tropina/tropina_static.webp` | موارد — صور | 18,906 |
| `tropina_badam.webp` | webp | `assets/match3battle/monsters/tropina_badam/spine/tropina_badam.webp` | موارد — صور | 34,578 |
| `tropina_badam_hex.webp` | webp | `assets/match3battle/monsters/tropina_badam/tropina_badam_hex.webp` | موارد — صور | 9,142 |
| `tropina_badam_popup.webp` | webp | `assets/match3battle/monsters/tropina_badam/tropina_badam_popup.webp` | موارد — صور | 32,570 |
| `tropina_badam_static.webp` | webp | `assets/match3battle/monsters/tropina_badam/tropina_badam_static.webp` | موارد — صور | 23,954 |
| `turtlelisk_hex.webp` | webp | `assets/match3battle/monsters/turtlelisk/turtlelisk_hex.webp` | موارد — صور | 6,250 |
| `turtlelisk_popup.webp` | webp | `assets/match3battle/monsters/turtlelisk/turtlelisk_popup.webp` | موارد — صور | 18,984 |
| `turtlelisk_static.webp` | webp | `assets/match3battle/monsters/turtlelisk/turtlelisk_static.webp` | موارد — صور | 15,978 |
| `turtlelisk_hockey_hex.webp` | webp | `assets/match3battle/monsters/turtlelisk_hockey/turtlelisk_hockey_hex.webp` | موارد — صور | 8,576 |
| `turtlelisk_hockey_popup.webp` | webp | `assets/match3battle/monsters/turtlelisk_hockey/turtlelisk_hockey_popup.webp` | موارد — صور | 51,728 |
| `turtlelisk_hockey_static.webp` | webp | `assets/match3battle/monsters/turtlelisk_hockey/turtlelisk_hockey_static.webp` | موارد — صور | 27,554 |
| `turtlelisk_waverider.webp` | webp | `assets/match3battle/monsters/turtlelisk_waverider/spine/turtlelisk_waverider.webp` | موارد — صور | 108,568 |
| `turtlelisk_waverider_hex.webp` | webp | `assets/match3battle/monsters/turtlelisk_waverider/turtlelisk_waverider_hex.webp` | موارد — صور | 8,374 |
| `turtlelisk_waverider_popup.webp` | webp | `assets/match3battle/monsters/turtlelisk_waverider/turtlelisk_waverider_popup.webp` | موارد — صور | 54,826 |
| `turtlelisk_waverider_static.webp` | webp | `assets/match3battle/monsters/turtlelisk_waverider/turtlelisk_waverider_static.webp` | موارد — صور | 34,920 |
| `voidevour_static.webp` | webp | `assets/match3battle/monsters/voidevour/voidevour_static.webp` | موارد — صور | 44,372 |
| `voidevour_shadow_static.webp` | webp | `assets/match3battle/monsters/voidevour_shadow/voidevour_shadow_static.webp` | موارد — صور | 43,546 |
| `voltarmour_static.webp` | webp | `assets/match3battle/monsters/voltarmour/voltarmour_static.webp` | موارد — صور | 62,202 |
| `voltarmour_badromance_static.webp` | webp | `assets/match3battle/monsters/voltarmour_badromance/voltarmour_badromance_static.webp` | موارد — صور | 48,940 |
| `voltshard_hex.webp` | webp | `assets/match3battle/monsters/voltshard/voltshard_hex.webp` | موارد — صور | 11,082 |
| `voltshard_popup.webp` | webp | `assets/match3battle/monsters/voltshard/voltshard_popup.webp` | موارد — صور | 54,990 |
| `voltshard_static.webp` | webp | `assets/match3battle/monsters/voltshard/voltshard_static.webp` | موارد — صور | 31,410 |
| `voltshard_badromance_hex.webp` | webp | `assets/match3battle/monsters/voltshard_badromance/voltshard_badromance_hex.webp` | موارد — صور | 10,324 |
| `voltshard_badromance_popup.webp` | webp | `assets/match3battle/monsters/voltshard_badromance/voltshard_badromance_popup.webp` | موارد — صور | 51,280 |
| `voltshard_badromance_static.webp` | webp | `assets/match3battle/monsters/voltshard_badromance/voltshard_badromance_static.webp` | موارد — صور | 30,824 |
| `vortapt_static.webp` | webp | `assets/match3battle/monsters/vortapt/vortapt_static.webp` | موارد — صور | 44,202 |
| `winklit_hex.webp` | webp | `assets/match3battle/monsters/winklit/winklit_hex.webp` | موارد — صور | 7,398 |
| `winklit_popup.webp` | webp | `assets/match3battle/monsters/winklit/winklit_popup.webp` | موارد — صور | 41,566 |
| `winklit_static.webp` | webp | `assets/match3battle/monsters/winklit/winklit_static.webp` | موارد — صور | 21,306 |
| `winklit_astro_hex.webp` | webp | `assets/match3battle/monsters/winklit_astro/winklit_astro_hex.webp` | موارد — صور | 9,318 |
| `winklit_astro_popup.webp` | webp | `assets/match3battle/monsters/winklit_astro/winklit_astro_popup.webp` | موارد — صور | 49,276 |
| `winklit_astro_static.webp` | webp | `assets/match3battle/monsters/winklit_astro/winklit_astro_static.webp` | موارد — صور | 28,404 |
| `woolam_hex.webp` | webp | `assets/match3battle/monsters/woolam/woolam_hex.webp` | موارد — صور | 6,478 |
| `woolam_popup.webp` | webp | `assets/match3battle/monsters/woolam/woolam_popup.webp` | موارد — صور | 28,698 |
| `woolam_static.webp` | webp | `assets/match3battle/monsters/woolam/woolam_static.webp` | موارد — صور | 19,430 |
| `woolam_rococo_hex.webp` | webp | `assets/match3battle/monsters/woolam_rococo/woolam_rococo_hex.webp` | موارد — صور | 9,536 |
| `woolam_rococo_popup.webp` | webp | `assets/match3battle/monsters/woolam_rococo/woolam_rococo_popup.webp` | موارد — صور | 51,204 |
| `woolam_rococo_static.webp` | webp | `assets/match3battle/monsters/woolam_rococo/woolam_rococo_static.webp` | موارد — صور | 27,620 |
| `wreckore_static.webp` | webp | `assets/match3battle/monsters/wreckore/wreckore_static.webp` | موارد — صور | 43,620 |
| `wreckore_prism.webp` | webp | `assets/match3battle/monsters/wreckore_prism/spine/wreckore_prism.webp` | موارد — صور | 249,102 |
| `wreckore_prism_static.webp` | webp | `assets/match3battle/monsters/wreckore_prism/wreckore_prism_static.webp` | موارد — صور | 94,664 |
| `zapion.webp` | webp | `assets/match3battle/monsters/zapion/spine/zapion.webp` | موارد — صور | 180,632 |
| `zapion_static.webp` | webp | `assets/match3battle/monsters/zapion/zapion_static.webp` | موارد — صور | 86,984 |
| `zapion_subzero.webp` | webp | `assets/match3battle/monsters/zapion_subzero/spine/zapion_subzero.webp` | موارد — صور | 188,430 |
| `zapion_subzero_static.webp` | webp | `assets/match3battle/monsters/zapion_subzero/zapion_subzero_static.webp` | موارد — صور | 88,686 |
| `abandoned_town_background.webp` | webp | `assets/match3battle/stages/abandoned_town/abandoned_town_background.webp` | موارد — صور | 252,554 |
| `abandoned_town_hexagon.webp` | webp | `assets/match3battle/stages/abandoned_town/abandoned_town_hexagon.webp` | موارد — صور | 29,364 |
| `abandoned_town_thumnail.webp` | webp | `assets/match3battle/stages/abandoned_town/abandoned_town_thumnail.webp` | موارد — صور | 40,550 |
| `abandoned_town_title_1.webp` | webp | `assets/match3battle/stages/abandoned_town/abandoned_town_title_1.webp` | موارد — صور | 5,604 |
| `abandoned_town_title_2.webp` | webp | `assets/match3battle/stages/abandoned_town/abandoned_town_title_2.webp` | موارد — صور | 2,952 |
| `stage_town.png` | png | `assets/match3battle/stages/abandoned_town/stage_town.png` | موارد — صور | 372,010 |
| `forest_valley_background.webp` | webp | `assets/match3battle/stages/forest_valley/forest_valley_background.webp` | موارد — صور | 313,728 |
| `forest_valley_hexagon.webp` | webp | `assets/match3battle/stages/forest_valley/forest_valley_hexagon.webp` | موارد — صور | 32,642 |
| `forest_valley_thumbnail.webp` | webp | `assets/match3battle/stages/forest_valley/forest_valley_thumbnail.webp` | موارد — صور | 29,990 |
| `forest_valley_title_1.webp` | webp | `assets/match3battle/stages/forest_valley/forest_valley_title_1.webp` | موارد — صور | 3,408 |
| `forest_valley_title_2.webp` | webp | `assets/match3battle/stages/forest_valley/forest_valley_title_2.webp` | موارد — صور | 3,012 |
| `forvir_swamp_background.webp` | webp | `assets/match3battle/stages/forvir_swamp/forvir_swamp_background.webp` | موارد — صور | 202,436 |
| `forvir_swamp_hexagon.webp` | webp | `assets/match3battle/stages/forvir_swamp/forvir_swamp_hexagon.webp` | موارد — صور | 30,246 |
| `forvir_swamp_thumbnail.webp` | webp | `assets/match3battle/stages/forvir_swamp/forvir_swamp_thumbnail.webp` | موارد — صور | 24,576 |
| `forvir_swamp_title_1.webp` | webp | `assets/match3battle/stages/forvir_swamp/forvir_swamp_title_1.webp` | موارد — صور | 3,410 |
| `forvir_swamp_title_2.webp` | webp | `assets/match3battle/stages/forvir_swamp/forvir_swamp_title_2.webp` | موارد — صور | 3,362 |
| `frosset_lake_background.webp` | webp | `assets/match3battle/stages/frosset_lake/frosset_lake_background.webp` | موارد — صور | 335,610 |
| `frosset_lake_hexagon.webp` | webp | `assets/match3battle/stages/frosset_lake/frosset_lake_hexagon.webp` | موارد — صور | 43,858 |
| `frosset_lake_thumbnail.webp` | webp | `assets/match3battle/stages/frosset_lake/frosset_lake_thumbnail.webp` | موارد — صور | 32,236 |
| `frosset_lake_title_1.webp` | webp | `assets/match3battle/stages/frosset_lake/frosset_lake_title_1.webp` | موارد — صور | 3,840 |
| `frosset_lake_title_2.webp` | webp | `assets/match3battle/stages/frosset_lake/frosset_lake_title_2.webp` | موارد — صور | 2,424 |
| `lava_caverns_background.webp` | webp | `assets/match3battle/stages/lava_caverns/lava_caverns_background.webp` | موارد — صور | 261,498 |
| `lava_caverns_hexagon.webp` | webp | `assets/match3battle/stages/lava_caverns/lava_caverns_hexagon.webp` | موارد — صور | 38,522 |
| `lava_caverns_thumbnail.webp` | webp | `assets/match3battle/stages/lava_caverns/lava_caverns_thumbnail.webp` | موارد — صور | 26,792 |
| `lava_caverns_title_1.webp` | webp | `assets/match3battle/stages/lava_caverns/lava_caverns_title_1.webp` | موارد — صور | 2,386 |
| `lava_caverns_title_2.webp` | webp | `assets/match3battle/stages/lava_caverns/lava_caverns_title_2.webp` | موارد — صور | 4,202 |
| `reactor_background.webp` | webp | `assets/match3battle/stages/reactor/reactor_background.webp` | موارد — صور | 314,758 |
| `reactor_hexagon.webp` | webp | `assets/match3battle/stages/reactor/reactor_hexagon.webp` | موارد — صور | 44,312 |
| `reactor_thumbnail.webp` | webp | `assets/match3battle/stages/reactor/reactor_thumbnail.webp` | موارد — صور | 30,816 |
| `reactor_title.webp` | webp | `assets/match3battle/stages/reactor/reactor_title.webp` | موارد — صور | 5,562 |
| `stadium_background.webp` | webp | `assets/match3battle/stages/stadium/stadium_background.webp` | موارد — صور | 205,392 |
| `stadium_hexagon.webp` | webp | `assets/match3battle/stages/stadium/stadium_hexagon.webp` | موارد — صور | 22,554 |
| `stadium_thumbnail.webp` | webp | `assets/match3battle/stages/stadium/stadium_thumbnail.webp` | موارد — صور | 22,370 |
| `stadium_title.webp` | webp | `assets/match3battle/stages/stadium/stadium_title.webp` | موارد — صور | 5,772 |
| `tallon_labs_background.webp` | webp | `assets/match3battle/stages/tallon_labs/tallon_labs_background.webp` | موارد — صور | 472,230 |
| `tallon_labs_hexagon.webp` | webp | `assets/match3battle/stages/tallon_labs/tallon_labs_hexagon.webp` | موارد — صور | 56,308 |
| `tallon_labs_thumbnail.webp` | webp | `assets/match3battle/stages/tallon_labs/tallon_labs_thumbnail.webp` | موارد — صور | 38,966 |
| `tallon_labs_title_1.webp` | webp | `assets/match3battle/stages/tallon_labs/tallon_labs_title_1.webp` | موارد — صور | 3,308 |
| `tallon_labs_title_2.webp` | webp | `assets/match3battle/stages/tallon_labs/tallon_labs_title_2.webp` | موارد — صور | 2,530 |
| `tranquil_falls_background.webp` | webp | `assets/match3battle/stages/tranquil_falls/tranquil_falls_background.webp` | موارد — صور | 273,248 |
| `tranquil_falls_hexagon.webp` | webp | `assets/match3battle/stages/tranquil_falls/tranquil_falls_hexagon.webp` | موارد — صور | 27,608 |
| `tranquil_falls_thumbnail.webp` | webp | `assets/match3battle/stages/tranquil_falls/tranquil_falls_thumbnail.webp` | موارد — صور | 24,750 |
| `tranquil_falls_title_1.webp` | webp | `assets/match3battle/stages/tranquil_falls/tranquil_falls_title_1.webp` | موارد — صور | 4,656 |
| `tranquil_falls_title_2.webp` | webp | `assets/match3battle/stages/tranquil_falls/tranquil_falls_title_2.webp` | موارد — صور | 2,868 |
| `virulent_gardens_background.jpg` | jpg | `assets/match3battle/stages/virulent_gardens/virulent_gardens_background.jpg` | موارد — صور | 2,656,728 |
| `virulent_gardens_hexagon.webp` | webp | `assets/match3battle/stages/virulent_gardens/virulent_gardens_hexagon.webp` | موارد — صور | 55,236 |
| `virulent_gardens_thumbnail.png` | png | `assets/match3battle/stages/virulent_gardens/virulent_gardens_thumbnail.png` | موارد — صور | 389,070 |
| `virulent_gardens_title_1.webp` | webp | `assets/match3battle/stages/virulent_gardens/virulent_gardens_title_1.webp` | موارد — صور | 4,904 |
| `virulent_gardens_title_2.webp` | webp | `assets/match3battle/stages/virulent_gardens/virulent_gardens_title_2.webp` | موارد — صور | 5,176 |
| `wild_stage_background.webp` | webp | `assets/match3battle/stages/wild_stage/wild_stage_background.webp` | موارد — صور | 412,478 |
| `wild_stage_hexagon.webp` | webp | `assets/match3battle/stages/wild_stage/wild_stage_hexagon.webp` | موارد — صور | 64,938 |
| `wild_stage_thumbnail.webp` | webp | `assets/match3battle/stages/wild_stage/wild_stage_thumbnail.webp` | موارد — صور | 86,222 |
| `wild_stage_title_1.webp` | webp | `assets/match3battle/stages/wild_stage/wild_stage_title_1.webp` | موارد — صور | 2,848 |
| `wild_stage_title_2.webp` | webp | `assets/match3battle/stages/wild_stage/wild_stage_title_2.webp` | موارد — صور | 5,122 |
| `atlas_blood.webp` | webp | `game/game/images/atlases/atlas_blood.webp` | موارد — صور | 40,012 |
| `atlas_electric.webp` | webp | `game/game/images/atlases/atlas_electric.webp` | موارد — صور | 237,062 |
| `atlas_numbers.webp` | webp | `game/game/images/atlases/atlas_numbers.webp` | موارد — صور | 48,480 |
| `atlas_pieces.webp` | webp | `game/game/images/atlases/atlas_pieces.webp` | موارد — صور | 194,148 |
| `atlas_tutorial.webp` | webp | `game/game/images/atlases/atlas_tutorial.webp` | موارد — صور | 59,000 |
| `atlas_ui.webp` | webp | `game/game/images/atlases/atlas_ui.webp` | موارد — صور | 299,224 |
| `loading.webp` | webp | `game/game/images/loading.webp` | موارد — صور | 12,864 |
| `popup_hexagon.webp` | webp | `game/game/images/popup_hexagon.webp` | موارد — صور | 9,300 |
| `splash1.webp` | webp | `game/game/images/splash1.webp` | موارد — صور | 7,484 |
| `stage_door_left1.webp` | webp | `game/game/images/stage_door_left1.webp` | موارد — صور | 81,172 |
| `add_berries.webp` | webp | `game/game/images/statuses/add_berries.webp` | موارد — صور | 1,374 |
| `add_bonus_move.webp` | webp | `game/game/images/statuses/add_bonus_move.webp` | موارد — صور | 1,390 |
| `ammo.webp` | webp | `game/game/images/statuses/ammo.webp` | موارد — صور | 1,176 |
| `berserk.webp` | webp | `game/game/images/statuses/berserk.webp` | موارد — صور | 3,366 |
| `blackhole.webp` | webp | `game/game/images/statuses/blackhole.webp` | موارد — صور | 5,958 |
| `bloodmoon.webp` | webp | `game/game/images/statuses/bloodmoon.webp` | موارد — صور | 5,342 |
| `burn.webp` | webp | `game/game/images/statuses/burn.webp` | موارد — صور | 4,720 |
| `change_flower_status_blue.webp` | webp | `game/game/images/statuses/change_flower_status_blue.webp` | موارد — صور | 1,520 |
| `change_flower_status_green.webp` | webp | `game/game/images/statuses/change_flower_status_green.webp` | موارد — صور | 1,470 |
| `change_flower_status_purple.webp` | webp | `game/game/images/statuses/change_flower_status_purple.webp` | موارد — صور | 1,480 |
| `change_flower_status_red.webp` | webp | `game/game/images/statuses/change_flower_status_red.webp` | موارد — صور | 1,470 |
| `change_flower_status_yellow.webp` | webp | `game/game/images/statuses/change_flower_status_yellow.webp` | موارد — صور | 1,490 |
| `charge.webp` | webp | `game/game/images/statuses/charge.webp` | موارد — صور | 4,604 |
| `chill_monster_while_active.webp` | webp | `game/game/images/statuses/chill_monster_while_active.webp` | موارد — صور | 1,484 |
| `confused.webp` | webp | `game/game/images/statuses/confused.webp` | موارد — صور | 3,068 |
| `consume.webp` | webp | `game/game/images/statuses/consume.webp` | موارد — صور | 5,094 |
| `deathsmark.webp` | webp | `game/game/images/statuses/deathsmark.webp` | موارد — صور | 3,390 |
| `disable_monster_while_active.webp` | webp | `game/game/images/statuses/disable_monster_while_active.webp` | موارد — صور | 1,260 |
| `dry_well.webp` | webp | `game/game/images/statuses/dry_well.webp` | موارد — صور | 4,368 |
| `echo.webp` | webp | `game/game/images/statuses/echo.webp` | موارد — صور | 3,108 |
| `electric_honey.webp` | webp | `game/game/images/statuses/electric_honey.webp` | موارد — صور | 1,300 |
| `encore.webp` | webp | `game/game/images/statuses/encore/encore.webp` | موارد — صور | 2,686 |
| `failure.webp` | webp | `game/game/images/statuses/encore/failure.webp` | موارد — صور | 43,490 |
| `spinner.webp` | webp | `game/game/images/statuses/encore/spinner.webp` | موارد — صور | 14,820 |
| `success.webp` | webp | `game/game/images/statuses/encore/success.webp` | موارد — صور | 63,726 |
| `wheel.webp` | webp | `game/game/images/statuses/encore/wheel.webp` | موارد — صور | 56,458 |
| `eruption.webp` | webp | `game/game/images/statuses/eruption.webp` | موارد — صور | 15,056 |
| `evasion.webp` | webp | `game/game/images/statuses/evasion.webp` | موارد — صور | 16,172 |
| `finish_him.webp` | webp | `game/game/images/statuses/finish_him.webp` | موارد — صور | 50,694 |
| `flesh_to_ice_status.webp` | webp | `game/game/images/statuses/flesh_to_ice_status.webp` | موارد — صور | 4,450 |
| `fullmoon.webp` | webp | `game/game/images/statuses/fullmoon.webp` | موارد — صور | 3,830 |
| `glitchgoo.webp` | webp | `game/game/images/statuses/glitchgoo.webp` | موارد — صور | 5,544 |
| `grant_berry.webp` | webp | `game/game/images/statuses/grant_berry.webp` | موارد — صور | 1,374 |
| `high_voltage.webp` | webp | `game/game/images/statuses/high_voltage.webp` | موارد — صور | 4,700 |
| `ice_to_flesh_status.webp` | webp | `game/game/images/statuses/ice_to_flesh_status.webp` | موارد — صور | 4,376 |
| `lunar_drain.webp` | webp | `game/game/images/statuses/lunar_drain.webp` | موارد — صور | 23,384 |
| `lunar_gain.webp` | webp | `game/game/images/statuses/lunar_gain.webp` | موارد — صور | 23,698 |
| `mirror.webp` | webp | `game/game/images/statuses/mirror.webp` | موارد — صور | 5,946 |
| `on_ability_damage_self.webp` | webp | `game/game/images/statuses/on_ability_damage_self.webp` | موارد — صور | 1,450 |
| `on_match_harvest_tiles_from_match.webp` | webp | `game/game/images/statuses/on_match_harvest_tiles_from_match.webp` | موارد — صور | 1,470 |
| `on_match_tiles_monster_status_reduce_mana.webp` | webp | `game/game/images/statuses/on_match_tiles_monster_status_reduce_mana.webp` | موارد — صور | 2,002 |
| `on_move_status_reduce_mana.webp` | webp | `game/game/images/statuses/on_move_status_reduce_mana.webp` | موارد — صور | 1,376 |
| `prosper.webp` | webp | `game/game/images/statuses/prosper.webp` | موارد — صور | 4,368 |
| `reduce_move.webp` | webp | `game/game/images/statuses/reduce_move.webp` | موارد — صور | 1,476 |
| `reduce_opponent_move.webp` | webp | `game/game/images/statuses/reduce_opponent_move.webp` | موارد — صور | 934 |
| `regen.webp` | webp | `game/game/images/statuses/regen.webp` | موارد — صور | 1,108 |
| `return_to_sender.webp` | webp | `game/game/images/statuses/return_to_sender.webp` | موارد — صور | 2,278 |
| `sacrificial_ritual.webp` | webp | `game/game/images/statuses/sacrificial_ritual.webp` | موارد — صور | 4,090 |
| `shield.webp` | webp | `game/game/images/statuses/shield.webp` | موارد — صور | 5,946 |
| `shuffle.webp` | webp | `game/game/images/statuses/shuffle.webp` | موارد — صور | 4,524 |
| `snowfall.webp` | webp | `game/game/images/statuses/snowfall.webp` | موارد — صور | 65,860 |
| `speed_flash.webp` | webp | `game/game/images/statuses/speed_flash.webp` | موارد — صور | 4,804 |
| `tea.webp` | webp | `game/game/images/statuses/tea.webp` | موارد — صور | 5,904 |
| `thrash.webp` | webp | `game/game/images/statuses/thrash.webp` | موارد — صور | 5,096 |
| `umbrellashield.webp` | webp | `game/game/images/statuses/umbrellashield.webp` | موارد — صور | 21,812 |
| `lobby_avatar_empty_seat.png` | png | `game/game/scene-avatars/lobby_avatar_empty_seat.png` | موارد — صور | 12,860 |
| `lobby_avatar_join.png` | png | `game/game/scene-avatars/lobby_avatar_join.png` | موارد — صور | 11,689 |
| `player_indicator.png` | png | `game/game/scene-avatars/player_indicator.png` | موارد — صور | 13,793 |
| `scene_avatars_bot.webp` | webp | `game/game/scene-avatars/scene_avatars_bot.webp` | موارد — صور | 4,882 |
| `scene_avatars_owner_badge.webp` | webp | `game/game/scene-avatars/scene_avatars_owner_badge.webp` | موارد — صور | 1,926 |
| `iap_button_icon.png` | png | `game/game/scene-ui/IAPButton/iap_button_icon.png` | موارد — صور | 6,062 |
| `shop_widget_clear.webp` | webp | `game/game/scene-ui/ShopWidget/shop_widget_clear.webp` | موارد — صور | 292 |
| `shop_widget_coin.webp` | webp | `game/game/scene-ui/ShopWidget/shop_widget_coin.webp` | موارد — صور | 946 |
| `shop_widget_equipped.webp` | webp | `game/game/scene-ui/ShopWidget/shop_widget_equipped.webp` | موارد — صور | 744 |
| `shop_widget_favorite.webp` | webp | `game/game/scene-ui/ShopWidget/shop_widget_favorite.webp` | موارد — صور | 834 |
| `shop_widget_loading.webp` | webp | `game/game/scene-ui/ShopWidget/shop_widget_loading.webp` | موارد — صور | 3,886 |
| `shop_widget_not_favorite.webp` | webp | `game/game/scene-ui/ShopWidget/shop_widget_not_favorite.webp` | موارد — صور | 1,388 |
| `shop_widget_pip.webp` | webp | `game/game/scene-ui/ShopWidget/shop_widget_pip.webp` | موارد — صور | 1,744 |
| `shop_widget_search.webp` | webp | `game/game/scene-ui/ShopWidget/shop_widget_search.webp` | موارد — صور | 524 |
| `fx_blackhole.webp` | webp | `game/game/spine/blackhole_tiles/fx_blackhole.webp` | موارد — صور | 23,726 |
| `bomb_countdown.webp` | webp | `game/game/spine/bomb_tiles/bomb_countdown.webp` | موارد — صور | 136,346 |
| `attack_down.webp` | webp | `game/game/spine/buff/attack_down.webp` | موارد — صور | 78,566 |
| `attack_up.webp` | webp | `game/game/spine/buff/attack_up.webp` | موارد — صور | 44,398 |
| `heal_up.webp` | webp | `game/game/spine/buff/heal_up.webp` | موارد — صور | 30,326 |
| `fx_sonar.png` | png | `game/game/spine/echo_tiles/fx_sonar.png` | موارد — صور | 21,065 |
| `bomb_explode.webp` | webp | `game/game/spine/explosion_tiles/bomb_explode.webp` | موارد — صور | 40,122 |
| `fx_glitch.webp` | webp | `game/game/spine/glitch_tiles/fx_glitch.webp` | موارد — صور | 23,200 |
| `lunar_dust.png` | png | `game/game/spine/lunardust_tiles/lunar_dust.png` | موارد — صور | 15,440 |
| `fx_snowflakes.png` | png | `game/game/spine/snow_tiles/fx_snowflakes.png` | موارد — صور | 7,146 |
| `fx_shiny.webp` | webp | `game/game/spine/sparkles/fx_shiny.webp` | موارد — صور | 35,274 |
| `wild_tile.webp` | webp | `game/game/spine/wild_tiles/wild_tile.webp` | موارد — صور | 32,726 |

## الموارد — الصوت — 98 ملف، 11.29 ميجابايت (11,836,284 بايت)

مؤثرات صوتية وموسيقى

| اسم الملف | الصيغة | المسار | التصنيف | الحجم (بايت) |
|---|---|---|---|---:|
| `monsterselection_loop1.m4a` | m4a | `assets/match3battle/music/monsterselection_loop1.m4a` | موارد — صوت | 433,382 |
| `lava_caverns_music.m4a` | m4a | `assets/match3battle/stages/lava_caverns/lava_caverns_music.m4a` | موارد — صوت | 1,366,257 |
| `reactor_music.m4a` | m4a | `assets/match3battle/stages/reactor/reactor_music.m4a` | موارد — صوت | 2,691,198 |
| `stadium_music.m4a` | m4a | `assets/match3battle/stages/stadium/stadium_music.m4a` | موارد — صوت | 2,662,525 |
| `stadium_music__.m4a` | m4a | `assets/match3battle/stages/stadium/stadium_music__.m4a` | موارد — صوت | 964,222 |
| `virulent_gardens_music.m4a` | m4a | `assets/match3battle/stages/virulent_gardens/virulent_gardens_music.m4a` | موارد — صوت | 949,652 |
| `wild_stage_music.m4a` | m4a | `assets/match3battle/stages/wild_stage/wild_stage_music.m4a` | موارد — صوت | 1,399,961 |
| `turn_audio.m4a` | m4a | `game/game/scene-avatars/turn_audio.m4a` | موارد — صوت | 11,326 |
| `select.m4a` | m4a | `game/game/scene-settings/select.m4a` | موارد — صوت | 2,538 |
| `switch_off.m4a` | m4a | `game/game/scene-settings/switch_off.m4a` | موارد — صوت | 3,224 |
| `switch_on.m4a` | m4a | `game/game/scene-settings/switch_on.m4a` | موارد — صوت | 2,168 |
| `woosh_close.m4a` | m4a | `game/game/scene-settings/woosh_close.m4a` | موارد — صوت | 3,579 |
| `woosh_open.m4a` | m4a | `game/game/scene-settings/woosh_open.m4a` | موارد — صوت | 3,674 |
| `iap_button_tap.m4a` | m4a | `game/game/scene-ui/IAPButton/iap_button_tap.m4a` | موارد — صوت | 2,168 |
| `shop_widget_error.m4a` | m4a | `game/game/scene-ui/ShopWidget/shop_widget_error.m4a` | موارد — صوت | 1,701 |
| `shop_widget_favorite.m4a` | m4a | `game/game/scene-ui/ShopWidget/shop_widget_favorite.m4a` | موارد — صوت | 2,553 |
| `shop_widget_tap.m4a` | m4a | `game/game/scene-ui/ShopWidget/shop_widget_tap.m4a` | موارد — صوت | 2,168 |
| `Error.m4a` | m4a | `game/game/sounds/Error.m4a` | موارد — صوت | 10,849 |
| `attack_blue1.m4a` | m4a | `game/game/sounds/attack_blue1.m4a` | موارد — صوت | 16,759 |
| `attack_green1.m4a` | m4a | `game/game/sounds/attack_green1.m4a` | موارد — صوت | 22,685 |
| `attack_purple1.m4a` | m4a | `game/game/sounds/attack_purple1.m4a` | موارد — صوت | 23,809 |
| `attack_red1.m4a` | m4a | `game/game/sounds/attack_red1.m4a` | موارد — صوت | 14,259 |
| `attack_yellow1.m4a` | m4a | `game/game/sounds/attack_yellow1.m4a` | موارد — صوت | 37,954 |
| `bells.m4a` | m4a | `game/game/sounds/bells.m4a` | موارد — صوت | 15,609 |
| `berry_eaten1.m4a` | m4a | `game/game/sounds/berry_eaten1.m4a` | موارد — صوت | 6,075 |
| `bomb_explosion.m4a` | m4a | `game/game/sounds/bomb_explosion.m4a` | موارد — صوت | 52,107 |
| `boost1.m4a` | m4a | `game/game/sounds/boost1.m4a` | موارد — صوت | 16,126 |
| `button_tap1.m4a` | m4a | `game/game/sounds/button_tap1.m4a` | موارد — صوت | 4,320 |
| `chill1.m4a` | m4a | `game/game/sounds/chill1.m4a` | موارد — صوت | 14,167 |
| `confuse1.m4a` | m4a | `game/game/sounds/confuse1.m4a` | موارد — صوت | 14,572 |
| `confuse2.m4a` | m4a | `game/game/sounds/confuse2.m4a` | موارد — صوت | 14,855 |
| `cripple1.m4a` | m4a | `game/game/sounds/cripple1.m4a` | موارد — صوت | 9,837 |
| `door_open2.m4a` | m4a | `game/game/sounds/door_open2.m4a` | موارد — صوت | 28,922 |
| `electric_honey.m4a` | m4a | `game/game/sounds/electric_honey.m4a` | موارد — صوت | 12,029 |
| `electriczap1.m4a` | m4a | `game/game/sounds/electriczap1.m4a` | موارد — صوت | 17,454 |
| `energy_shield.m4a` | m4a | `game/game/sounds/energy_shield.m4a` | موارد — صوت | 9,275 |
| `entangle3.m4a` | m4a | `game/game/sounds/entangle3.m4a` | موارد — صوت | 9,602 |
| `evolve1.m4a` | m4a | `game/game/sounds/evolve1.m4a` | موارد — صوت | 45,483 |
| `evolve2.m4a` | m4a | `game/game/sounds/evolve2.m4a` | موارد — صوت | 32,577 |
| `evolve_boost_ready1.m4a` | m4a | `game/game/sounds/evolve_boost_ready1.m4a` | موارد — صوت | 19,194 |
| `extramove2.m4a` | m4a | `game/game/sounds/extramove2.m4a` | موارد — صوت | 14,096 |
| `fall_hit1.m4a` | m4a | `game/game/sounds/fall_hit1.m4a` | موارد — صوت | 2,992 |
| `fame1.m4a` | m4a | `game/game/sounds/fame1.m4a` | موارد — صوت | 18,516 |
| `frozen1.m4a` | m4a | `game/game/sounds/frozen1.m4a` | موارد — صوت | 22,349 |
| `game_start1.m4a` | m4a | `game/game/sounds/game_start1.m4a` | موارد — صوت | 16,230 |
| `gameover1.m4a` | m4a | `game/game/sounds/gameover1.m4a` | موارد — صوت | 57,417 |
| `guitar_lose_sfx.m4a` | m4a | `game/game/sounds/guitar_lose_sfx.m4a` | موارد — صوت | 19,085 |
| `guitar_win_sfx.m4a` | m4a | `game/game/sounds/guitar_win_sfx.m4a` | موارد — صوت | 19,539 |
| `gun_ammo_drop.m4a` | m4a | `game/game/sounds/gun_ammo_drop.m4a` | موارد — صوت | 12,607 |
| `gun_reload.m4a` | m4a | `game/game/sounds/gun_reload.m4a` | موارد — صوت | 9,433 |
| `gun_shot.m4a` | m4a | `game/game/sounds/gun_shot.m4a` | موارد — صوت | 7,983 |
| `gun_shot_big.m4a` | m4a | `game/game/sounds/gun_shot_big.m4a` | موارد — صوت | 11,229 |
| `habibun.m4a` | m4a | `game/game/sounds/habibun.m4a` | موارد — صوت | 4,626 |
| `heal1.m4a` | m4a | `game/game/sounds/heal1.m4a` | موارد — صوت | 13,051 |
| `hp_hit1.m4a` | m4a | `game/game/sounds/hp_hit1.m4a` | موارد — صوت | 6,731 |
| `hp_hit2.m4a` | m4a | `game/game/sounds/hp_hit2.m4a` | موارد — صوت | 8,148 |
| `lasergun01.m4a` | m4a | `game/game/sounds/lasergun01.m4a` | موارد — صوت | 37,613 |
| `leech1.m4a` | m4a | `game/game/sounds/leech1.m4a` | موارد — صوت | 27,510 |
| `lure1.m4a` | m4a | `game/game/sounds/lure1.m4a` | موارد — صوت | 11,234 |
| `maboobun.m4a` | m4a | `game/game/sounds/maboobun.m4a` | موارد — صوت | 5,681 |
| `mana_blue1.m4a` | m4a | `game/game/sounds/mana_blue1.m4a` | موارد — صوت | 18,641 |
| `mana_green1.m4a` | m4a | `game/game/sounds/mana_green1.m4a` | موارد — صوت | 19,033 |
| `mana_leech1.m4a` | m4a | `game/game/sounds/mana_leech1.m4a` | موارد — صوت | 31,829 |
| `mana_purple1.m4a` | m4a | `game/game/sounds/mana_purple1.m4a` | موارد — صوت | 18,962 |
| `mana_red1.m4a` | m4a | `game/game/sounds/mana_red1.m4a` | موارد — صوت | 24,977 |
| `mana_yellow1.m4a` | m4a | `game/game/sounds/mana_yellow1.m4a` | موارد — صوت | 20,168 |
| `match_berries1.m4a` | m4a | `game/game/sounds/match_berries1.m4a` | موارد — صوت | 4,437 |
| `match_cascade1.m4a` | m4a | `game/game/sounds/match_cascade1.m4a` | موارد — صوت | 15,250 |
| `match_cascade2.m4a` | m4a | `game/game/sounds/match_cascade2.m4a` | موارد — صوت | 12,020 |
| `match_cascade3.m4a` | m4a | `game/game/sounds/match_cascade3.m4a` | موارد — صوت | 20,535 |
| `match_cascade4.m4a` | m4a | `game/game/sounds/match_cascade4.m4a` | موارد — صوت | 17,748 |
| `monster_land1.m4a` | m4a | `game/game/sounds/monster_land1.m4a` | موارد — صوت | 2,201 |
| `monsters_select1.m4a` | m4a | `game/game/sounds/monsters_select1.m4a` | موارد — صوت | 18,398 |
| `newmove1.m4a` | m4a | `game/game/sounds/newmove1.m4a` | موارد — صوت | 15,358 |
| `poisoned_bite.m4a` | m4a | `game/game/sounds/poisoned_bite.m4a` | موارد — صوت | 8,734 |
| `preparetofight1.m4a` | m4a | `game/game/sounds/preparetofight1.m4a` | موارد — صوت | 19,781 |
| `rupture.m4a` | m4a | `game/game/sounds/rupture.m4a` | موارد — صوت | 7,686 |
| `special_attack1.m4a` | m4a | `game/game/sounds/special_attack1.m4a` | موارد — صوت | 13,661 |
| `special_attack_blue1.m4a` | m4a | `game/game/sounds/special_attack_blue1.m4a` | موارد — صوت | 10,513 |
| `special_attack_green1.m4a` | m4a | `game/game/sounds/special_attack_green1.m4a` | موارد — صوت | 10,473 |
| `special_attack_purple1.m4a` | m4a | `game/game/sounds/special_attack_purple1.m4a` | موارد — صوت | 15,474 |
| `special_attack_red1.m4a` | m4a | `game/game/sounds/special_attack_red1.m4a` | موارد — صوت | 13,661 |
| `special_attack_yellow1.m4a` | m4a | `game/game/sounds/special_attack_yellow1.m4a` | موارد — صوت | 10,935 |
| `spinner2.m4a` | m4a | `game/game/sounds/spinner2.m4a` | موارد — صوت | 14,395 |
| `star1.m4a` | m4a | `game/game/sounds/star1.m4a` | موارد — صوت | 14,679 |
| `startingplayer_chosen1.m4a` | m4a | `game/game/sounds/startingplayer_chosen1.m4a` | موارد — صوت | 4,574 |
| `tea_spill.wav` | wav | `game/game/sounds/tea_spill.wav` | موارد — صوت | 42,800 |
| `tileDrop1.m4a` | m4a | `game/game/sounds/tileDrop1.m4a` | موارد — صوت | 4,795 |
| `tile_swap1.m4a` | m4a | `game/game/sounds/tile_swap1.m4a` | موارد — صوت | 7,512 |
| `tile_swap2.m4a` | m4a | `game/game/sounds/tile_swap2.m4a` | موارد — صوت | 5,333 |
| `tile_tap1.m4a` | m4a | `game/game/sounds/tile_tap1.m4a` | موارد — صوت | 2,537 |
| `umbrella_shield.m4a` | m4a | `game/game/sounds/umbrella_shield.m4a` | موارد — صوت | 16,256 |
| `wild_tile_spawn1.m4a` | m4a | `game/game/sounds/wild_tile_spawn1.m4a` | موارد — صوت | 27,071 |
| `wild_tile_spawn2.m4a` | m4a | `game/game/sounds/wild_tile_spawn2.m4a` | موارد — صوت | 28,611 |
| `woosh1.m4a` | m4a | `game/game/sounds/woosh1.m4a` | موارد — صوت | 3,578 |
| `woosh2.m4a` | m4a | `game/game/sounds/woosh2.m4a` | موارد — صوت | 3,673 |
| `youlose1.m4a` | m4a | `game/game/sounds/youlose1.m4a` | موارد — صوت | 18,500 |
| `youwin1.m4a` | m4a | `game/game/sounds/youwin1.m4a` | موارد — صوت | 14,610 |

## الموارد — الفيديو — 6 ملف، 12.40 ميجابايت (12,999,273 بايت)

مقاطع فيديو (موسيقى المراحل)

| اسم الملف | الصيغة | المسار | التصنيف | الحجم (بايت) |
|---|---|---|---|---:|
| `abandoned_town_music.mp4` | mp4 | `assets/match3battle/stages/abandoned_town/abandoned_town_music.mp4` | موارد — فيديو | 2,296,786 |
| `forest_valley_music.mp4` | mp4 | `assets/match3battle/stages/forest_valley/forest_valley_music.mp4` | موارد — فيديو | 1,389,578 |
| `forvir_swamp_music.mp4` | mp4 | `assets/match3battle/stages/forvir_swamp/forvir_swamp_music.mp4` | موارد — فيديو | 3,748,506 |
| `frosset_lake_music.mp4` | mp4 | `assets/match3battle/stages/frosset_lake/frosset_lake_music.mp4` | موارد — فيديو | 2,106,294 |
| `tallon_labs_music.mp4` | mp4 | `assets/match3battle/stages/tallon_labs/tallon_labs_music.mp4` | موارد — فيديو | 885,630 |
| `tranquil_falls_music.mp4` | mp4 | `assets/match3battle/stages/tranquil_falls/tranquil_falls_music.mp4` | موارد — فيديو | 2,572,479 |

## الموارد — Spine — 211 ملف، 4.37 ميجابايت (4,580,134 بايت)

بيانات رسوم Spine المتحركة (هياكل وأطلس)

| اسم الملف | الصيغة | المسار | التصنيف | الحجم (بايت) |
|---|---|---|---|---:|
| `axoodle.atlas` | atlas | `game/game/images/monsters/axoodle/spine/axoodle.atlas` | موارد — Spine (أطلس) | 791 |
| `axoodle.json` | json | `game/game/images/monsters/axoodle/spine/axoodle.json` | موارد — بيانات Spine (هيكل) | 29,156 |
| `bandicrook_greench.atlas` | atlas | `game/game/images/monsters/bandicrook_greench/spine/bandicrook_greench.atlas` | موارد — Spine (أطلس) | 1,677 |
| `bandicrook_greench.json` | json | `game/game/images/monsters/bandicrook_greench/spine/bandicrook_greench.json` | موارد — بيانات Spine (هيكل) | 39,309 |
| `bombit.atlas` | atlas | `game/game/images/monsters/bombit/spine/bombit.atlas` | موارد — Spine (أطلس) | 1,902 |
| `bombit.json` | json | `game/game/images/monsters/bombit/spine/bombit.json` | موارد — بيانات Spine (هيكل) | 39,172 |
| `bonzire_wukong.atlas` | atlas | `game/game/images/monsters/bonzire_wukong/spine/bonzire_wukong.atlas` | موارد — Spine (أطلس) | 754 |
| `bonzire_wukong.json` | json | `game/game/images/monsters/bonzire_wukong/spine/bonzire_wukong.json` | موارد — بيانات Spine (هيكل) | 36,609 |
| `bonzumi_wukong.atlas` | atlas | `game/game/images/monsters/bonzumi_wukong/spine/bonzumi_wukong.atlas` | موارد — Spine (أطلس) | 1,215 |
| `bonzumi_wukong.json` | json | `game/game/images/monsters/bonzumi_wukong/spine/bonzumi_wukong.json` | موارد — بيانات Spine (هيكل) | 34,141 |
| `bubball.atlas` | atlas | `game/game/images/monsters/bubball/spine/bubball.atlas` | موارد — Spine (أطلس) | 1,865 |
| `bubball.json` | json | `game/game/images/monsters/bubball/spine/bubball.json` | موارد — بيانات Spine (هيكل) | 49,488 |
| `buzzeal.atlas` | atlas | `game/game/images/monsters/buzzeal/spine/buzzeal.atlas` | موارد — Spine (أطلس) | 1,840 |
| `buzzeal.json` | json | `game/game/images/monsters/buzzeal/spine/buzzeal.json` | موارد — بيانات Spine (هيكل) | 79,036 |
| `bytepole.atlas` | atlas | `game/game/images/monsters/bytepole/spine/bytepole.atlas` | موارد — Spine (أطلس) | 2,530 |
| `bytepole.json` | json | `game/game/images/monsters/bytepole/spine/bytepole.json` | موارد — بيانات Spine (هيكل) | 49,456 |
| `coink.atlas` | atlas | `game/game/images/monsters/coink/spine/coink.atlas` | موارد — Spine (أطلس) | 1,189 |
| `coink.json` | json | `game/game/images/monsters/coink/spine/coink.json` | موارد — بيانات Spine (هيكل) | 75,846 |
| `coink_cowboy.atlas` | atlas | `game/game/images/monsters/coink_cowboy/spine/coink_cowboy.atlas` | موارد — Spine (أطلس) | 3,567 |
| `coink_cowboy.json` | json | `game/game/images/monsters/coink_cowboy/spine/coink_cowboy.json` | موارد — بيانات Spine (هيكل) | 26,372 |
| `crescemoth.atlas` | atlas | `game/game/images/monsters/crescemoth/spine/crescemoth.atlas` | موارد — Spine (أطلس) | 1,883 |
| `crescemoth.json` | json | `game/game/images/monsters/crescemoth/spine/crescemoth.json` | موارد — بيانات Spine (هيكل) | 93,896 |
| `crescemoth_rosequartz.atlas` | atlas | `game/game/images/monsters/crescemoth_rosequartz/spine/crescemoth_rosequartz.atlas` | موارد — Spine (أطلس) | 2,255 |
| `crescemoth_rosequartz.json` | json | `game/game/images/monsters/crescemoth_rosequartz/spine/crescemoth_rosequartz.json` | موارد — بيانات Spine (هيكل) | 93,908 |
| `criminook_greench.atlas` | atlas | `game/game/images/monsters/criminook_greench/spine/criminook_greench.atlas` | موارد — Spine (أطلس) | 1,164 |
| `criminook_greench.json` | json | `game/game/images/monsters/criminook_greench/spine/criminook_greench.json` | موارد — بيانات Spine (هيكل) | 25,909 |
| `djpuff.atlas` | atlas | `game/game/images/monsters/djpuff/spine/djpuff.atlas` | موارد — Spine (أطلس) | 1,587 |
| `djpuff.json` | json | `game/game/images/monsters/djpuff/spine/djpuff.json` | موارد — بيانات Spine (هيكل) | 182,789 |
| `dreadhoof.atlas` | atlas | `game/game/images/monsters/dreadhoof/spine/dreadhoof.atlas` | موارد — Spine (أطلس) | 3,835 |
| `dreadhoof.json` | json | `game/game/images/monsters/dreadhoof/spine/dreadhoof.json` | موارد — بيانات Spine (هيكل) | 57,105 |
| `echomento.atlas` | atlas | `game/game/images/monsters/echomento/spine/echomento.atlas` | موارد — Spine (أطلس) | 520 |
| `echomento.json` | json | `game/game/images/monsters/echomento/spine/echomento.json` | موارد — بيانات Spine (هيكل) | 17,057 |
| `echomori.atlas` | atlas | `game/game/images/monsters/echomori/spine/echomori.atlas` | موارد — Spine (أطلس) | 453 |
| `echomori.json` | json | `game/game/images/monsters/echomori/spine/echomori.json` | موارد — بيانات Spine (هيكل) | 18,467 |
| `fawnling.atlas` | atlas | `game/game/images/monsters/fawnling/spine/fawnling.atlas` | موارد — Spine (أطلس) | 1,538 |
| `fawnling.json` | json | `game/game/images/monsters/fawnling/spine/fawnling.json` | موارد — بيانات Spine (هيكل) | 40,157 |
| `frosthart.atlas` | atlas | `game/game/images/monsters/frosthart/spine/frosthart.atlas` | موارد — Spine (أطلس) | 1,704 |
| `frosthart.json` | json | `game/game/images/monsters/frosthart/spine/frosthart.json` | موارد — بيانات Spine (هيكل) | 46,759 |
| `gr1ff-0n.atlas` | atlas | `game/game/images/monsters/gr1ff-0n/spine/gr1ff-0n.atlas` | موارد — Spine (أطلس) | 2,103 |
| `gr1ff-0n.json` | json | `game/game/images/monsters/gr1ff-0n/spine/gr1ff-0n.json` | موارد — بيانات Spine (هيكل) | 84,655 |
| `gr1ff-0n_cobalt.atlas` | atlas | `game/game/images/monsters/gr1ff-0n_cobalt/spine/gr1ff-0n_cobalt.atlas` | موارد — Spine (أطلس) | 2,522 |
| `gr1ff-0n_cobalt.json` | json | `game/game/images/monsters/gr1ff-0n_cobalt/spine/gr1ff-0n_cobalt.json` | موارد — بيانات Spine (هيكل) | 71,655 |
| `gr1ff-e.atlas` | atlas | `game/game/images/monsters/gr1ff-e/spine/gr1ff-e.atlas` | موارد — Spine (أطلس) | 1,487 |
| `gr1ff-e.json` | json | `game/game/images/monsters/gr1ff-e/spine/gr1ff-e.json` | موارد — بيانات Spine (هيكل) | 95,906 |
| `gr1ff-e_cobalt.atlas` | atlas | `game/game/images/monsters/gr1ff-e_cobalt/spine/gr1ff-e_cobalt.atlas` | موارد — Spine (أطلس) | 1,550 |
| `gr1ff-e_cobalt.json` | json | `game/game/images/monsters/gr1ff-e_cobalt/spine/gr1ff-e_cobalt.json` | موارد — بيانات Spine (هيكل) | 66,347 |
| `habibun_wedding.atlas` | atlas | `game/game/images/monsters/habibun_wedding/spine/habibun_wedding.atlas` | موارد — Spine (أطلس) | 826 |
| `habibun_wedding.json` | json | `game/game/images/monsters/habibun_wedding/spine/habibun_wedding.json` | موارد — بيانات Spine (هيكل) | 29,349 |
| `harebomb.atlas` | atlas | `game/game/images/monsters/harebomb/spine/harebomb.atlas` | موارد — Spine (أطلس) | 1,726 |
| `harebomb.json` | json | `game/game/images/monsters/harebomb/spine/harebomb.json` | موارد — بيانات Spine (هيكل) | 46,640 |
| `hellkid.atlas` | atlas | `game/game/images/monsters/hellkid/spine/hellkid.atlas` | موارد — Spine (أطلس) | 3,130 |
| `hellkid.json` | json | `game/game/images/monsters/hellkid/spine/hellkid.json` | موارد — بيانات Spine (هيكل) | 58,790 |
| `hogsworth.atlas` | atlas | `game/game/images/monsters/hogsworth/spine/hogsworth.atlas` | موارد — Spine (أطلس) | 1,048 |
| `hogsworth.json` | json | `game/game/images/monsters/hogsworth/spine/hogsworth.json` | موارد — بيانات Spine (هيكل) | 63,352 |
| `hogsworth_cowboy.atlas` | atlas | `game/game/images/monsters/hogsworth_cowboy/spine/hogsworth_cowboy.atlas` | موارد — Spine (أطلس) | 3,276 |
| `hogsworth_cowboy.json` | json | `game/game/images/monsters/hogsworth_cowboy/spine/hogsworth_cowboy.json` | موارد — بيانات Spine (هيكل) | 29,688 |
| `hothoof.atlas` | atlas | `game/game/images/monsters/hothoof/spine/hothoof.atlas` | موارد — Spine (أطلس) | 2,389 |
| `hothoof.json` | json | `game/game/images/monsters/hothoof/spine/hothoof.json` | موارد — بيانات Spine (هيكل) | 30,395 |
| `inknight.atlas` | atlas | `game/game/images/monsters/inknight/spine/inknight.atlas` | موارد — Spine (أطلس) | 1,550 |
| `inknight.json` | json | `game/game/images/monsters/inknight/spine/inknight.json` | موارد — بيانات Spine (هيكل) | 17,811 |
| `inknight_prism.atlas` | atlas | `game/game/images/monsters/inknight_prism/spine/inknight_prism.atlas` | موارد — Spine (أطلس) | 1,734 |
| `inknight_prism.json` | json | `game/game/images/monsters/inknight_prism/spine/inknight_prism.json` | موارد — بيانات Spine (هيكل) | 17,811 |
| `karaggon_waverider.atlas` | atlas | `game/game/images/monsters/karaggon_waverider/spine/karaggon_waverider.atlas` | موارد — Spine (أطلس) | 1,563 |
| `karaggon_waverider.json` | json | `game/game/images/monsters/karaggon_waverider/spine/karaggon_waverider.json` | موارد — بيانات Spine (هيكل) | 22,437 |
| `kyuubi.atlas` | atlas | `game/game/images/monsters/kyuubi/spine/kyuubi.atlas` | موارد — Spine (أطلس) | 2,084 |
| `kyuubi.json` | json | `game/game/images/monsters/kyuubi/spine/kyuubi.json` | موارد — بيانات Spine (هيكل) | 83,882 |
| `kyuubi_sakura.atlas` | atlas | `game/game/images/monsters/kyuubi_sakura/spine/kyuubi_sakura.atlas` | موارد — Spine (أطلس) | 2,331 |
| `kyuubi_sakura.json` | json | `game/game/images/monsters/kyuubi_sakura/spine/kyuubi_sakura.json` | موارد — بيانات Spine (هيكل) | 84,164 |
| `lavasteed.atlas` | atlas | `game/game/images/monsters/lavasteed/spine/lavasteed.atlas` | موارد — Spine (أطلس) | 4,676 |
| `lavasteed.json` | json | `game/game/images/monsters/lavasteed/spine/lavasteed.json` | موارد — بيانات Spine (هيكل) | 74,571 |
| `lilabaa_oracle.atlas` | atlas | `game/game/images/monsters/lilabaa_oracle/spine/lilabaa_oracle.atlas` | موارد — Spine (أطلس) | 1,495 |
| `lilabaa_oracle.json` | json | `game/game/images/monsters/lilabaa_oracle/spine/lilabaa_oracle.json` | موارد — بيانات Spine (هيكل) | 54,896 |
| `lulabaa_oracle.atlas` | atlas | `game/game/images/monsters/lulabaa_oracle/spine/lulabaa_oracle.atlas` | موارد — Spine (أطلس) | 1,922 |
| `lulabaa_oracle.json` | json | `game/game/images/monsters/lulabaa_oracle/spine/lulabaa_oracle.json` | موارد — بيانات Spine (هيكل) | 44,190 |
| `lunarva.atlas` | atlas | `game/game/images/monsters/lunarva/spine/lunarva.atlas` | موارد — Spine (أطلس) | 661 |
| `lunarva.json` | json | `game/game/images/monsters/lunarva/spine/lunarva.json` | موارد — بيانات Spine (هيكل) | 43,943 |
| `lunarva_rosequartz.atlas` | atlas | `game/game/images/monsters/lunarva_rosequartz/spine/lunarva_rosequartz.atlas` | موارد — Spine (أطلس) | 934 |
| `lunarva_rosequartz.json` | json | `game/game/images/monsters/lunarva_rosequartz/spine/lunarva_rosequartz.json` | موارد — بيانات Spine (هيكل) | 43,943 |
| `lynix.atlas` | atlas | `game/game/images/monsters/lynix/spine/lynix.atlas` | موارد — Spine (أطلس) | 2,460 |
| `lynix.json` | json | `game/game/images/monsters/lynix/spine/lynix.json` | موارد — بيانات Spine (هيكل) | 41,984 |
| `lynix_horangi.atlas` | atlas | `game/game/images/monsters/lynix_horangi/spine/lynix_horangi.atlas` | موارد — Spine (أطلس) | 2,468 |
| `lynix_horangi.json` | json | `game/game/images/monsters/lynix_horangi/spine/lynix_horangi.json` | موارد — بيانات Spine (هيكل) | 41,156 |
| `maboobun_wedding.atlas` | atlas | `game/game/images/monsters/maboobun_wedding/spine/maboobun_wedding.atlas` | موارد — Spine (أطلس) | 649 |
| `maboobun_wedding.json` | json | `game/game/images/monsters/maboobun_wedding/spine/maboobun_wedding.json` | موارد — بيانات Spine (هيكل) | 36,428 |
| `madambrella.atlas` | atlas | `game/game/images/monsters/madambrella/spine/madambrella.atlas` | موارد — Spine (أطلس) | 1,656 |
| `madambrella.json` | json | `game/game/images/monsters/madambrella/spine/madambrella.json` | موارد — بيانات Spine (هيكل) | 45,004 |
| `madambrella_seamaiden.atlas` | atlas | `game/game/images/monsters/madambrella_seamaiden/spine/madambrella_seamaiden.atlas` | موارد — Spine (أطلس) | 2,837 |
| `madambrella_seamaiden.json` | json | `game/game/images/monsters/madambrella_seamaiden/spine/madambrella_seamaiden.json` | موارد — بيانات Spine (هيكل) | 18,068 |
| `mcjiggle.atlas` | atlas | `game/game/images/monsters/mcjiggle/spine/mcjiggle.atlas` | موارد — Spine (أطلس) | 982 |
| `mcjiggle.json` | json | `game/game/images/monsters/mcjiggle/spine/mcjiggle.json` | موارد — بيانات Spine (هيكل) | 63,760 |
| `mirrage.atlas` | atlas | `game/game/images/monsters/mirrage/spine/mirrage.atlas` | موارد — Spine (أطلس) | 3,217 |
| `mirrage.json` | json | `game/game/images/monsters/mirrage/spine/mirrage.json` | موارد — بيانات Spine (هيكل) | 64,844 |
| `mirrip.atlas` | atlas | `game/game/images/monsters/mirrip/spine/mirrip.atlas` | موارد — Spine (أطلس) | 1,020 |
| `mirrip.json` | json | `game/game/images/monsters/mirrip/spine/mirrip.json` | موارد — بيانات Spine (هيكل) | 32,388 |
| `missbrella.atlas` | atlas | `game/game/images/monsters/missbrella/spine/missbrella.atlas` | موارد — Spine (أطلس) | 1,429 |
| `missbrella.json` | json | `game/game/images/monsters/missbrella/spine/missbrella.json` | موارد — بيانات Spine (هيكل) | 28,108 |
| `missbrella_seamaiden.atlas` | atlas | `game/game/images/monsters/missbrella_seamaiden/spine/missbrella_seamaiden.atlas` | موارد — Spine (أطلس) | 838 |
| `missbrella_seamaiden.json` | json | `game/game/images/monsters/missbrella_seamaiden/spine/missbrella_seamaiden.json` | موارد — بيانات Spine (هيكل) | 21,548 |
| `moodenga.atlas` | atlas | `game/game/images/monsters/moodenga/spine/moodenga.atlas` | موارد — Spine (أطلس) | 1,347 |
| `moodenga.json` | json | `game/game/images/monsters/moodenga/spine/moodenga.json` | موارد — بيانات Spine (هيكل) | 101,396 |
| `moodenga_melonpan.atlas` | atlas | `game/game/images/monsters/moodenga_melonpan/spine/moodenga_melonpan.atlas` | موارد — Spine (أطلس) | 1,523 |
| `moodenga_melonpan.json` | json | `game/game/images/monsters/moodenga_melonpan/spine/moodenga_melonpan.json` | موارد — بيانات Spine (هيكل) | 101,109 |
| `mootabak.atlas` | atlas | `game/game/images/monsters/mootabak/spine/mootabak.atlas` | موارد — Spine (أطلس) | 875 |
| `mootabak.json` | json | `game/game/images/monsters/mootabak/spine/mootabak.json` | موارد — بيانات Spine (هيكل) | 64,061 |
| `mootabak_melonpan.atlas` | atlas | `game/game/images/monsters/mootabak_melonpan/spine/mootabak_melonpan.atlas` | موارد — Spine (أطلس) | 1,268 |
| `mootabak_melonpan.json` | json | `game/game/images/monsters/mootabak_melonpan/spine/mootabak_melonpan.json` | موارد — بيانات Spine (هيكل) | 62,924 |
| `mouskrow_coral.atlas` | atlas | `game/game/images/monsters/mouskrow_coral/spine/mouskrow_coral.atlas` | موارد — Spine (أطلس) | 983 |
| `mouskrow_coral.json` | json | `game/game/images/monsters/mouskrow_coral/spine/mouskrow_coral.json` | موارد — بيانات Spine (هيكل) | 35,601 |
| `mousummit_coral.atlas` | atlas | `game/game/images/monsters/mousummit_coral/spine/mousummit_coral.atlas` | موارد — Spine (أطلس) | 1,404 |
| `mousummit_coral.json` | json | `game/game/images/monsters/mousummit_coral/spine/mousummit_coral.json` | موارد — بيانات Spine (هيكل) | 43,013 |
| `myubi.atlas` | atlas | `game/game/images/monsters/myubi/spine/myubi.atlas` | موارد — Spine (أطلس) | 1,661 |
| `myubi.json` | json | `game/game/images/monsters/myubi/spine/myubi.json` | موارد — بيانات Spine (هيكل) | 21,191 |
| `myubi_sakura.atlas` | atlas | `game/game/images/monsters/myubi_sakura/spine/myubi_sakura.atlas` | موارد — Spine (أطلس) | 1,805 |
| `myubi_sakura.json` | json | `game/game/images/monsters/myubi_sakura/spine/myubi_sakura.json` | موارد — بيانات Spine (هيكل) | 21,251 |
| `neblin.atlas` | atlas | `game/game/images/monsters/neblin/spine/neblin.atlas` | موارد — Spine (أطلس) | 1,562 |
| `neblin.json` | json | `game/game/images/monsters/neblin/spine/neblin.json` | موارد — بيانات Spine (هيكل) | 36,970 |
| `nebulos.atlas` | atlas | `game/game/images/monsters/nebulos/spine/nebulos.atlas` | موارد — Spine (أطلس) | 3,290 |
| `nebulos.json` | json | `game/game/images/monsters/nebulos/spine/nebulos.json` | موارد — بيانات Spine (هيكل) | 70,700 |
| `nerverack_prism.atlas` | atlas | `game/game/images/monsters/nerverack_prism/spine/nerverack_prism.atlas` | موارد — Spine (أطلس) | 1,347 |
| `nerverack_prism.json` | json | `game/game/images/monsters/nerverack_prism/spine/nerverack_prism.json` | موارد — بيانات Spine (هيكل) | 18,860 |
| `noctynx.atlas` | atlas | `game/game/images/monsters/noctynx/spine/noctynx.atlas` | موارد — Spine (أطلس) | 2,865 |
| `noctynx.json` | json | `game/game/images/monsters/noctynx/spine/noctynx.json` | موارد — بيانات Spine (هيكل) | 46,960 |
| `noctynx_horangi.atlas` | atlas | `game/game/images/monsters/noctynx_horangi/spine/noctynx_horangi.atlas` | موارد — Spine (أطلس) | 2,918 |
| `noctynx_horangi.json` | json | `game/game/images/monsters/noctynx_horangi/spine/noctynx_horangi.json` | موارد — بيانات Spine (هيكل) | 46,772 |
| `nosferax.atlas` | atlas | `game/game/images/monsters/nosferax/spine/nosferax.atlas` | موارد — Spine (أطلس) | 2,043 |
| `nosferax.json` | json | `game/game/images/monsters/nosferax/spine/nosferax.json` | موارد — بيانات Spine (هيكل) | 67,161 |
| `nosfyretu.atlas` | atlas | `game/game/images/monsters/nosfyretu/spine/nosfyretu.atlas` | موارد — Spine (أطلس) | 2,318 |
| `nosfyretu.json` | json | `game/game/images/monsters/nosfyretu/spine/nosfyretu.json` | موارد — بيانات Spine (هيكل) | 97,801 |
| `pelijet_garuda.atlas` | atlas | `game/game/images/monsters/pelijet_garuda/spine/pelijet_garuda.atlas` | موارد — Spine (أطلس) | 1,593 |
| `pelijet_garuda.json` | json | `game/game/images/monsters/pelijet_garuda/spine/pelijet_garuda.json` | موارد — بيانات Spine (هيكل) | 37,473 |
| `petirex_bowshi.atlas` | atlas | `game/game/images/monsters/petirex_bowshi/spine/petirex_bowshi.atlas` | موارد — Spine (أطلس) | 834 |
| `petirex_bowshi.json` | json | `game/game/images/monsters/petirex_bowshi/spine/petirex_bowshi.json` | موارد — بيانات Spine (هيكل) | 14,345 |
| `pinathotlada_badam.atlas` | atlas | `game/game/images/monsters/pinathotlada_badam/spine/pinathotlada_badam.atlas` | موارد — Spine (أطلس) | 485 |
| `pinathotlada_badam.json` | json | `game/game/images/monsters/pinathotlada_badam/spine/pinathotlada_badam.json` | موارد — بيانات Spine (هيكل) | 12,211 |
| `ranzap_demiurge.atlas` | atlas | `game/game/images/monsters/ranzap_demiurge/spine/ranzap_demiurge.atlas` | موارد — Spine (أطلس) | 1,473 |
| `ranzap_demiurge.json` | json | `game/game/images/monsters/ranzap_demiurge/spine/ranzap_demiurge.json` | موارد — بيانات Spine (هيكل) | 32,300 |
| `rexsaur_bowshi.atlas` | atlas | `game/game/images/monsters/rexsaur_bowshi/spine/rexsaur_bowshi.atlas` | موارد — Spine (أطلس) | 767 |
| `rexsaur_bowshi.json` | json | `game/game/images/monsters/rexsaur_bowshi/spine/rexsaur_bowshi.json` | موارد — بيانات Spine (هيكل) | 36,950 |
| `riffoon.atlas` | atlas | `game/game/images/monsters/riffoon/spine/riffoon.atlas` | موارد — Spine (أطلس) | 918 |
| `riffoon.json` | json | `game/game/images/monsters/riffoon/spine/riffoon.json` | موارد — بيانات Spine (هيكل) | 25,916 |
| `rockoon.atlas` | atlas | `game/game/images/monsters/rockoon/spine/rockoon.atlas` | موارد — Spine (أطلس) | 1,607 |
| `rockoon.json` | json | `game/game/images/monsters/rockoon/spine/rockoon.json` | موارد — بيانات Spine (هيكل) | 44,849 |
| `sahibun_wedding.atlas` | atlas | `game/game/images/monsters/sahibun_wedding/spine/sahibun_wedding.atlas` | موارد — Spine (أطلس) | 1,812 |
| `sahibun_wedding.json` | json | `game/game/images/monsters/sahibun_wedding/spine/sahibun_wedding.json` | موارد — بيانات Spine (هيكل) | 38,536 |
| `sephanix_garuda.atlas` | atlas | `game/game/images/monsters/sephanix_garuda/spine/sephanix_garuda.atlas` | موارد — Spine (أطلس) | 1,006 |
| `sephanix_garuda.json` | json | `game/game/images/monsters/sephanix_garuda/spine/sephanix_garuda.json` | موارد — بيانات Spine (هيكل) | 19,686 |
| `shinopi.atlas` | atlas | `game/game/images/monsters/shinopi/spine/shinopi.atlas` | موارد — Spine (أطلس) | 2,699 |
| `shinopi.json` | json | `game/game/images/monsters/shinopi/spine/shinopi.json` | موارد — بيانات Spine (هيكل) | 33,574 |
| `shinopi_subzero.atlas` | atlas | `game/game/images/monsters/shinopi_subzero/spine/shinopi_subzero.atlas` | موارد — Spine (أطلس) | 2,706 |
| `shinopi_subzero.json` | json | `game/game/images/monsters/shinopi_subzero/spine/shinopi_subzero.json` | موارد — بيانات Spine (هيكل) | 33,574 |
| `sipzap_demiurge.atlas` | atlas | `game/game/images/monsters/sipzap_demiurge/spine/sipzap_demiurge.atlas` | موارد — Spine (أطلس) | 805 |
| `sipzap_demiurge.json` | json | `game/game/images/monsters/sipzap_demiurge/spine/sipzap_demiurge.json` | موارد — بيانات Spine (هيكل) | 53,279 |
| `slomail.atlas` | atlas | `game/game/images/monsters/slomail/spine/slomail.atlas` | موارد — Spine (أطلس) | 1,163 |
| `slomail.json` | json | `game/game/images/monsters/slomail/spine/slomail.json` | موارد — بيانات Spine (هيكل) | 22,412 |
| `slomail_goalie.atlas` | atlas | `game/game/images/monsters/slomail_goalie/spine/slomail_goalie.atlas` | موارد — Spine (أطلس) | 2,478 |
| `slomail_goalie.json` | json | `game/game/images/monsters/slomail_goalie/spine/slomail_goalie.json` | موارد — بيانات Spine (هيكل) | 46,778 |
| `slopost.atlas` | atlas | `game/game/images/monsters/slopost/spine/slopost.atlas` | موارد — Spine (أطلس) | 1,522 |
| `slopost.json` | json | `game/game/images/monsters/slopost/spine/slopost.json` | موارد — بيانات Spine (هيكل) | 78,205 |
| `slopost_goalie.atlas` | atlas | `game/game/images/monsters/slopost_goalie/spine/slopost_goalie.atlas` | موارد — Spine (أطلس) | 2,144 |
| `slopost_goalie.json` | json | `game/game/images/monsters/slopost_goalie/spine/slopost_goalie.json` | موارد — بيانات Spine (هيكل) | 49,736 |
| `slumbie.atlas` | atlas | `game/game/images/monsters/slumbie/spine/slumbie.atlas` | موارد — Spine (أطلس) | 641 |
| `slumbie.json` | json | `game/game/images/monsters/slumbie/spine/slumbie.json` | موارد — بيانات Spine (هيكل) | 21,718 |
| `slumbie_forest.atlas` | atlas | `game/game/images/monsters/slumbie_forest/spine/slumbie_forest.atlas` | موارد — Spine (أطلس) | 868 |
| `slumbie_forest.json` | json | `game/game/images/monsters/slumbie_forest/spine/slumbie_forest.json` | موارد — بيانات Spine (هيكل) | 24,065 |
| `slumbro.atlas` | atlas | `game/game/images/monsters/slumbro/spine/slumbro.atlas` | موارد — Spine (أطلس) | 380 |
| `slumbro.json` | json | `game/game/images/monsters/slumbro/spine/slumbro.json` | موارد — بيانات Spine (هيكل) | 13,781 |
| `slumbro_forest.atlas` | atlas | `game/game/images/monsters/slumbro_forest/spine/slumbro_forest.atlas` | موارد — Spine (أطلس) | 686 |
| `slumbro_forest.json` | json | `game/game/images/monsters/slumbro_forest/spine/slumbro_forest.json` | موارد — بيانات Spine (هيكل) | 19,351 |
| `snaxolotl.atlas` | atlas | `game/game/images/monsters/snaxolotl/spine/snaxolotl.atlas` | موارد — Spine (أطلس) | 758 |
| `snaxolotl.json` | json | `game/game/images/monsters/snaxolotl/spine/snaxolotl.json` | موارد — بيانات Spine (هيكل) | 47,780 |
| `sniblet.atlas` | atlas | `game/game/images/monsters/sniblet/spine/sniblet.atlas` | موارد — Spine (أطلس) | 3,020 |
| `sniblet.json` | json | `game/game/images/monsters/sniblet/spine/sniblet.json` | موارد — بيانات Spine (هيكل) | 14,283 |
| `sniblet_prism.atlas` | atlas | `game/game/images/monsters/sniblet_prism/spine/sniblet_prism.atlas` | موارد — Spine (أطلس) | 3,035 |
| `sniblet_prism.json` | json | `game/game/images/monsters/sniblet_prism/spine/sniblet_prism.json` | موارد — بيانات Spine (هيكل) | 14,288 |
| `toadware.atlas` | atlas | `game/game/images/monsters/toadware/spine/toadware.atlas` | موارد — Spine (أطلس) | 2,618 |
| `toadware.json` | json | `game/game/images/monsters/toadware/spine/toadware.json` | موارد — بيانات Spine (هيكل) | 51,426 |
| `tropina_badam.atlas` | atlas | `game/game/images/monsters/tropina_badam/spine/tropina_badam.atlas` | موارد — Spine (أطلس) | 668 |
| `tropina_badam.json` | json | `game/game/images/monsters/tropina_badam/spine/tropina_badam.json` | موارد — بيانات Spine (هيكل) | 29,707 |
| `turtlelisk_waverider.atlas` | atlas | `game/game/images/monsters/turtlelisk_waverider/spine/turtlelisk_waverider.atlas` | موارد — Spine (أطلس) | 973 |
| `turtlelisk_waverider.json` | json | `game/game/images/monsters/turtlelisk_waverider/spine/turtlelisk_waverider.json` | موارد — بيانات Spine (هيكل) | 13,778 |
| `wreckore_prism.atlas` | atlas | `game/game/images/monsters/wreckore_prism/spine/wreckore_prism.atlas` | موارد — Spine (أطلس) | 2,571 |
| `wreckore_prism.json` | json | `game/game/images/monsters/wreckore_prism/spine/wreckore_prism.json` | موارد — بيانات Spine (هيكل) | 45,510 |
| `zapion.atlas` | atlas | `game/game/images/monsters/zapion/spine/zapion.atlas` | موارد — Spine (أطلس) | 5,396 |
| `zapion.json` | json | `game/game/images/monsters/zapion/spine/zapion.json` | موارد — بيانات Spine (هيكل) | 38,126 |
| `zapion_subzero.atlas` | atlas | `game/game/images/monsters/zapion_subzero/spine/zapion_subzero.atlas` | موارد — Spine (أطلس) | 5,399 |
| `zapion_subzero.json` | json | `game/game/images/monsters/zapion_subzero/spine/zapion_subzero.json` | موارد — بيانات Spine (هيكل) | 38,126 |
| `player_indicator.atlas` | atlas | `game/game/scene-avatars/player_indicator.atlas` | موارد — Spine (أطلس) | 418 |
| `fx_blackhole.atlas` | atlas | `game/game/spine/blackhole_tiles/fx_blackhole.atlas` | موارد — Spine (أطلس) | 200 |
| `fx_blackhole.json` | json | `game/game/spine/blackhole_tiles/fx_blackhole.json` | موارد — بيانات Spine (هيكل) | 4,076 |
| `bomb_countdown.atlas` | atlas | `game/game/spine/bomb_tiles/bomb_countdown.atlas` | موارد — Spine (أطلس) | 1,029 |
| `bomb_countdown.json` | json | `game/game/spine/bomb_tiles/bomb_countdown.json` | موارد — بيانات Spine (هيكل) | 11,360 |
| `attack_down.atlas` | atlas | `game/game/spine/buff/attack_down.atlas` | موارد — Spine (أطلس) | 815 |
| `attack_down.json` | json | `game/game/spine/buff/attack_down.json` | موارد — بيانات Spine (هيكل) | 14,653 |
| `attack_up.atlas` | atlas | `game/game/spine/buff/attack_up.atlas` | موارد — Spine (أطلس) | 386 |
| `attack_up.json` | json | `game/game/spine/buff/attack_up.json` | موارد — بيانات Spine (هيكل) | 9,345 |
| `heal_up.atlas` | atlas | `game/game/spine/buff/heal_up.atlas` | موارد — Spine (أطلس) | 171 |
| `heal_up.json` | json | `game/game/spine/buff/heal_up.json` | موارد — بيانات Spine (هيكل) | 6,169 |
| `fx_sonar.atlas` | atlas | `game/game/spine/echo_tiles/fx_sonar.atlas` | موارد — Spine (أطلس) | 237 |
| `fx_sonar.json` | json | `game/game/spine/echo_tiles/fx_sonar.json` | موارد — بيانات Spine (هيكل) | 6,706 |
| `bomb_explode.atlas` | atlas | `game/game/spine/explosion_tiles/bomb_explode.atlas` | موارد — Spine (أطلس) | 296 |
| `bomb_explode.json` | json | `game/game/spine/explosion_tiles/bomb_explode.json` | موارد — بيانات Spine (هيكل) | 5,958 |
| `fx_glitch.atlas` | atlas | `game/game/spine/glitch_tiles/fx_glitch.atlas` | موارد — Spine (أطلس) | 200 |
| `fx_glitch.json` | json | `game/game/spine/glitch_tiles/fx_glitch.json` | موارد — بيانات Spine (هيكل) | 4,076 |
| `lunar_dust.atlas` | atlas | `game/game/spine/lunardust_tiles/lunar_dust.atlas` | موارد — Spine (أطلس) | 175 |
| `lunar_dust.json` | json | `game/game/spine/lunardust_tiles/lunar_dust.json` | موارد — بيانات Spine (هيكل) | 7,665 |
| `fx_snowflakes.atlas` | atlas | `game/game/spine/snow_tiles/fx_snowflakes.atlas` | موارد — Spine (أطلس) | 142 |
| `fx_snowflakes.json` | json | `game/game/spine/snow_tiles/fx_snowflakes.json` | موارد — بيانات Spine (هيكل) | 7,665 |
| `fx_shiny.atlas` | atlas | `game/game/spine/sparkles/fx_shiny.atlas` | موارد — Spine (أطلس) | 594 |
| `fx_shiny.json` | json | `game/game/spine/sparkles/fx_shiny.json` | موارد — بيانات Spine (هيكل) | 35,943 |
| `wild_tile.atlas` | atlas | `game/game/spine/wild_tiles/wild_tile.atlas` | موارد — Spine (أطلس) | 975 |
| `wild_tile.json` | json | `game/game/spine/wild_tiles/wild_tile.json` | موارد — بيانات Spine (هيكل) | 13,936 |

## أرشيف المصدر — 1 ملف

الحزمة الأصلية المضغوطة كما نُزّلت من الشبكة، محفوظة للرجوع إليها.

| اسم الملف | الصيغة | المسار | التصنيف | الحجم (بايت) |
|---|---|---|---|---:|
| `bundle.zip` | zip | `bundle.zip` | أرشيف المصدر (الحزمة الأصلية كما نُزّلت) | 4,703,633 |
