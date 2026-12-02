# FideLite

*[Türkçe ↓](#türkçe)*

A full-FIDE chess arbiter in **1,527 bytes** of plain JavaScript — no dependencies, no install,
no server. Packed into a playable game with a clickable board, a clock and indicators, it comes
to **2.4 KB**.

The exhibit build, for playing or sharing:
[`builds/FideLite.html`](builds/FideLite.html) — a single 2.4 KB HTML file with
every rule, a clickable board and a live clock, running on any device with a browser.

**→ [www.fidelite.art](https://www.fidelite.art)** — playable builds, the rulebook, a line-by-line
source analysis, tests and measurements.

## What this is

Two humans play on the same screen. The engine never suggests a move; it arbitrates the game. Its
only job is to decide whether a move is legal and whether the game is over. No evaluation function,
no search tree, no opening book — this is not a bot engine but an arbiter engine.

Castling, en passant, choice of promotion piece, stalemate, dead position, threefold and fivefold
repetition, the 50- and 75-move rules, draw by agreement, claims, flag fall and resignation are all
implemented in full, and the engine reports which of
[fifteen results](https://www.fidelite.art/#codes) actually occurred.

The one article left partial is the **blocked-position case of 5.2.2** — positions where the
material is sufficient but mate is impossible all the same. When only kings and pawns are left on
the board the engine decides whether the position is blocked; measured coverage is **93%**. The
direction matters as much as the number: every position it calls dead really is dead, and anything
it does not recognise it plays on.

An extension covering the rest was designed and measured in the previous generation. It took
**782 bytes more**, so the return per byte fell by a factor of twenty-four; it also cost speed, and
— because a bishop turns the question into a third unknown — it puts the engine's only proved
property at risk. Rewritten for the 0x88 board, it stood in the engine for a while (**+333 bytes**)
and was then taken out. It is shelved, not lost: it lives on in
[LUX's engine](builds/special/engine_lux.js). [The full argument is on the site.](https://www.fidelite.art/#dead)

## Why it matters

Across the Lichess open database, up to 31 October 2026, Miguel Ambrona's CHA-Solver counted
**204,484** games that were decided wrongly. This engine gets **200,769** of them right. Of the 3,715
it misses, 3,677 have a bishop on the board; the other 38 are king-and-pawn endings that the
blocked scan does not recognise and the 9-ply search cannot close.
[Chess LUX](https://github.com/cuneytinann/Chess-LUX), a sibling project on `engine_4x` with a looser byte budget, extends
the lock detector to bishops and buried pieces, gives the search a far larger budget, and closes all but 2
of them — 3,702 with its lock scan, 11 with the search: the right verdict in 204,482 of the
204,484 games (99.999%).

The difference fits in one sentence: **the platforms look at the board at the moment the flag fell;
the book asks what that board is forced to become.**

## The files

| File | Bytes | What it is |
| --- | --- | --- |
| `builds/engine.js` | 1,527 | The rule engine. One line, no front end. |
| `builds/engine_4x.js` | 1,644 | The same rules, +117 bytes, 3.5 times the speed in move generation, about 6 times in adjudication. |
| `builds/engine_string.js` | 1,721 | The same rules on a board of FEN letters instead of numbers. |
| `builds/special/engine_onlyMoveGenerator.js` | 653 | The move-generating core alone — `C`, `G`, `T`, `U`, `L`, `M`: whether a move is legal, and playing it; no verdict. It is all that perft actually tests. [Details.](https://www.fidelite.art/#movegen) |
| `builds/special/engine_lux.js` | 2,387 | LUX's engine set apart: `engine_4x` with Chess960 castling, the wider lock detector, a dead-position search after every move and the Armageddon rules. [Where the 743 bytes go.](https://www.fidelite.art/#luxengine) |

Every file under `builds/` runs on its own — download an HTML file and double-click
it. The `.cjs` builds run in a terminal with `node`.

**Eleven front ends carry the full arbiter.** `L3` and `L3_light` are played by clicking;
`numerical`, `prompt`, `prompt_blindfold`, `input`, `input_blindfold`, `prompt_string_a1`,
`prompt_string` and two terminal builds take moves as text. The rules are identical in all
eleven. The packed form, [`L3_packed`](builds/FideLite.html), is `L3` itself; its unpacker
relies on `with` and `eval`. `L1` and `L2` vary the *rules* instead of the interface; each has its own set of
front ends, and both sit outside the claim. `builds/special/` holds what sits off the ladder: the
builds of six sibling projects, each with a repository of its own ([Lichess-equivalent](https://github.com/cuneytinann/Lichess-equivalent), [Chesscom-equivalent](https://github.com/cuneytinann/Chesscom-equivalent),
[ChessMiniature](https://github.com/cuneytinann/ChessMiniature), [chessinbytes](https://github.com/cuneytinann/chessinbytes), [Chess-LUX](https://github.com/cuneytinann/Chess-LUX) and [Aybars_ChessAI](https://github.com/cuneytinann/Aybars_ChessAI) — the last is
`L2_aybars_2500`, the bot build of `L2`); the bot build of `L1`, `L1_1250elo`; and Toledo's program with the bot written against it.
[Details.](https://www.fidelite.art/#builds)

## Detailed documentation

Everything below is on the site, in English and Turkish.

| Topic | Link |
| --- | --- |
| The code, its worth, and the craft of Golfstack | [/#golfstack](https://www.fidelite.art/#golfstack) |
| The story — carving the marble | [/#story](https://www.fidelite.art/#story) |
| How the rules read, article by article | [/#rules](https://www.fidelite.art/#rules) |
| Dead position — 5.2.2 and its three branches | [/#deadpos](https://www.fidelite.art/#deadpos) |
| Flag fall, resignation and the possibility of mate — 5.1.2 and 6.9 | [/#flag](https://www.fidelite.art/#flag) |
| Claims and agreement — 9.1, 9.2, 9.3 and 9.5 | [/#claims](https://www.fidelite.art/#claims) |
| Federation differences — FIDE, USCF and the platforms | [/#federations](https://www.fidelite.art/#federations) |
| A proposed hybrid ruleset — FIDE and USCF combined | [/#hybrid](https://www.fidelite.art/#hybrid) |
| Rules that change the frame — Chess960, time controls, draw-offer periods, Armageddon | [/#frame](https://www.fidelite.art/#frame) |
| The builds — three axes (interface, rules, bot) and the `L3` family | [/#builds](https://www.fidelite.art/#builds) |
| The fifteen result codes | [/#codes](https://www.fidelite.art/#codes) |
| How the `L3` builds are played | [/#gameplay](https://www.fidelite.art/#gameplay) |
| `L1` and `L2` — the lower rule levels | [/#levels](https://www.fidelite.art/#levels) |
| Off the ladder — sibling projects, bots and Toledo | [/#special](https://www.fidelite.art/#special) |
| Engine structure, board representation, driver API | [/#engine](https://www.fidelite.art/#engine) |
| Line-by-line source analysis | [/#flow](https://www.fidelite.art/#flow) |
| The pipeline of endings — which result wins when two coincide | [/#endings](https://www.fidelite.art/#endings) |
| Perft tests, and running them yourself | [/#tests](https://www.fidelite.art/#tests) |
| Testing the verdicts — the Arbiter | [/#arbiter](https://www.fidelite.art/#arbiter) |
| `engine_4x` and the speed measurements | [/#speed](https://www.fidelite.art/#speed) |
| The previous generation — the letter board | [/#letters](https://www.fidelite.art/#letters) |
| The move generator alone — 653 bytes | [/#movegen](https://www.fidelite.art/#movegen) |
| LUX's engine — where the 743 bytes go | [/#luxengine](https://www.fidelite.art/#luxengine) |
| Architectures tried and eliminated | [/#alternatives](https://www.fidelite.art/#alternatives) |
| The driver's three parsers — click, UCI, numeric | [/#parsing](https://www.fidelite.art/#parsing) |
| `L1`'s castling ledger — touched squares instead of rights | [/#castlebook](https://www.fidelite.art/#castlebook) |
| Setting up a position from FEN — `L1` | [/#fenload](https://www.fidelite.art/#fenload) |
| Packing, RegPack, obsolete techniques, quirks mode and the validator | [/#packing](https://www.fidelite.art/#packing) |
| Pitfalls and fragile spots | [/#pitfalls](https://www.fidelite.art/#pitfalls) |
| Simulations used while coding | [/#sims](https://www.fidelite.art/#sims) |
| Outside the engine — ParrotPuzzle and Unchecked | [/#extra](https://www.fidelite.art/#extra) |
| What every platform should have — CHA-Solver and more | [/#wishlist](https://www.fidelite.art/#wishlist) |

## Running the tests

The rule claims are checked with perft against published reference values: the CPW positions, van
Kervinck's tricky list, the 6,838-position Vajolet corpus, and a move-list comparison against
Stockfish — about **1.5 billion nodes, zero deviations**.

You do not have to take my word for it. [`test.zip`](https://www.fidelite.art/test.zip) (251 KB)
contains the suite, copies of the five engines, the Vajolet position list, eight clickable test
`.bat` files and the speed comparison (`bench.js` with `speed-comparison.bat`). Five of the eight runs need only Node; two need Stockfish, which is not in the
package; the tricky run uses it if it is there and falls back on reference values if not. On any other platform, `node test.js <command>`.
Each run asks which of the five engines to use (Enter takes `engine_4x.js`); `--engine=N` or `ENGINE=path` skips the question.

The fifth engine is LUX's (`--engine=5`). None of these runs reaches a lock detector: perft and
the CPW positions test move generation only, and there LUX's engine is `engine_4x` with Chess960
castling — on a standard board the same moves, written king onto rook — so it gives the same
numbers. Its wider detector is measured against CHA-Solver's games (above), not here.

## Testing the verdicts

Perft says nothing about how a game ends, and that is where an arbiter's hardest verdict lies: when
a flag falls or a player resigns, can the opponent still mate? The
[Arbiter](https://www.fidelite.art/arbiter) asks that question in bulk. Like the builds, it is a
single HTML file ([`arbiter/Arbiter.html`](arbiter/Arbiter.html)): it judges each position with the
engine's own `F`, shows which test settled it, and compares the result with a reference — a
CHA-Solver label, or a file in which every row is a draw. Nothing to install, and nothing leaves the
browser. The CHA-Solver figures above were measured with it; CHA-Solver's game list and its own
labelled test sets are in [`arbiter/`](arbiter/). [Details.](https://www.fidelite.art/#arbiter)

## Licence

MIT — see [LICENSE](LICENSE). The claim is falsifiable and should be: it falls the moment someone
ships something smaller. Until then it stands.

---

# Türkçe

Tam FIDE kurallı satranç hakem motoru, **1.527 bayt** saf JavaScript — bağımlılık yok, kurulum
yok, sunucu yok. Tıklanabilir tahtası, saati ve göstergeleriyle paketlenip oynanabilir bir oyuna
dönüştüğünde **2,4 KB**.

Oynamak ya da paylaşmak için sergi sürümü:
[`builds/FideLite.html`](builds/FideLite.html) — 2,4 KB'lık tek bir HTML dosyası;
bütün kurallar, tıklanan tahta ve canlı saatle tarayıcısı olan her cihazda çalışır.

**→ [www.fidelite.art/tr](https://www.fidelite.art/tr)** — oynanabilir sürümler, kural kitabı,
satır satır kaynak çözümlemesi, testler ve ölçümler.

## Ne bu

İki insan aynı ekranda oynar. Motor hamle önermez, oyunu yönetir: tek işi hamlenin kurallara uygun
olup olmadığına ve oyunun bitip bitmediğine karar vermektir. Değerlendirme fonksiyonu, arama ağacı,
açılış kitabı yok — bu bir bot motoru değil, hakem motoru.

Rok, geçerken alma, seçimli terfi, pat, ölü pozisyon, üçlü ve beşli tekrar, 50 ve 75 hamle,
anlaşmalı beraberlik, talep, süre ve terk eksiksiz uygulanır ve motor
[on beş sonuçtan](https://www.fidelite.art/tr#codes) hangisi geldiyse onu adıyla bildirir.

Kısmi kalan tek madde **5.2.2'nin kilitli pozisyon hâli** — materyalin yeterli olduğu ama matın
yine de imkânsız olduğu pozisyonlar. Tahtada yalnız şah ve piyon kaldığında motor pozisyonun
kilitli olup olmadığına karar veriyor; ölçülen kapsama **%93**. Yön de sayı kadar önemli: motorun
ölü dediği her pozisyon gerçekten ölüdür, tanımadığını oynatmaya devam eder.

Kalanı kapatan bir genişletme önceki nesilde tasarlandı ve ölçüldü. **782 bayt daha** tutuyordu,
yani bayt başına getiri yirmi dört kat düşüyordu; hızı da aşağı çekiyordu ve fil soruyu üçüncü bir
bilinmeyene dönüştürdüğü için motorun tek ispatlı özelliğini riske atıyor. 0x88 tahtası için yeniden
yazılıp bir süre motorda durdu (**+333 bayt**), sonra çıkarıldı. Askıda, kaybolmuş değil:
[LUX'un motorunda](builds/special/engine_lux.js) yaşıyor. [Ayrıntılı gerekçe sitede.](https://www.fidelite.art/tr#dead)

## Neden önemli

Miguel Ambrona'nın CHA-Solver'ı Lichess açık veritabanını 31 Ekim 2026'ya kadar tarayıp **204.484** haksız
sonuçlanmış oyun saydı. Bu motor onların **200.769'unu** doğru karara
bağlıyor. Kaçırdığı 3.715 oyunun 3.677'sinde tahtada fil var; kalan 38'i, kilitli taramanın
tanımadığı ve 9 yarım hamlelik aramanın kapatamadığı şah-piyon oyunsonları. `engine_4x` üzerine, daha gevşek bir bayt bütçesiyle kurulu kardeş
proje
[Chess LUX](https://github.com/cuneytinann/Chess-LUX) kilitli pozisyon dedektörünü fillere ve gömülü taşlara genişletip aramaya
çok daha bol bir bütçe veriyor ve bunların 2'si dışında hepsini kapatıyor — 3.702'sini kilit
taramasıyla, 11'ini aramayla: 204.484 oyunun 204.482'sinde doğru hüküm (%99,999).

Fark tek cümleye sığıyor: **platformlar bayrak düştüğü andaki tahtaya bakıyor, kitap ise o tahtanın
zorunlu olarak neye dönüşeceğini soruyor.**

## Dosyalar

| Dosya | Bayt | Ne |
| --- | --- | --- |
| `builds/engine.js` | 1.527 | Kural motoru. Tek satır, önyüz yok. |
| `builds/engine_4x.js` | 1.644 | Aynı kurallar, +117 bayt, hamle üretiminde 3,5 kat, hükümde yaklaşık 6 kat hız. |
| `builds/engine_string.js` | 1.721 | Aynı kurallar, tahta sayı yerine FEN harfleriyle. |
| `builds/special/engine_onlyMoveGenerator.js` | 653 | Yalnızca hamle üreten çekirdek — `C`, `G`, `T`, `U`, `L`, `M`: hamle kurallara uygun mu, uygunsa oynanması; hüküm yok. Perft'in gerçekte sınadığı yalnızca bu. [Ayrıntı.](https://www.fidelite.art/tr#movegen) |
| `builds/special/engine_lux.js` | 2.387 | LUX'un ayrılmış motoru: Chess960 roku, geniş kilit dedektörü, her hamleden sonra ölü pozisyon araması ve armageddon kurallarıyla `engine_4x`. [743 bayt nereye gidiyor.](https://www.fidelite.art/tr#luxengine) |

`builds/` altındaki her dosya tek başına çalışır — HTML dosyasını indirip çift
tıklamak yeterli. `.cjs` sürümleri terminalde `node` ile koşar.

**On bir önyüz tam hakemi taşıyor.** `L3` ve `L3_light` tıklanarak oynanır; `numerical`,
`prompt`, `prompt_blindfold`, `input`, `input_blindfold`, `prompt_string_a1`, `prompt_string` ve
iki terminal sürümü hamleyi metin olarak alır. Kurallar on birinde de aynıdır. Paketli hâl,
[`L3_packed`](builds/FideLite.html), `L3`'ün kendisi; açıcısı `with` ve `eval`'e dayanıyor. `L1` ve `L2` arayüzü değil *kuralları*
değiştirir; her birinin kendi önyüzleri var, ikisi de iddianın dışındadır. `builds/special/`
merdivenin dışında kalanları tutar: her birinin kendi deposu olan altı kardeş projenin sürümleri
([Lichess-equivalent](https://github.com/cuneytinann/Lichess-equivalent), [Chesscom-equivalent](https://github.com/cuneytinann/Chesscom-equivalent), [ChessMiniature](https://github.com/cuneytinann/ChessMiniature),
[chessinbytes](https://github.com/cuneytinann/chessinbytes), [Chess-LUX](https://github.com/cuneytinann/Chess-LUX) ve [Aybars_ChessAI](https://github.com/cuneytinann/Aybars_ChessAI) — sonuncusu
`L2`'nin botlu sürümü `L2_aybars_2500`); `L1`'in botlu sürümü `L1_1250elo`; ve Toledo'nun programıyla ona karşı yazılan bot.
[Ayrıntı.](https://www.fidelite.art/tr#builds)

## Ayrıntılı belge

Aşağıdakilerin hepsi sitede, Türkçe ve İngilizce.

| Konu | Bağlantı |
| --- | --- |
| Kodun kendisi, değeri ve Golfstack sanatı | [/tr#golfstack](https://www.fidelite.art/tr#golfstack) |
| Hikâye — mermeri yontmak | [/tr#story](https://www.fidelite.art/tr#story) |
| Kuralların okunuşu, madde madde | [/tr#rules](https://www.fidelite.art/tr#rules) |
| Ölü pozisyon — 5.2.2 ve üç kolu | [/tr#deadpos](https://www.fidelite.art/tr#deadpos) |
| Süre bitimi, terk ve mat imkânı — 5.1.2 ve 6.9 | [/tr#flag](https://www.fidelite.art/tr#flag) |
| Talep ve anlaşma — 9.1, 9.2, 9.3 ve 9.5 | [/tr#claims](https://www.fidelite.art/tr#claims) |
| Federasyon farkı — FIDE, USCF ve platformlar | [/tr#federations](https://www.fidelite.art/tr#federations) |
| Önerilen karma sistem — FIDE ve USCF'nin birleşimi | [/tr#hybrid](https://www.fidelite.art/tr#hybrid) |
| Çerçeveyi değiştiren kurallar — Chess960, zaman türleri, beraberlik teklifi periyodu, armageddon | [/tr#frame](https://www.fidelite.art/tr#frame) |
| Varyantlar — üç eksen (arayüz, kural, bot) ve `L3` ailesi | [/tr#builds](https://www.fidelite.art/tr#builds) |
| On beş sonuç kodu | [/tr#codes](https://www.fidelite.art/tr#codes) |
| `L3` sürümleri nasıl oynanır | [/tr#gameplay](https://www.fidelite.art/tr#gameplay) |
| `L1` ve `L2` — alt kural seviyeleri | [/tr#levels](https://www.fidelite.art/tr#levels) |
| Merdivenin dışında — kardeş projeler, botlar ve Toledo | [/tr#special](https://www.fidelite.art/tr#special) |
| Motorun yapısı, tahta temsili, sürücü API'si | [/tr#engine](https://www.fidelite.art/tr#engine) |
| Satır satır kaynak çözümlemesi | [/tr#flow](https://www.fidelite.art/tr#flow) |
| Bitişin boru hattı — iki sonuç çakışınca hangisi kazanır | [/tr#endings](https://www.fidelite.art/tr#endings) |
| Perft testleri ve testleri kendiniz koşmak | [/tr#tests](https://www.fidelite.art/tr#tests) |
| Hükümlerin testi — Arbiter | [/tr#arbiter](https://www.fidelite.art/tr#arbiter) |
| `engine_4x` ve hız ölçümleri | [/tr#speed](https://www.fidelite.art/tr#speed) |
| Önceki nesil — harf tahtası | [/tr#letters](https://www.fidelite.art/tr#letters) |
| Yalnız hamle üretici — 653 bayt | [/tr#movegen](https://www.fidelite.art/tr#movegen) |
| LUX'un motoru — 743 bayt nereye gidiyor | [/tr#luxengine](https://www.fidelite.art/tr#luxengine) |
| Denenip elenen mimariler | [/tr#alternatives](https://www.fidelite.art/tr#alternatives) |
| Sürücünün üç ayrıştırıcısı — tıklama, UCI, sayısal | [/tr#parsing](https://www.fidelite.art/tr#parsing) |
| `L1`'in rok defteri — hak yerine dokunulan kareler | [/tr#castlebook](https://www.fidelite.art/tr#castlebook) |
| FEN'den pozisyon kurmak — `L1` | [/tr#fenload](https://www.fidelite.art/tr#fenload) |
| Paketleme, RegPack, eskimiş teknikler, quirks modu ve doğrulayıcı | [/tr#packing](https://www.fidelite.art/tr#packing) |
| Tuzaklar ve kırılgan yerler | [/tr#pitfalls](https://www.fidelite.art/tr#pitfalls) |
| Kodlamada kullandığım simülasyonlar | [/tr#sims](https://www.fidelite.art/tr#sims) |
| Motorun dışında — ParrotPuzzle ve Unchecked | [/tr#extra](https://www.fidelite.art/tr#extra) |
| Her platformda olması gerekenler — CHA-Solver ve fazlası | [/tr#wishlist](https://www.fidelite.art/tr#wishlist) |

## Testleri koşmak

Kural iddiaları perft ile, yayımlanmış referans değerlere karşı sınandı: CPW pozisyonları, van
Kervinck'in zor listesi, 6.838 pozisyonluk Vajolet külliyatı ve Stockfish'e karşı hamle listesi
karşılaştırması — yaklaşık **1,5 milyar düğüm, sıfır sapma**.

Bana güvenmeniz gerekmiyor. [`test.zip`](https://www.fidelite.art/test.zip) (251 KB) içinde süit,
beş motorun kopyası, Vajolet pozisyon listesi, sekiz çift tıklanabilir test `.bat`'i ve hız
karşılaştırması (`bench.js` ile `speed-comparison.bat`) var. Sekiz koşunun
beşi yalnızca Node istiyor; ikisi Stockfish gerektiriyor, o da pakette değil; zor pozisyonlar koşusu ise varsa onu kullanıyor, yoksa referans değerlerle yetiniyor. Başka platformda
`node test.js <komut>`. Her koşu beş motordan hangisinin kullanılacağını soruyor (Enter `engine_4x.js`'i seçer); `--engine=N` ya da `ENGINE=yol` soruyu atlıyor.

Beşinci motor LUX'unki (`--engine=5`). Bu koşuların hiçbiri bir kilit dedektörüne uğramıyor: perft
ve CPW pozisyonları yalnızca hamle üretimini sınıyor; orada LUX'un motoru Chess960 roklu bir
`engine_4x` — standart tahtada aynı hamleler, yalnız şah kalenin üstüne gidiyor — ve aynı sayıları
veriyor. Geniş dedektörü burada değil, CHA-Solver'ın oyunlarına karşı
ölçülüyor (yukarıda).

## Hükümleri sınamak

Perft oyunun nasıl bittiğine dair bir şey söylemiyor; bir hakemin en zor hükmü ise orada: bayrak
düştüğünde ya da biri terk ettiğinde rakip hâlâ mat edebilir mi?
[Arbiter](https://www.fidelite.art/arbiter) bu soruyu toplu olarak soruyor. Sürümler gibi o da tek
bir HTML dosyası ([`arbiter/Arbiter.html`](arbiter/Arbiter.html)): her pozisyonu motorun kendi
`F`'siyle karara bağlıyor, hükmü hangi testin verdiğini gösteriyor ve sonucu bir referansla
karşılaştırıyor — bir CHA-Solver etiketi ya da her satırı beraberlik olan bir dosya. Kurulum yok,
tarayıcının dışına hiçbir şey çıkmıyor. Yukarıdaki CHA-Solver sayıları onunla ölçüldü; CHA-Solver'ın
oyun listesi ve kendi etiketli test kümeleri [`arbiter/`](arbiter/) klasöründe.
[Ayrıntı.](https://www.fidelite.art/tr#arbiter)

## Lisans

MIT — bkz. [LICENSE](LICENSE). İddia çürütülebilir, öyle de olmalı: biri daha küçüğünü çıkarırsa
düşer. Çıkana kadar duruyor.
