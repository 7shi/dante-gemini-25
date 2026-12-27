# Review Memo

Review notes on the AI-generated Japanese translation (`ja/inferno/*.txt`) of all 34 cantos of the *Inferno*, made on 2026-12-28 on a9defa2. The translation was read against the Italian, twice, line by line. The English translation of this repository was read in the same way, and the two lists were then compared, so that a point that concerns both has the same reading of the Italian and the same correction in both. Where a line was in doubt, the translations of `dante-commentary` (`astra/inferno/`) and `dante-la-el` (`verse/en/it/inferno/`) were consulted.

Only plain errors are listed: a wrong subject, object or speaker, a word taken for another, a negation or condition lost or turned round, something left out, or a sentence that cannot be understood. Wording, tone, register and literal translations that can be understood are left as they are, and the suggestions change as little as possible. Places that are not plainly wrong are under “Left unchanged”.

This memo has 103 points: 3 high (the meaning is wrong or reversed, or the text is not translated), 35 medium (a clear error of detail) and 65 low (small but plain). 2 of the medium and 10 of the low points are in the summaries (`ja/inferno.md`, `ja/inferno-1.md`). 29 are shared with the English and marked so (see [en/inferno/MEMO.md](../../en/inferno/MEMO.md)); the others concern the Japanese only. “l.” is a line of the poem, which is also the line of the file. The wording before the fix and the suggested one are in `code` type, with “/” for a line break. The points under “Left unchanged” and the cross-canto points are not counted.

The fixes were applied on 2026-12-28 as suggested: all 103 points. The findings below describe the text before the fixes (31dcf9a). Of the cross-canto points, `viltà` is settled by the fixes; the quotation marks are left as they are.

The summaries (`ja/inferno.md`, `ja/inferno-1.md`) were checked first at the places where the translation has a finding, and then compared as a whole, sentence by sentence, with the Italian and English ones. The points of the second check are under “Summaries in three languages”.

