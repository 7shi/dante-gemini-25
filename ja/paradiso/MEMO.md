# Review Memo

Review notes on the AI-generated Japanese translation (`ja/paradiso/*.txt`) of all 33 cantos of the *Paradiso*, made on 2026-12-28 on a9defa2. The translation was read against the Italian, twice, line by line. The English translation of this repository was read in the same way, and the two lists were then compared, so that a point that concerns both has the same reading of the Italian and the same correction in both. Where a line was in doubt, the translations of `dante-commentary` (`astra/paradiso/`) and `dante-la-el` (`verse/en/it/paradiso/`) were consulted.

Only plain errors are listed: a wrong subject, object or speaker, a word taken for another, a negation or condition lost or turned round, something left out, or a sentence that cannot be understood. Wording, tone, register and literal translations that can be understood are left as they are, and the suggestions change as little as possible. Places that are not plainly wrong are under “Left unchanged”.

This memo has 81 points: 1 high (the meaning is wrong or reversed, or the text is not translated), 29 medium (a clear error of detail) and 51 low (small but plain). 2 of the medium and 7 of the low points are in the summaries (`ja/paradiso.md`, `ja/paradiso-1.md`). 20 are shared with the English and marked so (see [en/paradiso/MEMO.md](../../en/paradiso/MEMO.md)); the others concern the Japanese only. “l.” is a line of the poem, which is also the line of the file, except in canto 10, ll. 84–138 (see there). The wording before the fix and the suggested one are in `code` type, with “/” for a line break. The points under “Left unchanged” and the cross-canto points are not counted.

The fixes were applied on 2026-12-28 as suggested: all 81 points. The findings below describe the text before the fixes (31dcf9a). The name table (`PROPER_NOUNS.tsv`, `ja/NAMES.md`) has 「トビト」 now, and the lines of canto 10 are those of the Italian again. Of the cross-canto points, `viso` and `segno` are settled by the fixes; the others are left as they are.

The summaries (`ja/paradiso.md`, `ja/paradiso-1.md`) were checked first at the places where the translation or the Italian summary ([it/MEMO.md](../../it/MEMO.md)) has a finding, and then compared as a whole, sentence by sentence, with the Italian and English ones. The points of the second check are under “Summaries in three languages”. The points in the summaries of cantos 4, 5 and 19 were added after a reading of the Italian ones, which have been corrected in the same way.

