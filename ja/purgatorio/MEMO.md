# Review Memo

Review notes on the AI-generated Japanese translation (`ja/purgatorio/*.txt`) of all 33 cantos of the *Purgatorio*, made on 2026-12-28 on a9defa2. The translation was read against the Italian, twice, line by line. The English translation of this repository was read in the same way, and the two lists were then compared, so that a point that concerns both has the same reading of the Italian and the same correction in both. Where a line was in doubt, the translations of `dante-commentary` (`astra/purgatorio/`) and `dante-la-el` (`verse/en/it/purgatorio/`) were consulted.

Only plain errors are listed: a wrong subject, object or speaker, a word taken for another, a negation or condition lost or turned round, something left out, or a sentence that cannot be understood. Wording, tone, register and literal translations that can be understood are left as they are, and the suggestions change as little as possible. Places that are not plainly wrong are under “Left unchanged”.

This memo has 99 points: 2 high (the meaning is wrong or reversed, or the text is not translated), 31 medium (a clear error of detail) and 66 low (small but plain). 3 of the medium and 18 of the low points are in the summaries (`ja/purgatorio.md`, `ja/purgatorio-1.md`). 21 are shared with the English and marked so (see [en/purgatorio/MEMO.md](../../en/purgatorio/MEMO.md)); the others concern the Japanese only. “l.” is a line of the poem, which is also the line of the file. The wording before the fix and the suggested one are in `code` type, with “/” for a line break. The points under “Left unchanged” and the cross-canto points are not counted.

The fixes were applied on 2026-12-28 as suggested: all 99 points. The findings below describe the text before the fixes (31dcf9a). Of the cross-canto points, `gradi`, `costa` and `riva` are settled by the fixes; the others are left as they are.

The summaries (`ja/purgatorio.md`, `ja/purgatorio-1.md`) were checked first at the places where the translation or the Italian summary ([it/MEMO.md](../../it/MEMO.md)) has a finding, and then compared as a whole, sentence by sentence, with the Italian and English ones. The points of the second check are under “Summaries in three languages”. The Italian summaries have been corrected in the same way.