Base text: the Italian of [dante-corpus](https://github.com/7shi/dante-corpus) (Project Gutenberg ebook 1000), from which the translations are made.

## Canto 1

Target: [ja/inferno/01.txt](01.txt)

### Translation (`01.txt`)

- **l. 126** `私の市に私を通して入ることを望まないのだ。` (High). *sua città* is the city of the Emperor, that is, God. 「私の」 makes it Virgil's. Italian: *non vuol che 'n sua città per me si vegna*. Suggested: `その都に私を通して入ることを望まないのだ。`.
- **l. 135** `あなたがかくも悲しげに語る者たちを見ることができるでしょう」。` (Low). *color cui tu fai cotanto mesti* are those whom you say are so sad. The sadness is theirs, not the manner of telling. Italian: *e color cui tu fai cotanto mesti»*. Suggested: `あなたがかくも悲しい者と語る人々を見ることができるでしょう」。`.

### Priority

- High: l. 126.

## Canto 2

Target: [ja/inferno/02.txt](02.txt), [ja/inferno.md](../inferno.md)

### Translation (`02.txt`)

- **l. 45** `「汝の魂は卑劣さに傷つけられている。` (Medium). *viltade* is cowardice. 「卑劣さ」 is baseness, another fault. Italian: *«l'anima tua è da viltade offesa*. Suggested: `「汝の魂は臆病さに傷つけられている。`.
- **l. 107** `彼が戦っている死が見えないのですか、` (Low). *la morte che 'l combatte* is the death that fights him. Subject and object are reversed. Italian: *non vedi tu la morte che 'l combatte*. Suggested: `彼を攻め立てる死が見えないのですか、`. Shared with the English.
- **l. 122** `なぜ心にそれほどの卑劣さを育むのだ？` (Medium). *viltà* is cowardice, as in 2:45. Italian: *perché tanta viltà nel core allette*. Suggested: `なぜ心にそれほどの臆病さを育むのだ？`.

### Summary (`inferno.md`)

- **line 15** `卑劣さに苛まれている` (Low). As in 2:45: *viltade* is cowardice. Suggested: `臆病さに苛まれている`.

### Priority

- Medium: l. 45, l. 122.

## Canto 3

Target: [ja/inferno/03.txt](03.txt), [ja/inferno.md](../inferno.md)

### Translation (`03.txt`)

- **l. 15** `一切の卑劣さも、ここでは死に絶えねばならぬ。` (Medium). *viltà* is cowardice, as in 2:45. Italian: *ogne viltà convien che qui sia morta*. Suggested: `一切の臆病さも、ここでは死に絶えねばならぬ。`.
- **l. 60** `卑劣さゆえに、大いなる拒否をした者の。` (Medium). *viltade* is cowardice, as in 2:45. Italian: *che fece per viltade il gran rifiuto*. Suggested: `臆病さゆえに、大いなる拒否をした者の。`.
- **l. 106** `それから彼らは皆こぞって引き下がり、` (Low). *si ritrasser tutte quante insieme* is that they gathered together. Drawing back does not fit the next line, where they go to the shore. Italian: *Poi si ritrasser tutte quante insieme*. Suggested: `それから彼らは皆こぞって寄り集まり、`. Shared with the English.

### Summary (`inferno.md`)

- **line 21** `すべての疑いや卑劣さを捨て` (Low). As in 3:15. Suggested: `すべての疑いや臆病さを捨て`.
- **line 23** `「卑劣さゆえに大いなる拒否をした者」` (Low). As in 3:60. Suggested: `「臆病さゆえに大いなる拒否をした者」`.

### Priority

- Medium: l. 15, l. 60.

## Canto 4

Target: [ja/inferno/04.txt](04.txt)

### Translation (`04.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 5

Target: [ja/inferno/05.txt](05.txt)

### Translation (`05.txt`)

- **l. 55** `肉欲の悪徳にあまりに打ち砕かれ、` (Medium). *esser rotto a* is to be given over to a vice. 「打ち砕かれ」 has it crush her. Italian: *A vizio di lussuria fu sì rotta*. Suggested: `肉欲の悪徳にあまりに身を任せ、`. Shared with the English.
- **l. 66** `彼は愛ゆえに最期には戦った。` (Medium). *con amore al fine combatteo*: at the end he fought with Love as his opponent. The present text has him fight for the sake of love. Italian: *che con amore al fine combatteo*. Suggested: `彼は最後には愛と戦った。`.
- **l. 80** `私は声を上げた。「おお、苦しめる魂よ、` (Low). *affannate* is suffering, wearied. The present text has the souls torment others. Italian: *mossi la voce: «O anime affannate*. Suggested: `私は声を上げた。「おお、苦しむ魂よ、`.
- **l. 89** `この失われた大気の中を訪れてくれるそなた` (Medium). *perso* is a dark purple. It was taken for *perduto*, “lost”. Italian: *che visitando vai per l'aere perso*. Suggested: `この暗紫の大気の中を訪れてくれるそなた`.
- **l. 101** `この男を捉えました、あの美しい人のことで` (Medium). *la bella persona* is Francesca's own body. The present text speaks of another person. Italian: *prese costui de la bella persona*. Suggested: `この男を捉えました、私の美しい体によって`.

### Priority

- Medium: l. 55, l. 66, l. 89, l. 101.

## Canto 6

Target: [ja/inferno/06.txt](06.txt)

### Translation (`06.txt`)

- **l. 111** `あの世では今よりも完成に近づくと考えているのだ」。` (Medium). *di là più che di qua* is after the Judgment rather than before it. They are already in the other world. Italian: *di là più che di qua essere aspetta»*. Suggested: `審判の後には今よりも完成に近づくと考えているのだ」。`. Shared with the English.

### Priority

- Medium: l. 111.

## Canto 7

Target: [ja/inferno/07.txt](07.txt)

### Translation (`07.txt`)

- **l. 7** `それから、彼はその膨れ上がった唇に向き直り、` (Low). *labbia* is the face, not the lips. Italian: *Poi si rivolse a quella 'nfiata labbia*. Suggested: `それから、彼はその膨れ上がった顔に向き直り、`.
- **l. 86** `彼女は備え、裁き、そして追い求める` (Low). *persegue suo regno* is that she carries out her rule, not that she is after a kingdom. Italian: *questa provede, giudica, e persegue*. Suggested: `彼女は備え、裁き、そして司る`. Shared with the English.
- **l. 103** `水はペルサよりも遥かに暗く、` (Medium). *persa* is a dark purple. The common noun is transcribed, and 「ペルサ」 means nothing in Japanese. Italian: *L'acqua era buia assai più che persa*. Suggested: `水は暗紫の色よりも遥かに黒く、`.
- **l. 108** `邪悪な灰色の岸辺の麓に。` (Low). *piagge* are slopes here. A shore has no foot. Italian: *al piè de le maligne piagge grige*. Suggested: `邪悪な灰色の斜面の麓に。`.

### Priority

- Medium: l. 103.

## Canto 8

Target: [ja/inferno/08.txt](08.txt)

### Translation (`08.txt`)

- **l. 49** `今、かの世で偉大な王と自惚れる者たちも、` (Medium). *là sù* is the world of the living, up above. 「かの世」 reads as the world of the dead. Italian: *Quanti si tegnon or là sù gran regi*. Suggested: `今、上の世で偉大な王と自惚れる者たちも、`.
- **l. 79** `まずは大きく回り道をせずには、` (Low). *Non sanza prima far grande aggirata*: they come there after a long way round. With only one of the two negatives, the text says that they made none, and the sentence breaks off. Italian: *Non sanza prima far grande aggirata*. Suggested: `まずは大きく回り道をしたうえで、`.
- **l. 128** `そしてすでにその向こうから坂を下りてくる、` (Medium). *di qua da lei* is on this side of the gate. The present text puts it on the other side. Italian: *e già di qua da lei discende l'erta*. Suggested: `そしてすでにその門のこちら側で坂を下りてくる、`.

### Priority

- Medium: l. 49, l. 128.

## Canto 9

Target: [ja/inferno/09.txt](09.txt)

### Translation (`09.txt`)

- **l. 1** `卑劣さが外から私に描いたその顔色は、` (Medium). *viltà* is cowardice, as in 2:45. Italian: *Quel color che viltà di fuor mi pinse*. Suggested: `臆病さが外から私に描いたその顔色は、`.
- **l. 8** `と彼は始めた、「さもなければ．．．かのような方が我らに身を捧げられた。` (Low). *tal ne s'offerse* is that one of such power offered help. 「身を捧げられた」 reads as giving up her life. Italian: *cominciò el, «se non . . . Tal ne s'offerse*. Suggested: `と彼は始めた、「さもなければ．．．かのような方が我らに助けを申し出られた。`.
- **l. 74** `顔の、かの古の泡立ちの上へ` (Low). *il nerbo del viso* is the power of sight. *viso* is not the face here. Italian: *del viso su per quella schiuma antica*. Suggested: `目の、かの古の泡立ちの上へ`.
- **l. 80** `そのように逃げるのを見た、足早に` (Low). *al passo* is on foot, at a walk. Nothing says that he hurries. Italian: *fuggir così dinanzi ad un ch'al passo*. Suggested: `そのように逃げるのを見た、歩いて`.
- **l. 104** `そして我らは大地の方へと足を進めた、` (Medium). *la terra* is the city of Dis. 「大地」 is the ground. Italian: *e noi movemmo i piedi inver' la terra*. Suggested: `そして我らは都の方へと足を進めた、`.

### Priority

- Medium: l. 1, l. 104.

## Canto 10

Target: [ja/inferno/10.txt](10.txt)

### Translation (`10.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 11

Target: [ja/inferno/11.txt](11.txt)

### Translation (`11.txt`)

- **l. 23** `終わりは危害であり、そのような終わりはすべて` (Medium). *fine* is the aim. It was taken for “end” as a close. Italian: *ingiuria è 'l fine, ed ogne fin cotale*. Suggested: `目的は危害であり、そのような目的はすべて`.

### Priority

- Medium: l. 23.

## Canto 12

Target: [ja/inferno/12.txt](12.txt)

### Translation (`12.txt`)

- **ll. 38–39** `あの方が来られたのだ、大いなる獲物を / 上の圏のディスから奪い去った方が。` (Low). *la gran preda levò a Dite del cerchio superno*: he took from Dis the great prey of the uppermost circle. *del cerchio superno* belongs to the prey, not to Dis. Italian: *che venisse colui che la gran preda / levò a Dite del cerchio superno*. Suggested: `あの方が来られたのだ、上の圏の大いなる獲物を / ディスから奪い去った方が。`.
- **l. 60** `あらかじめ選ばれた弓と小槍を手に。` (Low). *asticciuole* are arrows, not spears. Italian: *con archi e asticciuole prima elette*. Suggested: `あらかじめ選ばれた弓と矢を手に。`. Shared with the English.
- **l. 97** `ケイローンは右の臀部の方へ向き直り、` (Medium). *poppa* is the breast. He turns on his right side, not on his haunch. Italian: *Chirón si volse in su la destra poppa*. Suggested: `ケイローンは右の胸の方へ向き直り、`. Shared with the English.

### Priority

- Medium: l. 97.

## Canto 13

Target: [ja/inferno/13.txt](13.txt)

### Translation (`13.txt`)

- **l. 137** `言った、「汝は何者か、多くの棘から` (Low). *punte* are the broken ends of the branches, from which the blood comes. They are not thorns. Italian: *disse: «Chi fosti, che per tante punte*. Suggested: `言った、「汝は何者か、多くの折れ口から`.

### Priority

- Low-priority points only.

## Canto 14

Target: [ja/inferno/14.txt](14.txt)

### Translation (`14.txt`)

- **l. 33** `固いまま地上まで落ちる炎を見たように、` (Low). *salde* is that the flames stayed whole down to the ground. 「固い」 makes them hard. Italian: *fiamme cadere infino a terra salde*. Suggested: `消えぬまま地上まで落ちる炎を見たように、`. Shared with the English.
- **ll. 38–39** `そのため砂は燃え上がった、火口の下の / 熾のように、苦痛を倍加させるために。` (Medium). *com' esca sotto focile* is like tinder under the steel. The present text has embers under the tinder. Italian: *onde la rena s'accendea, com' esca / sotto focile, a doppiar lo dolore*. Suggested: `そのため砂は燃え上がった、火打ち金の下の / 火口のように、苦痛を倍加させるために。`. Shared with the English in part: there, only *focile* (Low).
- **l. 99** `今は禁じられた物のように寂れている。` (Medium). *vieta* is stale, worn out. It was taken for *vietata*, “forbidden”. Italian: *or è diserta come cosa vieta*. Suggested: `今は古びた物のように寂れている。`.
- **l. 142** `そしてその上では、あらゆる蒸気は消え去るのだ」。` (Low). *vapor* is the fire that rains down, 「炎」 in l. 35. It is not steam that is put out. Italian: *e sopra loro ogne vapor si spegne»*. Suggested: `そしてその上では、あらゆる炎は消え去るのだ」。`. Shared with the English.

### Priority

- Medium: ll. 38–39, l. 99.

## Canto 15

Target: [ja/inferno/15.txt](15.txt)

### Translation (`15.txt`)

- **l. 20** `そして我らの方へ眉をひそめていた、` (Low). *aguzzavan le ciglia* is to strain the eyes in order to see. 「眉をひそめる」 is to frown in displeasure. Italian: *e sì ver' noi aguzzavan le ciglia*. Suggested: `そして我らの方へ目を凝らしていた、`.
- **l. 46** `彼は始めた。「いかなる幸運か運命が` (Low). *fortuna* is chance here. Virgil's pupil is not called lucky for being in Hell. Italian: *El cominciò: «Qual fortuna o destino*. Suggested: `彼は始めた。「いかなる偶然か運命が`.
- **ll. 89–90** `別のテキストと共に注釈を施すために取っておきます / かの貴婦人のために。もし私が彼女のもとへたどり着けたなら、彼女は知るでしょう。` (Medium). *serbolo a chiosar ... a donna che saprà*: he keeps it for the lady to gloss, for she will know how. The present text has Dante gloss it for her. Italian: *e serbolo a chiosar con altro testo / a donna che saprà, s'a lei arrivo*. Suggested: `別のテキストと共に注釈してもらうために取っておきます / それを解する貴婦人に、もし私が彼女のもとへたどり着けたなら。`.

### Priority

- Medium: ll. 89–90.

## Canto 16

Target: [ja/inferno/16.txt](16.txt)

### Translation (`16.txt`)

- **ll. 16–17** `そして、もし矢のように降り注ぐ炎がなければ / この場所の性質上、私は言うだろう` (Low). *la natura del loco* is the subject of *saetta*: the nature of the place shoots the fire. 「性質上」 joins it to “I would say”. Italian: *E se non fosse il foco che saetta / la natura del loco, i' dicerei*. Suggested: `そして、もしこの場所の性質が矢のように放つ / 炎がなければ、私は言うだろう`. Shared with the English.
- **l. 28** `そして「もしこの不毛の地の惨めさが` (Low). *sollo* is soft, loose, said of the sand. It is not barren. Italian: *E «Se miseria d'esto loco sollo*. Suggested: `そして「もしこの柔らかな砂地の惨めさが`.
- **ll. 64–66** `「もし長く汝の魂が / 汝の肉体を導き、」と彼は再び答えた、 / 「そしてもし汝の名声が汝の後に輝くならば、` (Low). *Se lungamente l'anima conduca ...* is a wish (“so may ...”), not a condition. Italian: *«Se lungamente l'anima conduca / le membra tue», rispuose quelli ancora, / «e se la fama tua dopo te luca*. Suggested: `「どうか長く汝の魂が / 汝の肉体を導き、」と彼は再び答えた、 / 「そして汝の名声が汝の後に輝くように、`.

### Priority

- Low-priority points only.

## Canto 17

Target: [ja/inferno/17.txt](17.txt)

### Translation (`17.txt`)

- **l. 31** `そこで我々は右の土手へと下り、` (Low). *a la destra mammella* is toward the right-hand side. They are on the bank and go down from it. Italian: *Però scendemmo a la destra mammella*. Suggested: `そこで我々は右の方へと下り、`. Shared with the English.
- **l. 41** `お前が戻る間、私はこの者と話そう、` (Low). *mentre che torni* is until you return. Italian: *mentre che torni, parlerò con questa*. Suggested: `お前が戻るまで、私はこの者と話そう、`. Shared with the English.
- **l. 48** `あるときは蒸気を、またあるときは熱い土を。` (Low). *vapori* are the flames that rain down, not steam. Italian: *quando a' vapori, e quando al caldo suolo*. Suggested: `あるときは炎を、またあるときは熱い土を。`. Shared with the English.
- **l. 73** `三つの嘴を持つ袋を携えた騎士が！』と」。` (Medium). *becchi* are goats here: the arms of the Buiamonte family. It was taken for “beaks”. Italian: *che recherà la tasca con tre becchi!”»*. Suggested: `三匹の雄山羊の袋を携えた騎士が！』と」。`.
- **l. 89** `しかし恥が、彼の叱咤を私に効かせた、` (Medium). *vergogna* is the subject: shame made its threats to him. The present text has the leader scold him. Italian: *ma vergogna mi fé le sue minacce*. Suggested: `しかし恥が、私を叱りつけた、`. Shared with the English.
- **l. 130** `素早く動いていた場所から疲れ果てて下り、` (Medium). *discende ... onde si move isnello* is that it comes down to the place from which it set out swiftly. The present text takes that place as the start. Italian: *discende lasso onde si move isnello*. Suggested: `素早く飛び立った場所へ疲れ果てて下り、`. Shared with the English.

### Priority

- Medium: l. 73, l. 89, l. 130.

## Canto 18

Target: [ja/inferno/18.txt](18.txt)

### Translation (`18.txt`)

- **l. 22** `右手には新たな憐れみ、` (Low). *pieta* is anguish, not *pietà*. It is not pity that he sees. Italian: *A la man destra vidi nova pieta*. Suggested: `右手には新たな悲惨、`. Shared with the English.
- **l. 42** `「すでにこの者を見ることに、私は飢えてはいない」。` (Low). *non son digiuno* is an idiom: he has seen the man before. The literal wording cannot be understood. Italian: *«Già di veder costui non son digiuno»*. Suggested: `「この者を見るのは、私には初めてではない」。`. Shared with the English.
- **ll. 75–76** `導き手は言った。「待て、そしてその視線に捉えよ / これらの他の不運な者たちを、` (Medium). *feggia lo viso in te di quest' altri*: it is the sight of these others that is to strike Dante. The present text has him look at them. Italian: *lo duca disse: «Attienti, e fa che feggia / lo viso in te di quest' altri mal nati*. Suggested: `導き手は言った。「待て、そして受けよ、 / これらの他の不運な者たちの視線を、`. Shared with the English.

### Priority

- Medium: ll. 75–76.

## Canto 19

Target: [ja/inferno/19.txt](19.txt)

### Translation (`19.txt`)

- **l. 23** `一人の罪人の足と、太腿までの` (Low). *'l grosso* of the leg is the calf, not the thigh. Italian: *d'un peccator li piedi e de le gambe*. Suggested: `一人の罪人の足と、ふくらはぎまでの`.
- **l. 117** `お前から最初の富める教父が受け取った！」。` (Low). *patre* is the pope (Sylvester I). 「教父」 is a Father of the Church. Italian: *che da te prese il primo ricco patre!»*. Suggested: `お前から最初の富める教皇が受け取った！」。`.

### Priority

- Low-priority points only.

## Canto 20

Target: [ja/inferno/20.txt](20.txt)

### Translation (`20.txt`)

- **l. 94** `その民はすでに数を増していた、` (Medium). *già fuor ... più spesse* is that the people were once more numerous than now. The present text has them grow. Italian: *Già fuor le genti sue dentro più spesse*. Suggested: `その民はかつて今より数が多かった、`. Shared with the English.

### Priority

- Medium: l. 94.

## Canto 21

Target: [ja/inferno/21.txt](21.txt)

### Translation (`21.txt`)

- **l. 25** `すると私は振り向いた、見ることをためらう男のように` (High). *cui tarda di veder* is that he cannot wait to see. 「ためらう」 says the opposite. Italian: *Allor mi volsi come l'uom cui tarda*. Suggested: `すると私は振り向いた、早く見たいと焦る男のように`. Shared with the English.

### Priority

- High: l. 25.

## Canto 22

Target: [ja/inferno/22.txt](22.txt)

### Translation (`22.txt`)

- **ll. 49–50** `私の母は、ある領主の召使いに私を仕えさせ、 / その領主は私を悪党から産ませたのでした、` (High). The mother is the subject of both sentences: *che m'avea generato d'un ribaldo*. The present text has the lord beget him from a scoundrel. Italian: *Mia madre a servo d'un segnor mi puose, / che m'avea generato d'un ribaldo*. Suggested: `私の母は、ある領主の召使いに私を出し、 / 母は私を悪党との間に産んだのでした、`.
- **l. 116** `崖を離れさせ、岸を盾とせよ、` (Low). *lascisi 'l collo* is let us leave the top of the bank. The present text makes someone else leave it. Italian: *Lascisi 'l collo, e sia la ripa scudo*. Suggested: `崖の頂を離れ、岸を盾とせよ、`.

### Priority

- High: ll. 49–50.

## Canto 23

Target: [ja/inferno/23.txt](23.txt)

### Translation (`23.txt`)

- **l. 42** `寝間着一枚だけを身に着けているほどに。` (Medium). *tanto che solo una camiscia vesta* goes with *non s'arresta*: she does not stop even long enough to put on a shift. The present text has her wearing one. Italian: *tanto che solo una camiscia vesta*. Suggested: `寝間着一枚を身に着ける間さえ惜しんで。`. Shared with the English.

### Priority

- Medium: l. 42.

## Canto 24

Target: [ja/inferno/24.txt](24.txt), [ja/inferno.md](../inferno.md)

### Translation (`24.txt`)

- **l. 79** `我らは橋の頂から下りていった` (Low). *la testa* of the bridge is its end, where it joins the eighth bank. One cannot go down from the top. Italian: *Noi discendemmo il ponte da la testa*. Suggested: `我らは橋の端から下りていった`.
- **l. 135** `私がかの世の命を奪われた時よりも。` (Low). *l'altra vita* is life on earth, said in Hell. 「かの世」 reads as the world of the dead. Italian: *che quando fui de l'altra vita tolto*. Suggested: `私が上の世の命を奪われた時よりも。`.

### Summary (`inferno.md`)

- **line 221** `下のボルジャが姿を現す` (Low). *bolgia* is a common noun, 「濠」 everywhere else. The entry 「ボルジャ」 in `NAMES.md` goes with it. Suggested: `下の濠が姿を現す`.

### Priority

- Low-priority points only.

## Canto 25

Target: [ja/inferno/25.txt](25.txt)

### Translation (`25.txt`)

- **l. 117** `そして哀れな者は、己のそれから二つを生み出した。` (Low). *n'avea due porti* is that he had put forth two feet. 「二つ」 does not say two of what. Italian: *e 'l misero del suo n'avea due porti*. Suggested: `そして哀れな者は、己のそれから二本の足を生み出した。`.
- **l. 139** `やがてその新しい肩を彼に向け、` (Low). *li volse le novelle spalle* is that he turned his back on him. 「肩を向け」 does not say so. Italian: *Poscia li volse le novelle spalle*. Suggested: `やがてその新しい背を彼に向け、`.

### Priority

- Low-priority points only.

## Canto 26

Target: [ja/inferno/26.txt](26.txt)

### Translation (`26.txt`)

- **l. 9** `プラートが、いや他ならぬ者たちが、そなたに望むものを。` (Medium). *non ch'altri* is not to speak of others. The present text says “none other than”. Italian: *di quel che Prato, non ch'altri, t'agogna*. Suggested: `ほかの者は言うに及ばず、プラートまでもがそなたに望むものを。`.
- **l. 84** `いかにして、迷い、死に至ったのかを」。` (Low). *dove* is where. 「いかにして」 is how. Italian: *dove, per lui, perduto a morir gissi»*. Suggested: `どこで、迷い、死に至ったのかを」。`.
- **l. 91** `私はキルケから離れた、彼女は私を長引かせた` (Low). *Quando* is lost and the subject stands twice, so the clause does not join the next one. Italian: *mi diparti' da Circe, che sottrasse*. Suggested: `キルケのもとを離れた時、彼女は私を引き留めていた`.
- **l. 112** `「おお、兄弟たちよ」私は言った「幾万もの` (Low). *cento milia* is a hundred thousand. 「幾万」 is some tens of thousands. Italian: *“O frati”, dissi “che per cento milia*. Suggested: `「おお、兄弟たちよ」私は言った「十万もの`.

### Priority

- Medium: l. 9.

## Canto 27

Target: [ja/inferno/27.txt](27.txt)

### Translation (`27.txt`)

- **l. 31** `私は下にいて、なおも注意深く身をかがめていた、` (Low). *in giuso ... chino* is that he was bent downward. He stands on the bridge, not below. Italian: *Io era in giuso ancora attento e chino*. Suggested: `私はなおも注意深く、下へ身をかがめていた、`. Shared with the English.
- **l. 62** `かつて世に戻るような者へのものであったなら、` (Low). *mai* is “ever” in the future here. 「かつて」 speaks of the past. Italian: *a persona che mai tornasse al mondo*. Suggested: `いつか世に戻るような者へのものであったなら、`.
- **l. 69** `そして確かに、私の信仰は成就したであろう、` (Low). *il creder mio* is his belief that he could make amends (l. 68). 「信仰」 is religious faith. Italian: *e certo il creder mio venìa intero*. Suggested: `そして確かに、私の信じたとおりになったであろう、`.

### Priority

- Low-priority points only.

## Canto 28

Target: [ja/inferno/28.txt](28.txt), [ja/inferno.md](../inferno.md)

### Translation (`28.txt`)

- **l. 34** `そして、お前がここにいる見る者たちは皆、` (Low). The words are broken: 「お前がここにいる見る者たち」. *tutti li altri che tu vedi qui*. Italian: *E tutti li altri che tu vedi qui*. Suggested: `そして、お前がここで見る者たちは皆、`.
- **l. 42** `別の者が彼の前に再び進み出る前に。` (Low). *altri* is one of the souls that have come round again. The present text speaks of another person. Italian: *prima ch'altri dinanzi li rivada*. Suggested: `我々が彼の前に再び進み出る前に。`.
- **l. 87** `見ることから断食したいと願うであろう地を支配しているが、` (Low). *vorrebbe di vedere esser digiuno* is that he would rather not have seen it. The literal “fast” cannot be understood. Italian: *vorrebbe di vedere esser digiuno*. Suggested: `見ずにいればよかったと願うであろう地を支配しているが、`.
- **l. 107** `彼は言った、ああ！、『為されたることには頭あり』と、` (Low). *Capo ha cosa fatta* is a saying: a thing done has an end. *capo* is not a head here. Italian: *che disse, lasso!, “Capo ha cosa fatta”*. Suggested: `彼は言った、ああ！、『為されたることには結末あり』と、`. Shared with the English.

### Summary (`inferno.md`)

- **line 261** `「為されたことには頭がある」` (Low). As in 28:107. Suggested: `「為されたことには結末がある」`. Shared with the English.

### Priority

- Low-priority points only.

## Canto 29

Target: [ja/inferno/29.txt](29.txt)

### Translation (`29.txt`)

- **l. 21** `あの世であれほど高くつく罪のために」。` (Medium). *là giù* is down there in the ninth ditch. In Hell, 「あの世」 does not fit. Italian: *la colpa che là giù cotanto costa»*. Suggested: `あの下であれほど高くつく罪のために」。`.
- **l. 67** `ある者は腹ばいに、ある者は背中合わせに` (Low). *qual sovra 'l ventre e qual sovra le spalle l'un de l'altro giacea*: they lie on one another's bellies and backs. 「背中合わせ」 is back to back. Italian: *Qual sovra 'l ventre e qual sovra le spalle*. Suggested: `ある者は腹の上に、ある者は背の上に`.
- **l. 77** `主人に待たされている馬丁や、` (Medium). *aspettato dal segnorso* is that the master waits for the groom, who therefore hurries. The present text has the groom wait. Italian: *a ragazzo aspettato dal segnorso*. Suggested: `主人を待たせている馬丁や、`.
- **ll. 103–105** `「もしあなた方の記憶が、最初の世界で / 人々の心から盗み去られることなく、 / 多くの太陽の下で生き続けるのであれば、` (Low). *Se la vostra memoria non s'imboli ... ma s'ella viva* is a wish (“so may ...”), not a condition. Italian: *«Se la vostra memoria non s'imboli / nel primo mondo da l'umane menti, / ma s'ella viva sotto molti soli*. Suggested: `「どうかあなた方の記憶が、最初の世界で / 人々の心から盗み去られることなく、 / 多くの太陽の下で生き続けますように。`.
- **l. 124** `すると、もう一人の癩病者が、私に聞きつけて、` (Low). *che m'intese* is who heard me. 「私に聞きつけて」 is not Japanese. Italian: *Onde l'altro lebbroso, che m'intese*. Suggested: `すると、もう一人の癩病者が、私の声を聞きつけて、`.

### Priority

- Medium: l. 21, l. 77.

## Canto 30

Target: [ja/inferno/30.txt](30.txt)

### Translation (`30.txt`)

- **ll. 34–35** `「おお」と私は彼に言った、「もしもう一人がおまえに / 歯を突き立てないのであれば、労を厭わず` (Low). *se l'altro non ti ficchi li denti a dosso* is a wish (“so may ...”), not a condition. Italian: *«Oh», diss' io lui, «se l'altro non ti ficchi / li denti a dosso, non ti sia fatica*. Suggested: `「おお」と私は彼に言った、「どうかもう一人がおまえに / 歯を突き立てぬように。労を厭わず`.
- **l. 78** `フォンテ・ブランダと引き換えにしてもその光景を惜しまないだろう。` (Medium). *non darei la vista* is that he would not give up the sight even for the fountain. 「惜しまない」 says that he would give it gladly. Italian: *per Fonte Branda non darei la vista*. Suggested: `フォンテ・ブランダと引き換えにしてもその光景を譲りはしないだろう。`.
- **l. 113** `だかお前は、それほど真実の証人ではなかった` (Low). Misprint: 「だか」. Italian: *ma tu non fosti sì ver testimonio*. Suggested: `だがお前は、それほど真実の証人ではなかった`.
- **l. 143** `と師は言った、「お前の過ちほどではないものを。` (Medium). *Maggior difetto men vergogna lava ... che 'l tuo non è stato*: less shame washes away a greater fault than yours. The present text has a smaller one. Italian: *disse 'l maestro, «che 'l tuo non è stato*. Suggested: `と師は言った、「お前の過ちよりも大きなものを。`.

### Priority

- Medium: l. 78, l. 143.

## Canto 31

Target: [ja/inferno/31.txt](31.txt)

### Translation (`31.txt`)

- **l. 14** `その音は、こちらに向かってその道筋をたどり、` (Low). *contra sé la sua via seguitando* is said of the eyes: they follow the path of the sound back to where it came from. The present text has the sound come toward them. Italian: *che, contra sé la sua via seguitando*. Suggested: `その音は、来た道を逆にたどらせて、`. Shared with the English.
- **l. 62** `真ん中から下を、彼は十分にそれだけを現していた` (Low). The clause *ch'era perizoma dal mezzo in giù* has no verb in the Japanese, and the sentence breaks off. Italian: *dal mezzo in giù, ne mostrava ben tanto*. Suggested: `真ん中から下を隠していても、彼は十分にそれだけを現していた`.
- **l. 65** `なぜなら私はそこから三十グラン・パルミを見ていたからだ` (Low). *trenta gran palmi* is a full thirty spans. *gran* is not part of the unit. Italian: *però ch'i' ne vedea trenta gran palmi*. Suggested: `なぜなら私はそこからたっぷり三十手幅を見ていたからだ`.

### Priority

- Low-priority points only.

## Canto 32

Target: [ja/inferno/32.txt](32.txt)

### Translation (`32.txt`)

- **l. 76** `それが意志か、運命か、幸運であったか、` (Low). *fortuna* is chance here. Kicking a face is not called luck. Italian: *se voler fu o destino o fortuna*. Suggested: `それが意志か、運命か、偶然であったか、`.
- **l. 128** `上の者は下の者の歯を当てていた` (Medium). *'l sovran li denti a l'altro pose* is that the one above set his teeth in the other. The present text makes the teeth the lower one's. Italian: *così 'l sovran li denti a l'altro pose*. Suggested: `上の者は下の者に歯を立てていた`.

### Priority

- Medium: l. 128.

## Canto 33

Target: [ja/inferno/33.txt](33.txt)

### Translation (`33.txt`)

- **l. 45** `そして私の夢のせいで、誰もが恐れていた。` (Medium). *per suo sogno ciascun dubitava*: each was afraid because of his own dream. 「私の夢」 is the narrator's. Italian: *e per suo sogno ciascun dubitava*. Suggested: `そして自分の夢のせいで、誰もが恐れていた。`.
- **ll. 145–146** `この者（ブランカ）が彼の代わりに悪魔を残して / 彼の体の中に、そして彼の近親者の一人も` (Medium). *questi lasciò il diavolo in sua vece nel corpo suo*: Branca left a devil in his own body. 「彼」 reads as Michel Zanche, and the *che* of l. 144 is lost. Italian: *che questi lasciò il diavolo in sua vece / nel corpo suo, ed un suo prossimano*. Suggested: `この者（ブランカ）が自分の代わりに悪魔を残した時には、 / 自らの体の中に。そして彼の近親者の一人も`.
- **l. 151** `ああ、ジェノヴァ人よ、人々は異なる` (Low). *uomini diversi d'ogne costume* is an address: men far from all good custom. The present text breaks off in the middle. Italian: *Ahi Genovesi, uomini diversi*. Suggested: `ああ、ジェノヴァ人よ、かけ離れた者たちよ、`.

### Priority

- Medium: l. 45, ll. 145–146.

## Canto 34

Target: [ja/inferno/34.txt](34.txt)

### Translation (`34.txt`)

- **l. 97** `それは宮殿の歩廊ではなかった` (Low). *camminata* is the great hall of a palace, not a passageway. Italian: *Non era camminata di palagio*. Suggested: `それは宮殿の大広間ではなかった`. Shared with the English.
- **l. 114** `対をなし、その頂点の下で消耗させられたのは` (Low). *consunto* is put to death, said of Christ. 「消耗」 is wear. Italian: *coverchia, e sotto 'l cui colmo consunto*. Suggested: `対をなし、その頂点の下で命を奪われたのは`.

### Priority

- Low-priority points only.

## Summaries in three languages

Target: [ja/inferno.md](../inferno.md), [ja/inferno-1.md](../inferno-1.md)

### Summary (`inferno.md`)

- **Canto 1, line 9** `語り手を苦しめる霊たちを見る地獄` (Medium). The spirits suffer; they do not torment the narrator. Italian summary: *dove vedrà gli spiriti dolenti*. Suggested: `苦しむ霊たちを語り手が見る地獄`.
- **Canto 12, line 115** `ついには足首を浸すだけになり` (Low). The poem and the other two summaries have the feet. Italian (12:125): *sì che cocea pur li piedi*. Suggested: `ついには足を浸すだけになり`.
- **Canto 15, line 143** `高名な聖職者や学者であり、文法学者プリスキアヌス、法学者フランチェスコ・ダッコルソ、そしてアンドレア・デ・モッツィ司教の名を挙げると答える` (Low). The sentence is broken: Brunetto answers and names them. Suggested: `高名な聖職者や学者だと答え、文法学者プリスキアヌス、法学者フランチェスコ・ダッコルソ、そしてアンドレア・デ・モッツィ司教の名を挙げる`.
- **Canto 17, line 159** `長居するなと忠告した魂を怒らせたことを恐れ` (Medium). It is Virgil who told him to be brief, and Dante fears that a longer stay would vex him. Italian (17:76–78): *E io, temendo no 'l più star crucciasse / lui che di poco star m'avea 'mmonito, / torna'mi in dietro da l'anime lasse*. Suggested: `これ以上とどまれば、長居するなと忠告したウェルギリウスを苛立たせると恐れ`. Shared with the English.
- **Canto 28, line 259** `ピエールは彼の口をこじ開けて` (Low). The same paragraph has 「ピエル・ダ・メディチーナ」. Suggested: `ピエルは彼の口をこじ開けて`.
- **Canto 34, line 317** `その毛と凍てついた皮膚の間を` (Low). *le gelate croste* (34:75) is the crust of ice, not skin. Suggested: `その毛と凍てついた氷の殻の間を`.

### One-line summary (`inferno-1.md`)

- **Canto 6, line 6** `凍える雨の下でケルベロスに苦しめられる中、ダンテは大食の罪人チャッコに出会って` (Low). The sentence has Dante tormented by Cerberus. It is the gluttons. Suggested: `凍える雨の下でケルベロスに苦しめられる大食の罪人たちの中で、ダンテはチャッコに出会って`. Shared with the English.

## Left unchanged

Places that were in doubt. The present text can stand as a reading of the Italian, or the point is one of wording, so no change is suggested. They are not counted.

- **1:106** `あの卑しきイタリア`. *umile* is low, poor. 「卑しき」 is harsh, but it is one sense of the word.
- **3:29** `時なき色を帯びたその大気`. *sanza tempo tinta* is darkened for ever. That the air is dark is hard to see from the Japanese.
- **5:104** `この男の喜びに私を強く捉えました`. *piacer* is usually taken as his beauty or charm.
- **24:69** `怒りに駆られているように見えた`. The base text has *ad ire* (moved to go). The translation follows the reading *ad ira*, and so do `astra` and the English.
- **28:123** `おお、我よ！`. *Oh me!* is a cry of pain.
- **29:83** `スカルドヴァの鱗`. A fish of the carp family, transcribed.

## Cross-canto points

Matters that run through several cantos. They are only listed here and are not counted.

- **`viltà`**: 「卑劣さ」 (baseness) stands for cowardice in 2:45, 2:122, 3:15, 3:60 and 9:1, and in the summaries of cantos 2 and 3. In the *Paradiso* the same word is in 11:88.
- **Quotation marks**: they are not nested or closed evenly in the speeches of cantos 8, 10, 20, 21, 24, 26, 27, 30 and 33.