Base text: the Italian of [dante-corpus](https://github.com/7shi/dante-corpus) (Project Gutenberg ebook 1000), from which the translations are made.

## Canto 1

Target: [ja/paradiso/01.txt](01.txt)

### Translation (`01.txt`)

- **l. 14** `汝の勇気の器と我を成したまえ、` (Medium). *valore* is power, not courage. Italian: *fammi del tuo valor sì fatto vaso*. Suggested: `汝の力の器と我を成したまえ、`.
- **l. 33** `ペネイオスの葉は、誰かが自らを渇望する時に。` (Low). *di sé asseta* is that the leaves make someone thirst for them. The present text has the man thirst for himself. Italian: *peneia, quando alcun di sé asseta*. Suggested: `ペネイオスの葉は、誰かにその葉を渇望させる時に。`.

### Priority

- Medium: l. 14.

## Canto 2

Target: [ja/paradiso/02.txt](02.txt)

### Translation (`02.txt`)

- **l. 111** `その姿にあなたは震えるでしょう。` (Medium). *tremolerà* is said of the light: it will twinkle. The present text has Dante tremble. Italian: *che ti tremolerà nel suo aspetto*. Suggested: `その姿はあなたにきらめいて見えるでしょう。`.

### Priority

- Medium: l. 111.

## Canto 3

Target: [ja/paradiso/03.txt](03.txt)

### Translation (`03.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 4

Target: [ja/paradiso/04.txt](04.txt), [ja/paradiso.md](../paradiso.md)

### Translation (`04.txt`)

- **l. 32** `今しがたそなたに現れたこの霊たちと違って。` (Medium). *in altro cielo ... che questi spirti*: they have their seats in no other heaven than these spirits. 「違って」 says that they differ from them. Italian: *che questi spirti che mo t'appariro*. Suggested: `今しがたそなたに現れたこの霊たちとは別の天に。`.
- **l. 48** `またトビアを再び健やかにした、あの方をも。` (Low). *l'altro che Tobia rifece sano*: the one who is healed is the father, Tobit. The Italian has one name for both, and 「トビア」 is the son. The name table (`PROPER_NOUNS.tsv`, `NAMES.md`) has only 「トビア」, so the entry changes with it. Italian: *e l'altro che Tobia rifece sano*. Suggested: `またトビトを再び健やかにした、あの方をも。`. Shared with the English.

### Summary (`paradiso.md`)

- **line 35** `それほど完全な意志を持っていなかった。さもなければ、ローレンスやムキウスがそうしたように、自由になった後で修道院に戻っていたはずである` (Low). In 4:82–86 Lawrence and Mucius are examples of a whole will. The present text has them return to the cloister. Suggested: `ローレンスやムキウスほど完全な意志を持っていなかった。さもなければ、自由になった後で修道院に戻っていたはずである`. Shared with the English.

### Priority

- Medium: l. 32.

## Canto 5

Target: [ja/paradiso/05.txt](05.txt), [ja/paradiso.md](../paradiso.md)

### Translation (`05.txt`)

- **l. 3** `あなたの顔の力を私が打ち負かすほどに` (Low). *viso* is the power of sight here, not the face. Italian: *sì che del viso tuo vinco il valore*. Suggested: `あなたの視力を私が打ち負かすほどに`.
- **l. 35** `しかし聖なる教会がこのことにおいて免償を与えるゆえに` (Low). *dispensa* is that the Church grants dispensation from vows. 「免償」 is an indulgence. Italian: *ma perché Santa Chiesa in ciò dispensa*. Suggested: `しかし聖なる教会がこのことにおいて免除を与えるゆえに`.
- **l. 120** `我らによって明らかにされることを、汝の望むままに満たされよ」。` (Low). *di noi chiarirti* is to be told about these spirits. Italian: *di noi chiarirti, a tuo piacer ti sazia»*. Suggested: `我らについて明らかにされることを、汝の望むままに満たされよ」。`. Shared with the English.

### Summary (`paradiso.md`)

- **line 41** `ダンテの口に出されない問い` (Low). Dante has asked it aloud in 4:136–138. Suggested: `ダンテの問い`. Shared with the English.

### Priority

- Low-priority points only.

## Canto 6

Target: [ja/paradiso/06.txt](06.txt)

### Translation (`06.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 7

Target: [ja/paradiso/07.txt](07.txt)

### Translation (`07.txt`)

- **l. 25** `己の益のために自制を望む徳に` (Medium). *Per non soffrire a la virtù che vole freno*: he did not bear a rein on the power that wills. The present text speaks of a virtue that wishes for restraint. Italian: *Per non soffrire a la virtù che vole*. Suggested: `意志する力に、己の益となる手綱がかかることに`.
- **l. 85** `あなた方の本性は、完全に罪を犯したとき` (Low). *tota* is the nature as a whole, all of it in its seed. 「完全に」 makes it a complete sin. Italian: *Vostra natura, quando peccò tota*. Suggested: `あなた方の本性は、その全体が罪を犯したとき`. Shared with the English.
- **l. 130** `天使たちよ、兄弟よ、そして清らかな国、` (Low). *Li angeli* is the subject. Only *frate* is an address. Italian: *Li angeli, frate, e 'l paese sincero*. Suggested: `天使たちは、兄弟よ、そして清らかな国、`.
- **ll. 139–141** `あらゆる獣と植物の魂は、 / 可能性を秘めた混合体から引き出す、 / 聖なる光の光線とその動きを。` (Medium). *lo raggio e 'l moto de le luci sante* is the subject: the stars draw forth the soul. The present text has the soul draw the ray. Italian: *L'anima d'ogne bruto e de le piante / di complession potenzïata tira / lo raggio e 'l moto de le luci sante*. Suggested: `あらゆる獣と植物の魂を、 / 可能性を秘めた混合体から引き出す、 / 聖なる光の光線とその動きが。`.

### Priority

- Medium: l. 25, ll. 139–141.

## Canto 8

Target: [ja/paradiso/08.txt](08.txt)

### Translation (`08.txt`)

- **l. 31** `その後、一人のが我らに最も近づき` (Low). Misprint: 「一人のが」. Italian: *Indi si fece l'un più presso a noi*. Suggested: `その後、一人が我らに最も近づき`.
- **ll. 46–48** `そして、いかに、どのようなものに、彼女がより大きくなるのを私は見たことか / 新たな喜びが加わったことで、 / 私が話した時、彼女の喜びの上に！` (Medium). *lei* is the light of Charles Martel. 「彼女」 is Beatrice. Italian: *E quanta e quale vid' io lei far piùe / per allegrezza nova che s'accrebbe, / quando parlai, a l'allegrezze sue!*. Suggested: `そして、いかに、どのようなものに、その光がより大きくなるのを私は見たことか / 新たな喜びが加わったことで、 / 私が話した時、その喜びの上に！`.
- **l. 74** `臣下の民を、そうでなかったならば` (Low). The condition stands twice in the sentence: 「そうでなかったならば」 is not in the Italian. Italian: *li popoli suggetti, non avesse*. Suggested: `臣下の民を、そのような統治が`.
- **l. 137** `だが汝に喜んでもらいたいと知るために、` (Low). *di te mi giova* is that Charles is pleased with Dante. The present text has him want Dante to be pleased. Italian: *ma perché sappi che di te mi giova*. Suggested: `だが汝を喜ばしく思うと知ってもらうために、`.

### Priority

- Medium: ll. 46–48.

## Canto 9

Target: [ja/paradiso/09.txt](09.txt)

### Translation (`09.txt`)

- **l. 52** `フェルトロは再び、その過ちを嘆くだろう` (Low). *ancora* is that Feltro, too, will weep. It has not wept before. Italian: *Piangerà Feltro ancora la difalta*. Suggested: `フェルトロもまた、その過ちを嘆くだろう`.
- **l. 85** `太陽と対する不和な岸辺の間を` (Low). *contra 'l sole* is against the course of the sun, eastward. The present text sets the shores against the sun. Italian: *tra ' discordanti liti contra 'l sole*. Suggested: `不和な岸辺の間を、太陽と逆向きに`.
- **l. 118** `この天から、そこには影が先端を尖らせる、` (Medium). *Da questo cielo ... fu assunta*: she was received by this heaven, not taken up out of it. Italian: *Da questo cielo, in cui l'ombra s'appunta*. Suggested: `この天に、そこには影が先端を尖らせる、`. Shared with the English.

### Priority

- Medium: l. 118.

## Canto 10

Target: [ja/paradiso/10.txt](10.txt)

### Translation (`10.txt`)

- **l. 32** `そこでは常により速く姿を現す` (Low). *più tosto* (l. 33 of the Italian) is earlier. The sun rises a little earlier each day after the equinox; it does not move faster. Italian: *congiunto, si girava per le spire*. Suggested: `そこでは日ごとにより早く姿を現す`. Shared with the English.
- **ll. 35–36** `私は気づかなかった、人が気づくように、 / いや、最初の思考が浮かぶよりも前に、その到来を。` (Medium). *com' uom s'accorge, anzi 'l primo pensier, del suo venire*: he noticed the ascent no more than one notices a thought before it comes. The present text does not make sense. Italian: *non m'accors' io, se non com' uom s'accorge, / anzi 'l primo pensier, del suo venire*. Suggested: `私は気づかなかった、人が最初の思考に、 / その到来する前には気づかぬように。`.
- **l. 44** `決して想像できぬほどに語ることはできまい。` (Medium). *sì nol direi che mai s'imaginasse* is that he could not tell it so that it could be imagined. The present text says that he could not tell it so well that it could not be. Italian: *sì nol direi che mai s'imaginasse*. Suggested: `想像できるように語ることは決してできまい。`.
- **l. 55** `死すべき者の心は、かつてかくも準備ができていなかった、` (Medium). *non fu mai sì digesto* is that no heart was ever so ready. The present text has it never so unready. Italian: *Cor di mortal non fu mai sì digesto*. Suggested: `死すべき者の心は、かつてかくも備えができていたことはなかった、`.
- **ll. 83–138** (High). Line 83 of the file holds two lines of the poem (83 and 84), so every line down to l. 138 stands one line too early, and l. 138 has only the number 「57」. The translation no longer runs parallel to the Italian. Present: l. 83 `真の愛が燃え上がり、そして愛することによって成長する、その恩寵の光が、`, l. 138 `57`. Suggested: divide l. 83 into 「真の愛が燃え上がり、」 and 「そして愛することによって成長する、その恩寵の光が、」, move the present ll. 84–137 down by one, and delete the number. In the points below that concern this part, the number is the line of the poem, and the present line of the file is one less.
- **l. 107** `あのピエトロであり、彼は貧しい寡婦と共に` (Low). *con la poverella* is like the poor widow of the Gospel. They did not make the offering together. Italian: *quel Pietro fu che con la poverella*. Suggested: `あのピエトロであり、彼は貧しい寡婦のように`.
- **ll. 125–128** `あの聖なる魂、彼は偽りの世を / 彼女についてよく聞く者に明らかにする。 / 彼女がそこから追われた肉体は / 下界のチエルダウロに横たわる。そして彼女は殉教と` (Medium). *l'anima santa*, *lei*, *ella*, *essa* are the soul of Boethius, feminine only in grammar. 「彼女」 makes a woman of him. *di lei ben ode* is to listen well to it, that is, to its book. Italian: *l'anima santa che 'l mondo fallace / fa manifesto a chi di lei ben ode. / Lo corpo ond' ella fu cacciata giace / giuso in Cieldauro; ed essa da martiro*. Suggested: `あの聖なる魂、それは偽りの世を / その言葉をよく聞く者に明らかにする。 / その魂がそこから追われた肉体は / 下界のチエルダウロに横たわる。そして魂は殉教と`. Shared with the English.

### Priority

- High: ll. 83–138.
- Medium: ll. 35–36, l. 44, l. 55, ll. 125–128.

## Canto 11

Target: [ja/paradiso/11.txt](11.txt)

### Translation (`11.txt`)

- **l. 7** `ある者は盗み、ある者は市民の商いに、` (Low). *civil negozio* is public business, not trade. Italian: *e chi rubare e chi civil negozio*. Suggested: `ある者は盗み、ある者は公の務めに、`.
- **ll. 68–69** `彼の声を聞いても、何の役にも立たなかった、 / 全世界を恐怖に陥れたその男も。` (Medium). *né valse udir che la trovò sicura ... al suon de la sua voce, colui ...*: it was of no use to hear that the man whom all the world feared found her unafraid when he called. The present text mixes up the hearing and the voice. Italian: *con Amiclate, al suon de la sua voce, / colui ch'a tutto 'l mondo fé paura*. Suggested: `話を聞かせても、何の役にも立たなかった、 / 全世界を恐怖に陥れたその男が、声をかけた時に。`.
- **l. 88** `心の卑しさも彼の瞼を重くはしなかった` (Low). *viltà di cuor* is faint-heartedness, not baseness. Italian: *Né li gravò viltà di cuor le ciglia*. Suggested: `心の気後れも彼の瞼を重くはしなかった`.
- **l. 120** `ペテロの舟を公海で正しき印へと。` (Low). *segno* is the mark steered for, not a sign. Italian: *di Pietro in alto mar per dritto segno*. Suggested: `ペテロの舟を公海で正しき的へと。`.

### Priority

- Medium: ll. 68–69.

## Canto 12

Target: [ja/paradiso/12.txt](12.txt)

### Translation (`12.txt`)

- **l. 91** `六のために二つや三つを免除することや、` (Low). *due o tre per sei* is to give two or three where six are owed. 「ために」 is “for the sake of”. Italian: *non dispensare o due o tre per sei*. Suggested: `六の代わりに二つや三つで免除することや、`.

### Priority

- Low-priority points only.

## Canto 13

Target: [ja/paradiso/13.txt](13.txt)

### Translation (`13.txt`)

- **ll. 7–8** `かの車（おおぐま座）を想像せよ、その懐には / 我らの天が夜も昼も満たされ、` (Medium). *a cu' il seno basta del nostro cielo*: the bosom of our sky is enough for the Wain, which never sets. The present text has the sky fill the bosom of the Wain. Italian: *imagini quel carro a cu' il seno / basta del nostro cielo e notte e giorno*. Suggested: `かの車（おおぐま座）を想像せよ、それには / 我らの天の懐が夜も昼も足り、`. Shared with the English.

### Priority

- Medium: ll. 7–8.

## Canto 14

Target: [ja/paradiso/14.txt](14.txt)

### Translation (`14.txt`)

- **l. 26** `かの天で生きるために、ここには見なかったのだ` (Medium). *quive* is there, in heaven, after *qui* (on earth, l. 25). 「ここには」 has him miss it on earth. Italian: *per viver colà sù, non vide quive*. Suggested: `かの天で生きるために、かの地で見なかったのだ`. Shared with the English.
- **ll. 116–117** `それは時として、身を守るために、 / 人々が知恵と術とをもって手に入れる影である。` (Medium). *lo raggio onde si lista talvolta l'ombra*: the ray draws a stripe through the shade. The present text makes the ray itself the shade. Italian: *talvolta l'ombra che, per sua difesa, / la gente con ingegno e arte acquista*. Suggested: `その光は時として、身を守るために、 / 人々が知恵と術とをもって手に入れる影に筋を引く。`.
- **l. 118** `そして、多くの弦が調和して張られた、ジグやハープが` (Low). *giga* is a viol. 「ジグ」 is a dance. Italian: *E come giga e arpa, in tempra tesa*. Suggested: `そして、多くの弦が調和して張られた、ヴィオラやハープが`.

### Priority

- Medium: l. 26, ll. 116–117.

## Canto 15

Target: [ja/paradiso/15.txt](15.txt)

### Translation (`15.txt`)

- **l. 61** `おまえは真実を信じている。なぜなら、この世の` (Medium). *questa vita* is the life in heaven, where he speaks. 「この世」 is the world below. Italian: *Tu credi 'l vero; ché i minori e ' grandi*. Suggested: `おまえは真実を信じている。なぜなら、この天の生の`.
- **l. 86** `生けるトパジオよ、` (Low). *topazio* is topaz. The common noun is transcribed. Italian: *che questa gioia prezïosa ingemmi*. Suggested: `生けるトパーズよ、`.
- **l. 104** `なぜなら時代と持参金が` (Low). *il tempo* is the age at which a daughter marries, not the times. Italian: *la figlia al padre, che 'l tempo e la dote*. Suggested: `なぜなら嫁ぐ年頃と持参金が`.

### Priority

- Medium: l. 61.

## Canto 16

Target: [ja/paradiso/16.txt](16.txt)

### Translation (`16.txt`)

- **l. 1** `おお、我らが血筋の卑小さよ、` (Medium). *poca nostra nobiltà di sangue* is our small nobility. 「卑小さ」 is meanness, and nobody glories in that (l. 2). Italian: *O poca nostra nobiltà di sangue*. Suggested: `おお、我らが血筋のささやかな高貴さよ、`.
- **ll. 14–15** `微笑みながら、咳をしたかのようだった、 / ギネヴィアの最初の過ちが記された時に。` (Low). *parve quella che tossio al primo fallo scritto di Ginevra*: Beatrice was like the lady who coughed at the first fault that is written of Guinevere. The present text loses the lady and has the fault written down at that moment. Italian: *ridendo, parve quella che tossio / al primo fallo scritto di Ginevra*. Suggested: `微笑みながら、咳をしたあの女のようだった、 / 書に記されたギネヴィアの最初の過ちに。`.
- **l. 45** `正直であるよりはむしろ語らぬ方がよい。` (Medium). *più è tacer che ragionare onesto* is that silence is more seemly than speech. It is not about honesty. Italian: *più è tacer che ragionare onesto*. Suggested: `語るよりはむしろ黙する方がふさわしい。`. Shared with the English (Low there).

### Priority

- Medium: l. 1, l. 45.

## Canto 17

Target: [ja/paradiso/17.txt](17.txt)

### Translation (`17.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 18

Target: [ja/paradiso/18.txt](18.txt)

### Translation (`18.txt`)

- **ll. 16–18** `ついに永遠の喜びが、まっすぐに / ベアトリーチェに輝き、その美しい顔から / 第二の様相をもって私を満たした。` (Low). *fin che* is as long as: his desire was free while the light contented him. 「ついに」 (at last) is another meaning. Italian: *fin che 'l piacere etterno, che diretto / raggiava in Bëatrice, dal bel viso / mi contentava col secondo aspetto*. Suggested: `永遠の喜びが、まっすぐに / ベアトリーチェに輝き、その美しい顔から / 第二の様相をもって私を満たしていた間は。`. Shared with the English.
- **l. 48** `その十字架の向こうへ、そしてロベルト・グイスカルドも。` (Low). *per quella croce* is along the cross, not to the other side of it. Italian: *per quella croce, e Ruberto Guiscardo*. Suggested: `その十字架に沿って、そしてロベルト・グイスカルドも。`.

### Priority

- Low-priority points only.

## Canto 19

Target: [ja/paradiso/19.txt](19.txt), [ja/paradiso.md](../paradiso.md)

### Translation (`19.txt`)

- No issues found.

### Summary (`paradiso.md`)

- **line 181** `シチリア王フェデリーコ3世の貪欲、そしてアンジュー家のシャルル2世の卑劣さ` (Medium). In 19:130–131 both the avarice and the baseness are Frederick's. Of Charles (19:127–129) it is said that his goodness is marked with an I (one) and the contrary with an M (a thousand). Suggested: `シチリア王フェデリーコ3世の貪欲と卑劣さ、そしてアンジュー家のシャルル2世のわずかな善行と数多の悪行`. Shared with the English.

### Priority

- Medium: summary, line 181.

## Canto 20

Target: [ja/paradiso/20.txt](20.txt)

### Translation (`20.txt`)

- **l. 130** `おお、予定説よ、なんと遠いことか` (Low). *predestinazion* is God's own act. 「予定説」 is a doctrine. Italian: *O predestinazion, quanto remota*. Suggested: `おお、神の予定よ、なんと遠いことか`.

### Priority

- Low-priority points only.

## Canto 21

Target: [ja/paradiso/21.txt](21.txt)

### Translation (`21.txt`)

- **l. 61** `「お前は顔と同じく、聴覚も定命のもの」` (Medium). *viso* is sight here, not the face. Italian: *«Tu hai l'udir mortal sì come il viso»*. Suggested: `「お前は視力と同じく、聴覚も定命のもの」`.
- **l. 99** `もはやそのような印へと歩を進めることはないだろう。` (Low). *segno* is the mark aimed at, not a sign. Italian: *a tanto segno più mover li piedi*. Suggested: `もはやそのような的へと歩を進めることはないだろう。`.

### Priority

- Medium: l. 61.

## Canto 22

Target: [ja/paradiso/22.txt](22.txt)

### Translation (`22.txt`)

- **ll. 106–107** `読者よ、もし私がいつかあの敬虔なる / 凱旋へと戻ることができ、そのために私はしばしば` (Low). *S'io torni mai* is a wish on which he swears, “so may I return”, not a condition. Italian: *S'io torni mai, lettore, a quel divoto / trïunfo per lo quale io piango spesso*. Suggested: `読者よ、どうか私がいつかあの敬虔なる / 凱旋へと戻ることができますように。そのために私はしばしば`. Shared with the English.
- **l. 127** `それゆえ、あなたがさらに私の中に入る前に、` (Medium). *t'inlei*: *lei* is the final salvation (l. 124). The present text has Dante enter Beatrice. Italian: *e però, prima che tu più t'inlei*. Suggested: `それゆえ、あなたがさらにその救いの中に入る前に、`. Shared with the English (Low there).

### Priority

- Medium: l. 127.

## Canto 23

Target: [ja/paradiso/23.txt](23.txt)

### Translation (`23.txt`)

- **l. 48** `私の微笑みを支えることができるようになったのです」。` (Low). *sostener* is to bear the sight of the smile. 「支える」 is to hold something up. Italian: *se' fatto a sostener lo riso mio»*. Suggested: `私の微笑みに耐えることができるようになったのです」。`.
- **ll. 91–92** `そして我が両の眼が心に描いたように / かの生ける星の質と量を` (Low). The subject of *mi dipinse* is *il quale e il quanto*: the star paints itself in his eyes, not the eyes the star. Italian: *e come ambo le luci mi dipinse / il quale e il quanto de la viva stella*. Suggested: `そして我が両の眼に描かれた時、 / かの生ける星の質と量が`. Shared with the English.
- **l. 112** `世界のすべての巻物を包む王者の衣は、` (Medium). *volumi* are the turning spheres, which the *Primum Mobile* wraps like a mantle. 「巻物」 is a scroll. Italian: *Lo real manto di tutti i volumi*. Suggested: `世界のすべての天球を包む王者の衣は、`. Shared with the English (Low there).
- **l. 138** `凱旋し、そして古きと新しき公会議と共に、` (Low). *concilio* is the company of the saints of the Old and the New Testament. 「公会議」 is a council of the Church. Italian: *e con l'antico e col novo concilio*. Suggested: `凱旋し、そして古きと新しき集いと共に、`.

### Priority

- Medium: l. 112.

## Canto 24

Target: [ja/paradiso/24.txt](24.txt)

### Translation (`24.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 25

Target: [ja/paradiso/25.txt](25.txt)

### Translation (`25.txt`)

- **l. 57** `その戦役が定められる前に。` (Low). *prescritto* is brought to its end. The present text reads as before it is laid down. Italian: *anzi che 'l militar li sia prescritto*. Suggested: `その戦役の終わりが定められる前に。`. Shared with the English.

### Priority

- Low-priority points only.

## Canto 26

Target: [ja/paradiso/26.txt](26.txt)

### Translation (`26.txt`)

- **l. 117** `ただ印を越えたことだけがそうであった。` (Low). *il trapassar del segno* is going beyond the bound set. 「印」 is a sign. Italian: *ma solamente il trapassar del segno*. Suggested: `ただ定められた境を越えたことだけがそうであった。`.
- **l. 141** `第一の時から、それに続く時まで、` (Low). *da la prim' ora a quella che seconda ... l'ora sesta* is to the hour after the sixth. The present text reads as the hour after the first. Italian: *da la prim' ora a quella che seconda*. Suggested: `第一の時から、次の時まで、`.

### Priority

- Low-priority points only.

## Canto 27

Target: [ja/paradiso/27.txt](27.txt)

### Translation (`27.txt`)

- **l. 56** `ここから上のすべての牧場に見える。` (Medium). *di qua sù* is seen from up here. The present text puts the wolves in the pastures above. Italian: *si veggion di qua sù per tutti i paschi*. Suggested: `この高みからはすべての牧場に見える。`.
- **l. 138** `朝をもたらし夕べを去る者（太陽）の。` (Low). *lascia sera* is that the sun leaves evening behind. It does not leave the evening. Italian: *di quel ch'apporta mane e lascia sera*. Suggested: `朝をもたらし夕べを残す者（太陽）の。`.
- **l. 146** `船尾が船首のある場所へと向きを変え、` (Low). *la fortuna ... le poppe volgerà* is that fortune will turn the sterns. The Japanese has two subjects. Italian: *le poppe volgerà u' son le prore*. Suggested: `船尾を船首のある場所へと向け変え、`.

### Priority

- Medium: l. 56.

## Canto 28

Target: [ja/paradiso/28.txt](28.txt), [ja/paradiso.md](../paradiso.md)

### Translation (`28.txt`)

- **ll. 22–23** `おそらく、光を彩る光輪が / それを囲むように見えるのと同じくらい近くに、` (Medium). *alo cigner la luce che 'l dipigne* is that the halo girds the light that paints it. The present text has the halo paint the light. Italian: *Forse cotanto quanto pare appresso / alo cigner la luce che 'l dipigne*. Suggested: `おそらく、自らを彩る光を / 光輪が囲むように見えるのと同じくらい近くに、`.
- **l. 55** `私はさらに聞かねばなりません、いかにして模範（コピー）と` (Low). *l'essemplo* is the copy, the world of the senses. 「模範」 is the model, which is *l'essemplare* in l. 56. Italian: *udir convienmi ancor come l'essemplo*. Suggested: `私はさらに聞かねばなりません、いかにして写しと`. Shared with the English (Medium there).

### Summary (`paradiso.md`)

- **line 263** `なぜ原型（エッセンプロ）とその写し（エッセンミラーレ）が` (Low). As in 28:55: *essemplo* is the copy and *essemplare* the model. The second word is also misspelled. Suggested: `なぜ写し（エッセンプロ）とその原型（エッセンプラーレ）が`. Shared with the English.

### Priority

- Medium: ll. 22–23.

## Canto 29

Target: [ja/paradiso/29.txt](29.txt)

### Translation (`29.txt`)

- **l. 1** `ラトナの二人の息子が、` (Low). *li figli di Latona* are Apollo and Diana. 「息子」 is a son. Italian: *Quando ambedue li figli di Latona*. Suggested: `ラトナの二人の子が、`.
- **l. 38** `幾世紀にもわたり創造されたと、` (Low). *di secoli de li angeli creati anzi che ...* is that the angels were created centuries before the other world. The present text has the creation last for centuries. Italian: *di secoli de li angeli creati*. Suggested: `幾世紀も隔てて創造されたと、`.
- **l. 84** `しかし前者にはより多くの罪と恥がある。` (Medium). *ne l'uno* is the one who does not believe what he preaches. 「前者」 is the one who does. Italian: *ma ne l'uno è più colpa e più vergogna*. Suggested: `しかし後者にはより多くの罪と恥がある。`.

### Priority

- Medium: l. 84.

## Canto 30

Target: [ja/paradiso/30.txt](30.txt)

### Translation (`30.txt`)

- **l. 5** `そのようなものになり始め、いかなる星も` (Low). *alcuna stella* is one star or another. 「いかなる星も」 is every star. Italian: *comincia a farsi tal, ch'alcuna stella*. Suggested: `そのようなものになり始め、いくつかの星は`.
- **ll. 59–60** `それはいかなる光もそれほど純粋ではなく、 / 私の目がそれに耐えられなかったであろうほどだった。` (Medium). *nulla luce è tanto mera, che li occhi miei non si fosser difesi*: no light is so pure that his eyes could not bear it. The present text says that they could not. Italian: *tale, che nulla luce è tanto mera, / che li occhi miei non si fosser difesi*. Suggested: `それはいかに純粋な光であろうと、 / 私の目がそれに耐えられるほどだった。`.
- **ll. 124–128** `永遠の薔薇の黄色い中心で、 / それは段をなし、広がり、そして香りを放つ、 / 常に春なる太陽への賛美の香りを、 / 口を閉ざしつつも語りたいと願う者のように、 / ベアトリーチェは私を引き寄せ、言った。「見なさい、` (Low). *qual è colui che tace e dicer vole* is said of Dante, whom Beatrice draws into the yellow of the rose. The present text says it of Beatrice. Italian: *Nel giallo de la rosa sempiterna, / che si digrada e dilata e redole / odor di lode al sol che sempre verna, / qual è colui che tace e dicer vole, / mi trasse Bëatrice, e disse: «Mira*. Suggested: `永遠の薔薇の黄色い中心へ、 / それは段をなし、広がり、そして香りを放つ、 / 常に春なる太陽への賛美の香りを、 / 口を閉ざしつつも語りたいと願う者のような私を、 / ベアトリーチェは引き寄せ、言った。「見なさい、`.
- **l. 147** `魔術師シモンがその功績ゆえにいる場所へ、` (Low). *per suo merto* is as he deserves, for his guilt. 「功績」 is merit. Italian: *là dove Simon mago è per suo merto*. Suggested: `魔術師シモンがその報いとしている場所へ、`.

### Priority

- Medium: ll. 59–60.

## Canto 31

Target: [ja/paradiso/31.txt](31.txt)

### Translation (`31.txt`)

- **l. 27** `視線も愛もすべてを一つの印に向けていた。` (Low). *segno* is the mark looked at, not a sign. Italian: *viso e amore avea tutto ad un segno*. Suggested: `視線も愛もすべてを一つの的に向けていた。`.
- **l. 95** `完璧に」「完遂するために、` (Low). The quotation marks stand twice, and the sentence breaks off. Italian: *perfettamente», disse, «il tuo cammino*. Suggested: `完璧に完遂するために、`.
- **l. 105** `その古くからの名声ゆえに飽き足らず、` (Medium). *fame* is hunger. It was taken for *fama*, “fame”. Italian: *che per l'antica fame non sen sazia*. Suggested: `その長年の渇望ゆえに飽き足らず、`.
- **ll. 109–110** `そのようであった私は、この世において / 生き生きとした慈愛を見つめながら、` (Low). *in questo mondo* goes with *gustò*: Bernard tasted that peace while in this world. The present text joins it to the beholder. Italian: *tal era io mirando la vivace / carità di colui che 'n questo mondo*. Suggested: `そのようであった私は、生き生きとした / 慈愛を見つめながら、この世において、`.

### Priority

- Medium: l. 105.

## Canto 32

Target: [ja/paradiso/32.txt](32.txt)

### Translation (`32.txt`)

- **ll. 106–107** `このようにして私は再び、マリアを / 美しく飾った者の教えに頼った、` (Medium). *abbelliva di Maria* is that he took beauty from Mary. The present text has him adorn her. Italian: *Così ricorsi ancora a la dottrina / di colui ch'abbelliva di Maria*. Suggested: `このようにして私は再び、マリアによって / 美しく輝く者の教えに頼った、`.

### Priority

- Medium: ll. 106–107.

## Canto 33

Target: [ja/paradiso/33.txt](33.txt)

### Translation (`33.txt`)

- No issues found.

### Priority

- Nothing to do.

## Summaries in three languages

Target: [ja/paradiso.md](../paradiso.md), [ja/paradiso-1.md](../paradiso-1.md)

### Summary (`paradiso.md`)

- **Canto 16, line 151** `「正当な侮蔑」` (Low). *disdegno* is indignation here; the translation has 「正当な憤り」. Italian (16:137): *per lo giusto disdegno che v'ha morti*. Suggested: `「正当な憤り」`.
- **Canto 22, line 209** `ベアトリーチェの一瞥に促され` (Low). It is a sign, not a glance. Italian (22:101): *con un sol cenno su per quella scala*. Suggested: `ベアトリーチェの合図に促され`.
- **Canto 30, line 287** `第一動天` (Low). The Primum Mobile is 「原動天」 everywhere else. Suggested: `原動天`.
- **Canto 31, line 297** `ヴェロニカの聖骸布` (Low). The Veronica is the cloth with the face of Christ (聖顔布), not the shroud. Italian (31:104): *viene a veder la Veronica nostra*. Suggested: `ヴェロニカの聖顔布`.

### One-line summary (`paradiso-1.md`)

- **Canto 15, line 15** `曽祖父カッチャグイーダの魂に出会い、愛情深く迎えられ` (Medium). Cacciaguida is the great-great-grandfather (*trisavolo*); the great-grandfather is his son, as line 139 of `paradiso.md` has it. The rest of the sentence also has Dante telling of his own life and martyrdom. Suggested: `高祖父カッチャグイーダの魂に出会い、カッチャグイーダは彼を愛情深く迎え`.

## Left unchanged

Places that were in doubt. The present text can stand as a reading of the Italian, or the point is one of wording, so no change is suggested. They are not counted.

- **11:53** `アッシジと言ってはならぬ`. The Italian has *Ascesi*, a play on “I rose”. `astra` has 「アシェージ」.
- **12:130** `アウグスティヌス`. He is the Franciscan of that name, not the Father of the Church. `astra` has the same form.
- **14:137** `私を許すために`. *per escusarmi* is to excuse himself. The whole sentence is involved.
- **25:89** `その印を置き`. *lo segno* is also read as the goal (so `astra`).
- **28:121** `他の女神たち`. *dee* is said of the orders of angels, as divine beings.
- **29:107–108** `彼女たちの言い訳にはならない`. The pronoun is for the sheep, that is, the faithful.
- **29:143 and 33:81** `永遠の価値`, `無限の価値`. *valore* is the power of God (so `astra`).

## Cross-canto points

Matters that run through several cantos. They are only listed here and are not counted.

- **`viso`**: 「顔」 (face) stands for the power of sight in 5:3 and 21:61. In the *Inferno* the same word is in 9:74.
- **`segno`**: 「印」 (sign) stands for a mark aimed at, or a bound, in 11:120, 21:99, 26:117 and 31:27.
- **Style**: parts of cantos 1, 2, 5 and 33 change to the literary style. 「；」 and 「：」 stand for 「。」 in canto 13 and elsewhere.
- **Summary of canto 31**: 「聖骸布」 is said of the Veronica, which is a cloth with the face only (「聖顔布」). The verse has only 「ヴェロニカ」.