Base text: the Italian of [dante-corpus](https://github.com/7shi/dante-corpus) (Project Gutenberg ebook 1000), from which the translations are made.

## Canto 1

Target: [ja/purgatorio/01.txt](01.txt)

### Translation (`01.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 2

Target: [ja/purgatorio/02.txt](02.txt)

### Translation (`02.txt`)

- **l. 131** `歌を捨て、岸辺の方へと逃げていくのを見た、` (Medium). *costa* is the slope. They flee toward the mountain, not toward the shore. Italian: *lasciar lo canto, e fuggir ver' la costa*. Suggested: `歌を捨て、斜面の方へと逃げていくのを見た、`.

### Priority

- Medium: l. 131.

## Canto 3

Target: [ja/purgatorio/03.txt](03.txt)

### Translation (`03.txt`)

- **l. 50** `最も崩れた廃墟でさえ、それと比べれば` (Low). *ruina* is a landslide. 「廃墟」 is a ruined building. Italian: *la più rotta ruina è una scala*. Suggested: `最も崩れた崖でさえ、それと比べれば`.
- **l. 110** `かつて彼を見たことがあると、彼は言った、「さあ、見よ」。` (Medium). *disdetto d'averlo visto mai* is that he denied ever having seen him. The present text has him say that he had. Italian: *d'averlo visto mai, el disse: «Or vedi»*. Suggested: `かつて彼を見たことはないと、彼は言った、「さあ、見よ」。`.
- **l. 131** `王国の外で、ヴェルデ川のほとりのように、` (Low). *quasi lungo* is near the bank of the river. *quasi* was taken for “like”. Italian: *di fuor dal regno, quasi lungo 'l Verde*. Suggested: `王国の外で、ヴェルデ川のほとり近くで、`.

### Priority

- Medium: l. 110.

## Canto 4

Target: [ja/purgatorio/04.txt](04.txt)

### Translation (`04.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 5

Target: [ja/purgatorio/05.txt](05.txt)

### Translation (`05.txt`)

- **l. 54** `ここで天の光が我らを気づかせ、` (Low). *quivi* is at that moment of their death, in the *ultima ora* of l. 53. 「ここで」 moves it to Purgatory. Italian: *quivi lume del ciel ne fece accorti*. Suggested: `そこで天の光が我らを気づかせ、`. Shared with the English.
- **l. 61** `そなたたちよ、言われよ、私はその平和のためにいたしましょう` (Low). *per quella pace* is an oath, “by that peace”, as in 3:74. 「ために」 is “for the sake of”. Italian: *voi dite, e io farò per quella pace*. Suggested: `そなたたちよ、言われよ、私はその平和にかけていたしましょう`.

### Priority

- Low-priority points only.

## Canto 6

Target: [ja/purgatorio/06.txt](06.txt), [ja/purgatorio.md](../purgatorio.md)

### Translation (`06.txt`)

- **l. 15** `そして狩りの最中に走って溺れたもう一人も。` (Medium). *correndo in caccia* is the pursuit in a battle, not a hunt. Italian: *e l'altro ch'annegò correndo in caccia*. Suggested: `そして追撃のさなかに走って溺れたもう一人も。`.
- **l. 23** `あちらの世界にいるうちに、ブラバントの貴婦人は、` (Medium). *di qua* is this world: while she still lives. The present text says the other world. Italian: *mentr' è di qua, la donna di Brabante*. Suggested: `まだこの世にいるうちに、ブラバントの貴婦人は、`.
- **l. 57** `その結果、お前がその光線を遮らなくなるのを。` (Medium). *sì che ' suoi raggi tu romper non fai* is said of the present moment: the sun is behind the hill, so Dante casts no shadow now. The present text puts it in the time when the sun returns. Italian: *sì che ' suoi raggi tu romper non fai*. Suggested: `そのため今、お前はその光線を遮っていないのだが。`.
- **l. 81** `ここでその市民に祝祭をなしたというのに；` (Low). *cittadin suo* is a man of the same city. Italian: *di fare al cittadin suo quivi festa*. Suggested: `ここで同郷の人に祝祭をなしたというのに；`. Shared with the English.

### Summary (`purgatorio.md`)

- **line 51** `狩りの最中に溺死した者` (Low). As in 6:15: the pursuit in a battle. Suggested: `追撃のさなかに溺死した者`. Shared with the English.

### Priority

- Medium: l. 15, l. 23, l. 57.

## Canto 7

Target: [ja/purgatorio/07.txt](07.txt), [ja/purgatorio.md](../purgatorio.md)

### Translation (`07.txt`)

- **l. 59** `岸辺をさまよい歩き回ることはできます、` (Medium). *la costa* is the mountainside, not a shore. Italian: *e passeggiar la costa intorno errando*. Suggested: `山腹をさまよい歩き回ることはできます、`.

### Summary (`purgatorio.md`)

- **line 65** `日没後にはダンテが越えることのできない線` (Low). In 7:53–54 Sordello says it to Virgil. Suggested: `日没後にはウェルギリウスが越えることのできない線`. Shared with the English.
- **line 67** `ウェルギリウスはまだ彼らの中に下りていかないよう助言する` (Medium). The speaker of 7:85–90 is Sordello, *'l Mantoan che ci avea vòlti*. Suggested: `ソルデッロはまだ彼らの中に下りていかないよう助言する`. Shared with the English.
- **line 69** `「フランスの災厄」の悪徳な生涯を嘆くフランス王フィリップ3世とその舅シャルル1世` (Medium). In 7:109 the two are the father and the father-in-law of Philip the Fair: Philip III and Henry I of Navarre. Charles of Anjou is *colui dal maschio naso* of l. 113. Suggested: `「フランスの災厄」の父と舅であり、その悪徳な生涯を嘆くフランス王フィリップ3世とナバラ王エンリケ1世`. Shared with the English.

### Priority

- Medium: l. 59; summary, line 67, line 69.

## Canto 8

Target: [ja/purgatorio/08.txt](08.txt)

### Translation (`08.txt`)

- **l. 60** `このよう進むことで、もう一方の（生命）を得ようとしていますが」。` (Low). A letter is missing: 「このよう進む」. Italian: *ancor che l'altra, sì andando, acquisti»*. Suggested: `このように進むことで、もう一方の（生命）を得ようとしていますが」。`.
- **l. 75** `それを、哀れなことに！、彼女は今なお望むに違いない。` (Medium). *convien che ... ancor brami* foretells that she will long for them again. The present text has her longing now. Italian: *le quai convien che, misera!, ancor brami*. Suggested: `それを、哀れなことに！、彼女はやがてまた望むに違いない。`. Shared with the English.

### Priority

- Medium: l. 75.

## Canto 9

Target: [ja/purgatorio/09.txt](09.txt), [ja/purgatorio.md](../purgatorio.md)

### Translation (`09.txt`)

- **ll. 61–62** `ここに彼女はお前を置いたが、その前に私に見せたのは / 彼女の美しい眼、あの開かれた入り口だった。` (Medium). *li occhi suoi belli* is the subject: her eyes pointed out the entrance. The present text has her show him her eyes. Italian: *Qui ti posò, ma pria mi dimostraro / li occhi suoi belli quella intrata aperta*. Suggested: `ここに彼女はお前を置いたが、その前に私に示してくれた / 彼女の美しい眼が、あの開かれた入り口を。`. Shared with the English.
- **l. 76** `私は一つの門と、その下に三つの階段を見た、` (Low). *tre gradi* are three steps in front of the gate, not three stairways. Italian: *vidi una porta, e tre gradi di sotto*. Suggested: `私は一つの門と、その下に三つの段を見た、`.
- **l. 97** `第二の段はペルソよりも濃く染まり、` (Medium). *perso* is a dark purple. The common noun is transcribed, and 「ペルソ」 means nothing in Japanese. Italian: *Era il secondo tinto più che perso*. Suggested: `第二の段は黒紫よりも濃く染まり、`.
- **l. 106** `よき意志をもって三つの階段の上へ` (Low). *tre gradi* are three steps, as in 9:76. Italian: *Per li tre gradi sù di buona voglia*. Suggested: `よき意志をもって三つの段の上へ`.
- **l. 107** `我が導き手は私を引き、「請えと言った` (Low). *dicendo* belongs to the narrator. The quotation begins one word too early. Italian: *mi trasse il duca mio, dicendo: «Chiedi*. Suggested: `我が導き手は私を引き、言った、「請え、`.
- **ll. 133–134** `そして、歪んだ蝶番から外れて / その聖なる王宮の隅が動く時、` (Medium). *li spigoli* are the pivots of the door and *regge* is the door. The present text has the corner of a palace come off its hinges. Italian: *E quando fuor ne' cardini distorti / li spigoli di quella regge sacra*. Suggested: `そして、蝶番の中で回されて / その聖なる扉の軸が動く時、`.

### Summary (`purgatorio.md`)

- **line 87** `次いでダンテは三つの階段を描写する` (Low). As in 9:76: three steps, not three stairways. The three that follow are changed in the same way (「第一の階段」 to 「第一の段」, and so on). Suggested: `次いでダンテは三つの段を描写する`.

### Priority

- Medium: ll. 61–62, l. 97, ll. 133–134.

## Canto 10

Target: [ja/purgatorio/10.txt](10.txt)

### Translation (`10.txt`)

- **ll. 106–107** `しかし読者よ、君が落胆してほしくはない、 / 善き決意を失うことを、神が負債をいかに支払わせるかを` (Low). *ti smaghi di buon proponimento* is to be turned away from a good resolve. 「落胆する」 is to be disheartened, and 「失うことを」 has nothing to govern it. Italian: *Non vo' però, lettor, che tu ti smaghi / di buon proponimento per udire*. Suggested: `しかし読者よ、君に失ってほしくはない、 / 善き決意を。神が負債をいかに支払わせるかを`. Shared with the English.

### Priority

- Low-priority points only.

## Canto 11

Target: [ja/purgatorio/11.txt](11.txt)

### Translation (`11.txt`)

- **ll. 10–12** `汝の御心のままに、汝の天使らが / 汝に犠牲を捧ぐるごとく、ホサナと歌いつつ、 / かくのごとく、人らもおのが御心のままを為さんことを。` (High). *Come del suo voler li angeli tuoi fan sacrificio a te*: the angels sacrifice their own will, and men are to do the same with theirs. The present text has the angels act by God's will and men do as they please, the opposite of the prayer. Italian: *Come del suo voler li angeli tuoi / fan sacrificio a te, cantando osanna, / così facciano li uomini de' suoi*. Suggested: `おのが意志を、汝の天使らが / 汝に犠牲と捧ぐるごとく、ホサナと歌いつつ、 / かくのごとく、人らもおのが意志を捧げんことを。`.
- **l. 49** `しかしこう言われた。「右手の岸辺に沿って` (Low). *la riva* is the bank of rock, not a shore. Italian: *ma fu detto: «A man destra per la riva*. Suggested: `しかしこう言われた。「右手の崖に沿って`.
- **l. 101** `風に過ぎない、今はこちらから吹き、今はこちらから吹き、` (Medium). *or vien quinci e or vien quindi* is now from here, now from there. The present text says “from here” twice. Italian: *di vento, ch'or vien quinci e or vien quindi*. Suggested: `風に過ぎない、今はこちらから吹き、今はあちらから吹き、`.
- **l. 141** `あなたがそれを注釈できるようになるでしょう。` (Low). *faranno sì che tu potrai chiosarlo*: the neighbors will bring it about that Dante can gloss it. The subject and the verb do not agree. Italian: *faranno sì che tu potrai chiosarlo*. Suggested: `あなたがそれを注釈できるようにしてくれるでしょう。`.

### Priority

- High: ll. 10–12.
- Medium: l. 101.

## Canto 12

Target: [ja/purgatorio/12.txt](12.txt)

### Translation (`12.txt`)

- **l. 3** `かの優しき師がそれを許すまで続けた。` (Medium). *fin che 'l sofferse* is as long as he allowed it. 「許すまで」 is until he allowed it. Italian: *fin che 'l sofferse il dolce pedagogo*. Suggested: `かの優しき師がそれを許す間は続けた。`.

### Priority

- Medium: l. 3.

## Canto 13

Target: [ja/purgatorio/13.txt](13.txt)

### Translation (`13.txt`)

- **l. 8** `崖は見え、まっすぐな道も見え` (Low). *schietta* is plain: there are no carvings on it (l. 7). 「まっすぐな」 is straight. Italian: *parsi la ripa e parsi la via schietta*. Suggested: `崖は見え、飾りのない道も見え`. Shared with the English.
- **l. 62** `免罪を乞うために立って自分たちの窮状を訴え、` (Low). *stanno a' perdoni* is to stand at the churches where indulgences are given. They beg for alms, not for pardon. Italian: *stanno a' perdoni a chieder lor bisogna*. Suggested: `贖宥の場に立って自分たちの窮状を訴え、`.

### Priority

- Low-priority points only.

## Canto 14

Target: [ja/purgatorio/14.txt](14.txt)

### Translation (`14.txt`)

- **ll. 31–33** `なぜなら、その源から、ペロロを断ち切る険しい山が / 大いに孕み、僅かな場所でしかその印を越えぬ所から、 / (empty)` (Low). Line 33 is empty in the file, and l. 32 holds the text of two lines. Dividing them again, *ov' è sì pregno l'alpestro monte ond' è tronco Peloro* comes back to its order. Italian: *ché dal principio suo, ov' è sì pregno / l'alpestro monte ond' è tronco Peloro, / che 'n pochi luoghi passa oltra quel segno*. Suggested: `なぜなら、その源から――ペロロが断ち切られた / 険しい山が大いに孕んでいて、 / その印を越える場所が僅かしかない所から、`.
- **l. 99** `ああ、ロマーニャ人よ、私生児に戻ってしまった者たちよ！` (Low). *tornati in bastardi* is that they have turned into bastards. 「戻って」 has them be so again. Italian: *Oh Romagnuoli tornati in bastardi!*. Suggested: `ああ、ロマーニャ人よ、私生児に成り果てた者たちよ！`.
- **l. 119** `去ってしまったからには。しかし、純粋な` (Low). *lor sen girà* is future: once their devil is gone. The present text has him gone already. Italian: *lor sen girà; ma non però che puro*. Suggested: `去ってしまえば。しかし、純粋な`.

### Priority

- Low-priority points only.

## Canto 15

Target: [ja/purgatorio/15.txt](15.txt)

### Translation (`15.txt`)

- **l. 6** `思われた。向こうは宵の口、そしてこちらは真夜中であった。` (Low). *vespero* is the hour of vespers, from about three in the afternoon. The sun is still high, and it is not nightfall. Italian: *vespero là, e qui mezza notte era*. Suggested: `思われた。向こうは晩課の時、そしてこちらは真夜中であった。`.
- **ll. 118–119** `わが導き手は、私が見えるので / 眠りから解き放たれる者のように振る舞うのを、` (Low). *che mi potea vedere far sì com' om ...*: the leader could see Dante act like a man who wakes. The clauses do not join. Italian: *Lo duca mio, che mi potea vedere / far sì com' om che dal sonno si slega*. Suggested: `わが導き手は、見て取ることができて / 私が眠りから解き放たれる者のように振る舞うのを、`.

### Priority

- Low-priority points only.

## Canto 16

Target: [ja/purgatorio/16.txt](16.txt)

### Translation (`16.txt`)

- **l. 85** `それを愛でる御者の手から出る、` (Low). Misprint: 「御者」 reads as a coachman. *lui* is God. Italian: *Esce di mano a lui che la vagheggia*. Suggested: `それを愛でる御方の手から出る、`.
- **l. 142** `見よ、煙を通して光を放つ曙光が` (Low). *l'albor* is the whiteness of the angel's light through the smoke. It is evening, not dawn. Italian: *Vedi l'albor che per lo fummo raia*. Suggested: `見よ、煙を通して放たれる白い光が`.

### Priority

- Low-priority points only.

## Canto 17

Target: [ja/purgatorio/17.txt](17.txt)

### Translation (`17.txt`)

- **l. 123** `そのような者は他人の悪を画策せねばならぬ。` (Low). *'l male altrui* is harm to another. 「他人の悪」 is another's wickedness. Italian: *e tal convien che 'l male altrui impronti*. Suggested: `そのような者は他人への害を画策せねばならぬ。`.

### Priority

- Low-priority points only.

## Canto 18

Target: [ja/purgatorio/18.txt](18.txt)

### Translation (`18.txt`)

- **l. 23** `意図を引き出し、汝らの内でそれを広げ、` (Low). *intenzione* is the image that the mind draws from a thing, a term of the Schools. It is not an aim. Italian: *tragge intenzione, e dentro a voi la spiega*. Suggested: `像を引き出し、汝らの内でそれを広げ、`.
- **ll. 38–39** `常に善であると、しかし、いかなる印も / 善ではない、たとえ蝋が善であっても」。` (High). *non ciascun segno è buono* is that not every seal is good. 「いかなる印も善ではない」 says that none is, and the argument is turned round. Italian: *sempre esser buona, ma non ciascun segno / è buono, ancor che buona sia la cera»*. Suggested: `常に善であると、しかし、すべての印が / 善いわけではない、たとえ蝋が善であっても」。`.
- **ll. 65–66** `汝らにおいて功罪の理由が、～に応じて / 善き愛と悪しき愛を受け入れ、見張るかによって。` (Medium). A gap was left in the sentence, 「～に応じて」. *viglia* is winnows, not watches. Italian: *ragion di meritare in voi, secondo / che buoni e rei amori accoglie e viglia*. Suggested: `汝らにおいて功罪の理由が、いかに / 善き愛と悪しき愛を受け入れ、選り分けるかに応じて。`.
- **l. 117** `もし我々の無礼を正義と見なすならば。` (Medium). *se villania nostra giustizia tieni* is if you take our justice for rudeness. Object and complement are exchanged. Italian: *se villania nostra giustizia tieni*. Suggested: `もし我々の正義を無礼と見なすならば。`.
- **l. 122** `やがてその修道院を嘆かせるだろう、` (Medium). The father is the subject of *piangerà*: he will weep for that monastery. The present text has him make the monastery weep. Italian: *che tosto piangerà quel monastero*. Suggested: `やがてその修道院のことで嘆くだろう、`. Shared with the English.

### Priority

- High: ll. 38–39.
- Medium: ll. 65–66, l. 117, l. 122.

## Canto 19

Target: [ja/purgatorio/19.txt](19.txt)

### Translation (`19.txt`)

- **l. 14** `その全身をまっすぐにし、その失われた顔を、` (Low). *lo smarrito volto* is the pale face. It is not lost. Italian: *in poco d'ora, e lo smarrito volto*. Suggested: `その全身をまっすぐにし、その血の気の失せた顔を、`.

### Priority

- Low-priority points only.

## Canto 20

Target: [ja/purgatorio/20.txt](20.txt)

### Translation (`20.txt`)

- **l. 3** `飽かぬ水から海綿を引き上げた。` (Low). *non sazia* goes with *la spugna*: Dante is not yet satisfied. The present text gives it to the water. Italian: *trassi de l'acqua non sazia la spugna*. Suggested: `水から、まだ飽かぬ海綿を引き上げた。`.
- **l. 50** `私からフィリップ家とルイ家が生まれ、` (Low). *i Filippi e i Luigi* are the kings called Philip and Louis, not two houses. Italian: *di me son nati i Filippi e i Luigi*. Suggested: `私からフィリップたちとルイたちが生まれ、`.
- **ll. 97–99** `私がかの聖霊の唯一の花嫁について、 / そしてお前が何らかの問いかけゆえに / 私の方へ向き直るようにさせたことについて言ったのは、` (Low). *che ti fece ... volger*: his words made Dante turn to him. The present text has Dante do so by himself. Italian: *Ciò ch'io dicea di quell' unica sposa / de lo Spirito Santo e che ti fece / verso me volger per alcuna chiosa*. Suggested: `私がかの聖霊の唯一の花嫁について語り、 / そしてお前を何らかの問いかけゆえに / 私の方へ向き直らせた、あの言葉は、`.
- **l. 135** `言った。「私が導く限り、疑うな」。` (Low). *dubbiar* is to be afraid: the mountain has just shaken and a shout has gone up. Italian: *dicendo: «Non dubbiar, mentr' io ti guido»*. Suggested: `言った。「私が導く限り、恐れるな」。`. Shared with the English.

### Priority

- Low-priority points only.

## Canto 21

Target: [ja/purgatorio/21.txt](21.txt)

### Translation (`21.txt`)

- **ll. 2–3** `あの小さな婦人が恩寵を求めた水でなければ / 癒されぬサマリアの女のそれのように、` (Low). *La sete ... che mai non sazia se non con l'acqua onde ...*: the thirst is stilled only by the water that the woman of Samaria asked for. The present text compares it with her thirst. Italian: *se non con l'acqua onde la femminetta / samaritana domandò la grazia*. Suggested: `あの小さな婦人、サマリアの女が / 恩寵を求めた水でなければ癒されず、`.
- **l. 16** `それから彼は始めた、「祝福された公会議において` (Low). *concilio* is the company of the blessed. 「公会議」 is a council of the Church. Italian: *Poi cominciò: «Nel beato concilio*. Suggested: `それから彼は始めた、「祝福された集いにおいて`.
- **ll. 48–53** `あの短い三つの階段よりも。 / 厚い雲も薄い雲も現れず、 / 稲妻も、タウマースの娘も、 / あの世ではしばしば場所を変える者も。 / 乾いた蒸気もこれより先には昇りませぬ / 私が語った三つの階段の頂よりも、` (Medium). *la scaletta di tre gradi* (l. 48) and *i tre gradi* (l. 53) are one stair of three steps, not three stairways. *di là* (l. 51) is the world of the living, where the rainbow changes its place. 「あの世」 is the world of the dead. The two points are written as one because the lines overlap. Italian: *che la scaletta di tre gradi breve; / nuvole spesse non paion né rade, / né coruscar, né figlia di Taumante, / che di là cangia sovente contrade; / secco vapor non surge più avante / ch'al sommo d'i tre gradi ch'io parlai*. Suggested: `あの短い三段の階段よりも。 / 厚い雲も薄い雲も現れず、 / 稲妻も、タウマースの娘も、 / あちらの現世ではしばしば場所を変える者も。 / 乾いた蒸気もこれより先には昇りませぬ / 私が語った三段の階段の頂よりも、`.
- **l. 63** `魂を驚かせ、そして意志することを助けるのです。` (Low). *l'alma sorprende* is that the will takes hold of the soul. It does not surprise it. Italian: *l'alma sorprende, e di voler le giova*. Suggested: `魂をとらえ、そして意志することを助けるのです。`. Shared with the English.
- **l. 103** `ウェルギリウスは私にその言葉を向けた、` (Medium). *queste parole* is the subject: Statius's words turned Virgil toward Dante. Virgil says no words here. Italian: *Volser Virgilio a me queste parole*. Suggested: `その言葉はウェルギリウスを私の方へ向かせた、`. Shared with the English.
- **l. 112** `そして「この大いなる労苦を良き結末に至らせるために」` (Low). *Se tanto labore in bene assommi* is a wish (“so may ...”), not an aim. Italian: *e «Se tanto labore in bene assommi»*. Suggested: `そして「これほどの労苦が良き結末に至りますように」`.

### Priority

- Medium: ll. 48–53, l. 103.

## Canto 22

Target: [ja/purgatorio/22.txt](22.txt)

### Translation (`22.txt`)

- **l. 29** `偽りの事柄に疑いを抱かせるような、` (Low). *danno a dubitar falsa matera* is that they give wrong grounds for doubt. The present text has them make one doubt false things. Italian: *che danno a dubitar falsa matera*. Suggested: `誤った疑いの種を与えるような、`.
- **l. 37** `そしてもし私が自らの配DENSOを正さなかったならば、` (Medium). Garbled characters: 「配DENSO」. *mia cura* is his care. Italian: *E se non fosse ch'io drizzai mia cura*. Suggested: `そしてもし私が自らの心がけを正さなかったならば、`.

### Priority

- Medium: l. 37.

## Canto 23

Target: [ja/purgatorio/23.txt](23.txt)

### Translation (`23.txt`)

- **l. 76** `そして私は彼に言った。「フォレーゼ、君があの世から` (Medium). *mutasti mondo a miglior vita* is that Forese left this world. The present text has him leave the other one. Italian: *E io a lui: «Forese, da quel dì*. Suggested: `そして私は彼に言った。「フォレーゼ、君がこの世から`.
- **l. 86** `殉難という甘き苦よもぎを飲むべく導いたのは` (Low). *martìri* are the torments of Purgatory, not martyrdom. Italian: *a ber lo dolce assenzo d'i martìri*. Suggested: `責め苦という甘き苦よもぎを飲むべく導いたのは`.
- **l. 89** `私を待機する岸辺から引き上げ、` (Medium). *la costa ove s'aspetta* is the slope of Antepurgatory, not a shore. Italian: *tratto m'ha de la costa ove s'aspetta*. Suggested: `私を待機する斜面から引き上げ、`.

### Priority

- Medium: l. 76, l. 89.

## Canto 24

Target: [ja/purgatorio/24.txt](24.txt)

### Translation (`24.txt`)

- **l. 58** `私にはよく見える、いかにあなたのペンが` (Low). *le vostre penne* is plural: the new poets. It answers *le nostre* in l. 60. Italian: *Io veggio ben come le vostre penne*. Suggested: `私にはよく見える、いかにあなたがたのペンが`.

### Priority

- Low-priority points only.

## Canto 25

Target: [ja/purgatorio/25.txt](25.txt)

### Translation (`25.txt`)

- **l. 12** `巣を離れられず、また翼を降ろす小鶴のように、` (Low). *cicognin* (l. 10) is a young stork, not a crane. Italian: *d'abbandonar lo nido, e giù la cala*. Suggested: `巣を離れられず、また翼を降ろす小さなコウノトリのように、`.

### Priority

- Low-priority points only.

## Canto 26

Target: [ja/purgatorio/26.txt](26.txt), [ja/purgatorio.md](../purgatorio.md)

### Translation (`26.txt`)

- **l. 6** `空色の白い様相に変えていた。` (Low). *mutava in bianco aspetto di cilestro* is from blue to white. The present text joins the two into one color. Italian: *mutava in bianco aspetto di cilestro*. Suggested: `空色から白い様相へと変えていた。`.
- **ll. 97–99** `私が、自らを父と名乗るのを聞いた時、 / 私と、そしてかつてなく / 甘美で優雅な愛の詩を用いた我が他の優れた師たちの父と。` (Medium). *nomar sé stesso il padre mio*: Guinizzelli, the father, says his own name. The present text has him call himself the father. Italian: *quand' io odo nomar sé stesso il padre / mio e de li altri miei miglior che mai / rime d'amore usar dolci e leggiadre*. Suggested: `私が、その父が自ら名乗るのを聞いた時、 / 私の、そしてかつてなく / 甘美で優雅な愛の詩を用いた我が他の優れた師たちの父が。`.

### Summary (`purgatorio.md`)

- **line 247** `自然に反する異性愛（「両性具有」）` (Low). In 26:82–84 the fault is the excess, *seguendo come bestie l'appetito*. The sin against nature is that of the other group. Suggested: `節度を失った異性愛（「両性具有」）`. Shared with the English.

### Priority

- Medium: ll. 97–99.

## Canto 27

Target: [ja/purgatorio/27.txt](27.txt)

### Translation (`27.txt`)

- **l. 4** `ガンジス川の波が九時に熱せられる時、` (Medium). *nona* is the ninth hour of the day, about noon to three. 「九時」 is nine in the morning. Italian: *e l'onde in Gange da nona rïarse*. Suggested: `ガンジス川の波が真昼に熱せられる時、`.
- **ll. 10–11** `次いで、「まず噛みつかねば、先へは進めぬ、 / 聖なる魂よ、この炎を。その中に入れ、` (Medium). *se pria non morde ... il foco*: the fire bites. The present text has the souls bite it. Italian: *Poscia «Più non si va, se pria non morde, / anime sante, il foco: intrate in esso*. Suggested: `次いで、「まず噛まれねば、先へは進めぬ、 / 聖なる魂よ、この炎に。その中に入れ、`.
- **ll. 29–30** `それに近づき、そして信じさせてみよ / そなたの手で、そなたの衣の裾を。` (Low). *fatti far credenza ... al lembo d'i tuoi panni* is to make a test with the hem of the clothes. The hem is not made to believe. Italian: *fatti ver' lei, e fatti far credenza / con le tue mani al lembo d'i tuoi panni*. Suggested: `それに近づき、そして確かめてみよ / そなたの手で、そなたの衣の裾で。`.
- **l. 104** `しかし、姉のラケルは決して鏡から離れず、` (Medium). *suora* is the younger sister here: Rachel is younger than Leah. Italian: *ma mia suora Rachel mai non si smaga*. Suggested: `しかし、妹のラケルは決して鏡から離れず、`.
- **l. 106** `彼女はその美しい瞳で見つめることを愛し、` (Medium). *d'i suoi belli occhi veder* is to look at her own eyes in the mirror. The present text has her look with them. Italian: *Ell' è d'i suoi belli occhi veder vaga*. Suggested: `彼女は自らの美しい瞳を見つめることを愛し、`.
- **l. 136** `あの美しい瞳が喜びに満ちて来る間、` (Low). *Mentre che vegnan* is until the eyes come. They are not coming yet. Italian: *Mentre che vegnan lieti li occhi belli*. Suggested: `あの美しい瞳が喜びに満ちて来るまで、`. Shared with the English.
- **l. 138** `お前は座ることも、彼らの間を歩くこともできる。` (Low). *tra elli* is among the grasses, flowers and small trees of l. 134. 「彼ら」 is people. Italian: *seder ti puoi e puoi andar tra elli*. Suggested: `お前は座ることも、それらの間を歩くこともできる。`.

### Priority

- Medium: l. 4, ll. 10–11, l. 104, l. 106.

## Canto 28

Target: [ja/purgatorio/28.txt](28.txt)

### Translation (`28.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 29

Target: [ja/purgatorio/29.txt](29.txt)

### Translation (`29.txt`)

- **l. 42** `詩句に込めるべき難事を思索するのを。` (Low). *forti cose a pensar mettere in versi* is to put into verse things that are hard to think. The present text turns the two around. Italian: *forti cose a pensar mettere in versi*. Suggested: `思索するも難き事を詩句に込めるのを。`.

### Priority

- Low-priority points only.

## Canto 30

Target: [ja/purgatorio/30.txt](30.txt)

### Translation (`30.txt`)

- **ll. 40–41** `視界が私を打ったとたんに / かつて私を貫いたその高き力、` (Low). *l'alta virtù* is the subject of *mi percosse*. In the Japanese the sentence does not hold together. Italian: *Tosto che ne la vista mi percosse / l'alta virtù che già m'avea trafitto*. Suggested: `私の眼を打ったとたんに / かつて私を貫いたその高き力が、`.
- **l. 66** `川のこちら側から私の方へ目を向けるのを。` (Medium). *di qua dal rio* is said of Dante, on this side of the river. Beatrice is on the other. Italian: *drizzar li occhi ver' me di qua dal rio*. Suggested: `川のこちら側にいる私の方へ目を向けるのを。`.
- **l. 74** `よくもこの山に登ることをお許しになったものか。` (Low). *Come degnasti* is how did you think fit, said in irony. The present text has Dante give someone leave to climb. Italian: *Come degnasti d'accedere al monte?*. Suggested: `よくもこの山に登る気になられたものか。`.
- **l. 100** `彼女は、なおも車の件の岸に` (Low). *coscia* is the side of the chariot. A chariot has no shore. Italian: *Ella, pur ferma in su la detta coscia*. Suggested: `彼女は、なおも車の件の縁に`.

### Priority

- Medium: l. 66.

## Canto 31

Target: [ja/purgatorio/31.txt](31.txt)

### Translation (`31.txt`)

- **l. 30** `そのためにそなたはむしろそれらの後を歩まねばならなかったのか？」と。` (Low). *lor passeggiare anzi* is to walk up and down before them. The present text has him walk behind them. Italian: *per che dovessi lor passeggiare anzi?»*. Suggested: `そのためにそなたはそれらの前を行き来せねばならなかったのか？」と。`.
- **l. 121** `鏡に映る太陽のように、それ以外の何物でもなく、` (Low). *non altrimenti* is just so. 「それ以外の何物でもなく」 (nothing else than that) does not make sense here. Italian: *Come in lo specchio il sol, non altrimenti*. Suggested: `鏡に映る太陽と少しも変わらず、`.

### Priority

- Low-priority points only.

## Canto 32

Target: [ja/purgatorio/32.txt](32.txt), [ja/purgatorio-1.md](../purgatorio-1.md)

### Translation (`32.txt`)

- **l. 53** `天のラスカの後ろで輝く` (Medium). *la celeste lasca* is the heavenly fish, Pisces. The common noun is transcribed, and 「ラスカ」 means nothing in Japanese. Italian: *giù la gran luce mischiata con quella*. Suggested: `天の魚の後ろで輝く`.
- **l. 69** `だが眠りをうまく装える者などいるだろうか。` (Low). *finga* is to depict: let whoever can depict falling asleep do so. The present text asks who can feign sleep. Italian: *ma qual vuol sia che l'assonnar ben finga*. Suggested: `だが眠りに落ちるさまは、うまく描ける者に任せよう。`.
- **l. 73** `林檎の木の小花を見るように、` (Low). *a veder* goes with *condotti* (l. 76): they were led there to see the flowers. Italian: *Quali a veder de' fioretti del melo*. Suggested: `林檎の木の小花を見るために、`. Shared with the English.

### Summary (`purgatorio-1.md`)

- **line 32** `ついには娼婦と巨人に引きずり去られる` (Low). In 32:158 only the giant drags the cart away, and the whore with it. Suggested: `ついには娼婦もろとも巨人に引きずり去られる`. Shared with the English.

### Priority

- Medium: l. 53.

## Canto 33

Target: [ja/purgatorio/33.txt](33.txt), [ja/purgatorio-1.md](../purgatorio-1.md)

### Translation (`33.txt`)

- **l. 36** `神の復讐はスッペを恐れぬと。` (Medium). *suppe* are sops, bread dipped in wine. The common noun is transcribed, and 「スッペ」 means nothing in Japanese. Italian: *che vendetta di Dio non teme suppe*. Suggested: `神の復讐は酒に浸したパンなど恐れぬと。`.

### Summary (`purgatorio-1.md`)

- **line 33** `マティルダに彼をエウノエの川に浸させて` (Low). Dante drinks from it: *lo dolce ber* (33:138). He is immersed in the Lethe, in canto 31. Suggested: `マティルダに彼をエウノエの川へ導かせ、その水を飲ませて`. Shared with the English.

### Priority

- Medium: l. 36.

## Summaries in three languages

Target: [ja/purgatorio.md](../purgatorio.md), [ja/purgatorio-1.md](../purgatorio-1.md)

### Summary (`purgatorio.md`)

- **Canto 1, line 9** `一本のしなやかな葦` (Low). The plant is humble. Italian (1:135): *l'umile pianta*. Suggested: `一本の慎ましい葦`.
- **Canto 9, line 83** `夜明け前、王侯たちの谷で、ダンテは人間としての性に打ち負かされ、草の上で眠りに落ちる。彼は予言的な夢を見る。` (Medium). He falls asleep when the night has made nearly three steps (9:7–12). It is the dream that comes near the morning (9:13–19). Suggested: `王侯たちの谷で、ダンテは人間としての性に打ち負かされ、草の上で眠りに落ちる。夜明け前、彼は予言的な夢を見る。`. Shared with the English.
- **Canto 11, line 107** `煉獄辺獄での待機` (Low). The place is the Ante-Purgatory, 「煉獄前域」 elsewhere. 「辺獄」 is Limbo. Suggested: `煉獄前域での待機`.
- **Canto 11, line 107** `自らの将来の追放を暗示する` (Low). The exile is Dante's. 「自らの」 makes it Oderisi's. Suggested: `ダンテの将来の追放を暗示する`.
- **Canto 15, line 141** `説明するよう求めます` (Low). This paragraph alone is in the polite style (です・ます); all the others are in the plain one. Every verb of it is changed. Suggested: `説明するよう求める`.
- **Canto 16, line 153** `すべてが必要に迫られて動いているかのように` (Low). *necessità* is the necessity of fate, not a need. Italian (16:69): *movesse seco di necessitate*. Suggested: `すべてが必然によって動いているかのように`.
- **Canto 22, line 205** `貪欲と浪費は共に煉獄されること` (Low). 「煉獄する」 is not a verb. Suggested: `貪欲と浪費は共に浄められること`.
- **Canto 23, line 217** `煉獄辺獄を経て` (Low). As in line 107. Suggested: `煉獄前域を経て`.
- **Canto 25, line 235** `神学的な説明` (Low). The Italian and English summaries have *scolastica*, “scholastic”. Suggested: `スコラ学的な説明`.
- **Canto 27, line 253** `ダンテの決意は揺らぎ、溶けていく` (Low). What softens is his stubbornness in not entering the fire. 「決意」 says the opposite. Italian (27:40): *la mia durezza fatta solla*. Suggested: `ダンテの頑なさは揺らぎ、溶けていく`. Shared with the English.
- **Canto 27, line 259** `煉獄の現世の火` (Low). *temporal* is that it lasts for a time, not that it is of this world; the translation has 「束の間の火」. Italian (27:127): *Il temporal foco e l'etterno*. Suggested: `煉獄の束の間の火`.
- **Canto 30, line 285** `どうして幸福の山に登ることができたのか` (Low). The question is how he dared, not how he was able. Italian (30:74): *Come degnasti d'accedere al monte?* Suggested: `どうしてあえて幸福の山に登ったのか`.

### One-line summary (`purgatorio-1.md`)

- **Canto 1, line 1** `奇跡的に再生する葦で顔を洗い、腰に巻いて弟子を浄めるよう` (Low). The face is washed with dew, not with the reed (1:94–96, 121–129). Suggested: `弟子の顔を洗い、奇跡的に再生する葦を腰に巻いて浄めるよう`.

## Left unchanged

Places that were in doubt. The present text can stand as a reading of the Italian, or the point is one of wording, so no change is suggested. They are not counted.

- **8:114** `最上の瑠璃の天に至るまで`. *al sommo smalto* is also read as the flowering top of the mountain (so `astra`).
- **10:120** `各々がいかに打ちのめされているか`. *si picchia* is also read as beats his breast (so `astra` and the English).
- **19:132** `良心が正しくも私を苛んだ`. *dritto* is also read as “for standing upright” (so `astra`).
- **30:43** `あの敬意をもって`. *respitto* may be the trust with which a child runs to its mother.

## Cross-canto points

Matters that run through several cantos. They are only listed here and are not counted.

- **`gradi`**: 「階段」 (stairway) stands for one step in 9:76, 9:106, 21:48 and 21:53, and in the summary of canto 9.
- **`costa` and `riva`**: 「岸」 (shore) stands for the side or bank of the mountain in several places (2:131, 7:59, 11:49, 23:89).
- **Quotation marks and stops**: quotation marks are not nested or closed evenly in cantos 3, 13, 23, 26 and 29. 「；」 and 「：」 stand for 「。」 in cantos 6, 9 and 10.
- **Style**: 4:34–57 changes to the literary style.
