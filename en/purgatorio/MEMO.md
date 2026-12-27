# Review Memo

Review notes on the AI-generated English translation (`en/purgatorio/*.txt`) of all 33 cantos of the *Purgatorio*, made on 2026-12-28 on a9defa2. The translation was read against the Italian, twice, line by line. The Japanese translation of this repository was read in the same way, and the two lists were then compared, so that a point that concerns both has the same reading of the Italian and the same correction in both. Where a line was in doubt, the translations of `dante-commentary` (`astra/purgatorio/`) and `dante-la-el` (`verse/en/it/purgatorio/`) were consulted.

Only plain errors are listed: a wrong subject, object or speaker, a word taken for another, a negation or condition lost or turned round, something left out, or a sentence that cannot be understood. Wording, tone, register and literal translations that can be understood are left as they are, and the suggestions change as little as possible. Places that are not plainly wrong are under “Left unchanged”.

This memo has 33 points: 1 high (the meaning is wrong or reversed, or the text is not translated), 8 medium (a clear error of detail) and 24 low (small but plain). 3 of the medium and 6 of the low points are in the summaries (`en/purgatorio.md`, `en/purgatorio-1.md`). 21 are shared with the Japanese and marked so (see [ja/purgatorio/MEMO.md](../../ja/purgatorio/MEMO.md)); the others concern the English only. “l.” is a line of the poem, which is also the line of the file. The wording before the fix and the suggested one are in `code` type, with “/” for a line break. The points under “Left unchanged” and the cross-canto points are not counted.

The fixes were applied on 2026-12-28: 32 of the 33 points as suggested, and the 61 lines of 13:94–154, which were left in Italian, by translating them again with Gemini 2.5 Pro, since the text of this repository is its translation. The new lines were read against the Italian and have no plain error; only their quotation marks were changed, to the curly ones of the rest of the canto. The translation of them given here is for reference. The findings below describe the text before the fixes (31dcf9a). The comma at the end of 31:83 was removed together with the fix of 31:84.

The summaries (`en/purgatorio.md`, `en/purgatorio-1.md`) were checked first at the places where the translation or the Italian summary ([it/MEMO.md](../../it/MEMO.md)) has a finding, and then compared as a whole, sentence by sentence, with the Italian and Japanese ones. The points of the second check are under “Summaries in three languages”. The Italian summaries have been corrected in the same way.

Base text: the Italian of [dante-corpus](https://github.com/7shi/dante-corpus) (Project Gutenberg ebook 1000), from which the translations are made.

## Canto 1

Target: [en/purgatorio/01.txt](01.txt)

### Translation (`01.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 2

Target: [en/purgatorio/02.txt](02.txt)

### Translation (`02.txt`)

- **l. 26** `while the first white things appeared as wings;` (Low). *mentre che* is until: he says nothing until the white things turn out to be wings. Italian: *mentre che i primi bianchi apparver ali*. Suggested: `until the first white things appeared as wings;`.

### Priority

- Low-priority points only.

## Canto 3

Target: [en/purgatorio/03.txt](03.txt)

### Translation (`03.txt`)

- **l. 141** `is not made shorter by good prayers.` (Medium). *se tal decreto più corto ... non diventa* is unless the decree is made shorter. “unless ... is not made shorter” says the opposite. Italian: *più corto per buon prieghi non diventa*. Suggested: `is made shorter by good prayers.`.

### Priority

- Medium: l. 141.

## Canto 4

Target: [en/purgatorio/04.txt](04.txt)

### Translation (`04.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 5

Target: [en/purgatorio/05.txt](05.txt)

### Translation (`05.txt`)

- **l. 2** `and was following the footsteps of my duke,` (Low). *duca* is the leader, as the translation has it in most places. Virgil is no duke. The same at 6:71, 8:88, 17:64, 18:112, 21:76 and 27:41. Italian: *e seguitava l'orme del mio duca*. Suggested: `and was following the footsteps of my leader,`.
- **l. 54** `here a light from heaven made us aware,` (Low). *quivi* is at that moment of their death, in the *ultima ora* of l. 53. “here” moves it to Purgatory. Italian: *quivi lume del ciel ne fece accorti*. Suggested: `there a light from heaven made us aware,`. Shared with the Japanese.

### Priority

- Low-priority points only.

## Canto 6

Target: [en/purgatorio/06.txt](06.txt), [en/purgatorio.md](../purgatorio.md)

### Translation (`06.txt`)

- **l. 81** `to make festival for his citizen here;` (Low). *cittadin suo* is a man of the same city. Italian: *di fare al cittadin suo quivi festa*. Suggested: `to make festival for his fellow citizen here;`. Shared with the Japanese.

### Summary (`purgatorio.md`)

- **line 51** `another who drowned while hunting` (Low). As in 6:15: the pursuit in a battle, not a hunt. Suggested: `another who drowned in the chase`. Shared with the Japanese.

### Priority

- Low-priority points only.

## Canto 7

Target: [en/purgatorio/07.txt](07.txt), [en/purgatorio.md](../purgatorio.md)

### Translation (`07.txt`)

- No issues found.

### Summary (`purgatorio.md`)

- **line 65** `a line on the ground that Dante would not be able to cross` (Low). In 7:53–54 Sordello says it to Virgil. Suggested: `a line on the ground that Virgil would not be able to cross`. Shared with the Japanese.
- **line 67** `Virgil advises not to descend among them yet` (Medium). The speaker of 7:85–90 is Sordello, *'l Mantoan che ci avea vòlti*. Suggested: `Sordello advises not to descend among them yet`. Shared with the Japanese.
- **line 69** `Philip III of France and his father-in-law Charles I of Anjou, grieving over the vicious life of the 'plague of France'` (Medium). In 7:109 the two are the father and the father-in-law of Philip the Fair: Philip III and Henry I of Navarre. Charles of Anjou is *colui dal maschio naso* of l. 113. Suggested: `Philip III of France and Henry I of Navarre, father and father-in-law of the 'plague of France', grieving over his vicious life`. Shared with the Japanese.

### Priority

- Medium: summary, line 67, line 69.

## Canto 8

Target: [en/purgatorio/08.txt](08.txt)

### Translation (`08.txt`)

- **l. 75** `which it is fitting that, wretched one!, she still longs for.` (Medium). *convien che ... ancor brami* foretells that she will long for them again. The present text has her longing now. Italian: *le quai convien che, misera!, ancor brami*. Suggested: `which she must yet, wretched one!, long for again.`. Shared with the Japanese.

### Priority

- Medium: l. 75.

## Canto 9

Target: [en/purgatorio/09.txt](09.txt)

### Translation (`09.txt`)

- **ll. 61–62** `Here she set you down, but first showed me / her beautiful eyes that open entrance;` (Medium). *li occhi suoi belli* is the subject: her eyes pointed out the entrance. As it stands, she shows him her eyes. Italian: *Qui ti posò, ma pria mi dimostraro / li occhi suoi belli quella intrata aperta*. Suggested: `Here she set you down, but first her beautiful eyes / showed me that open entrance;`. Shared with the Japanese.

### Priority

- Medium: ll. 61–62.

## Canto 10

Target: [en/purgatorio/10.txt](10.txt)

### Translation (`10.txt`)

- **l. 106** `I do not wish, however, reader, that you be dismayed` (Low). *smagarsi di* is to be turned away from something. “dismayed from” does not make sense. Italian: *Non vo' però, lettor, che tu ti smaghi*. Suggested: `I do not wish, however, reader, that you be turned`. Shared with the Japanese.
- **l. 127** `Of what does your spirit float on high,` (Low). *Di che* asks for the reason. “Of what” does not make sense. Italian: *Di che l'animo vostro in alto galla*. Suggested: `Because of what does your spirit float on high,`.

### Priority

- Low-priority points only.

## Canto 11

Target: [en/purgatorio/11.txt](11.txt)

### Translation (`11.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 12

Target: [en/purgatorio/12.txt](12.txt)

### Translation (`12.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 13

Target: [en/purgatorio/13.txt](13.txt)

### Translation (`13.txt`)

- **l. 8** `the bank appeared bare and the path appeared sheer` (Low). *schietta* is plain: there are no carvings on it (l. 7). “sheer” is steep. Italian: *parsi la ripa e parsi la via schietta*. Suggested: `the bank appeared bare and the path appeared plain`. Shared with the Japanese.
- **ll. 94–154** `“O frate mio, ciascuna è cittadina …` (High). These 61 lines were left in Italian. The meeting with Sapia is not translated at all. The Japanese has them. Suggested:

  ```text
  “O my brother, each one is a citizen
  of one true city; but you mean to say
  one who lived in Italy as a pilgrim.”
  This it seemed to me I heard for an answer
  somewhat further on than where I stood,
  so that I made myself heard still more that way.
  Among the others I saw a shade that was waiting
  by its look; and if anyone should wish to say ‘How?’,
  it raised its chin in the manner of a blind man.
  “Spirit,” I said, “who subdue yourself to climb,
  if you are the one who answered me,
  make yourself known to me either by place or by name.”
  “I was Sienese,” it answered, “and with these
  others I mend here my guilty life,
  weeping to Him that He may grant Himself to us.
  Sapient I was not, although Sapia
  I was called, and I was at the harms of others
  far more glad than at my own good fortune.
  And so that you may not think that I deceive you,
  hear if I was, as I tell you, mad,
  when the arc of my years was already descending.
  My fellow citizens were near Colle
  joined in the field with their adversaries,
  and I prayed God for that which He willed.
  There they were routed and turned into the bitter
  steps of flight; and seeing the chase,
  I took a joy unequaled by all others,
  so much that I turned upward my bold face,
  crying to God: ‘Now I fear you no more!’,
  as the blackbird did for a little fair weather.
  Peace I wished with God at the very end
  of my life; and even now my debt
  would not be lessened by penitence,
  were it not that in memory held me
  Pier Pettinaio in his holy prayers,
  who out of charity grieved for me.
  But who are you, who of our conditions
  go asking, and bear your eyes unsewn,
  as I believe, and speak while breathing?”
  “My eyes,” I said, “will yet be taken from me here,
  but for a short time, for small is the offense
  done by their being turned with envy.
  Far greater is the fear by which my soul
  is held in suspense, of the torment below,
  so that already the burden down there weighs on me.”
  And she to me: “Who then has led you
  up here among us, if you believe you will return below?”
  And I: “This one who is with me and says no word.
  And I am alive; and therefore ask of me,
  chosen spirit, if you wish that I move
  my mortal feet for you over there as well.”
  “Oh, this is so new a thing to hear,”
  she answered, “that it is a great sign that God loves you;
  therefore with your prayer help me at times.
  And I ask you, by that which you most desire,
  if ever you tread the land of Tuscany,
  that among my kinsfolk you restore my good name.
  You will see them among that vain people
  that hopes in Talamone, and will lose there
  more hope than in finding the Diana;
  but the admirals will lose there still more.”
  ```

### Priority

- High: ll. 94–154.

## Canto 14

Target: [en/purgatorio/14.txt](14.txt)

### Translation (`14.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 15

Target: [en/purgatorio/15.txt](15.txt)

### Translation (`15.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 16

Target: [en/purgatorio/16.txt](16.txt)

### Translation (`16.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 17

Target: [en/purgatorio/17.txt](17.txt)

### Translation (`17.txt`)

- **l. 106** `Now, why love can never from the well-being` (Low). *perché* gives the reason for what follows: since love cannot turn from its subject, all things are safe from self-hate. With “why” the sentence has no end. Italian: *Or, perché mai non può da la salute*. Suggested: `Now, since love can never from the well-being`.

### Priority

- Low-priority points only.

## Canto 18

Target: [en/purgatorio/18.txt](18.txt)

### Translation (`18.txt`)

- **l. 122** `who soon will make that monastery weep,` (Medium). The father is the subject of *piangerà*: he will weep for that monastery. The present text has him make the monastery weep. Italian: *che tosto piangerà quel monastero*. Suggested: `who soon will weep for that monastery,`. Shared with the Japanese.

### Priority

- Medium: l. 122.

## Canto 19

Target: [en/purgatorio/19.txt](19.txt)

### Translation (`19.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 20

Target: [en/purgatorio/20.txt](20.txt)

### Translation (`20.txt`)

- **l. 135** `saying: "Do not doubt, while I guide you."` (Low). *dubbiar* is to be afraid: the mountain has just shaken and a shout has gone up. Italian: *dicendo: «Non dubbiar, mentr' io ti guido»*. Suggested: `saying: "Do not fear, while I guide you."`. Shared with the Japanese.

### Priority

- Low-priority points only.

## Canto 21

Target: [en/purgatorio/21.txt](21.txt)

### Translation (`21.txt`)

- **ll. 41–42** `order feels the sacred rule / of the mountain, or that is outside of custom.` (Low). *la religïone de la montagna* is the subject of *senta*: the rule of the mountain feels nothing that is without order. As it stands, a thing feels the rule. Italian: *ordine senta la religïone / de la montagna, o che sia fuor d'usanza*. Suggested: `order the sacred rule / of the mountain feels, or that is outside of custom.`.
- **l. 63** `surprises the soul, and with its will it helps it.` (Low). *l'alma sorprende* is that the will takes hold of the soul. “surprises” is a false friend. Italian: *l'alma sorprende, e di voler le giova*. Suggested: `takes hold of the soul, and with its will it helps it.`. Shared with the Japanese.
- **l. 103** `Virgil turned to me with these words,` (Medium). *queste parole* is the subject: Statius's words turned Virgil toward him. Virgil says no words here. Italian: *Volser Virgilio a me queste parole*. Suggested: `These words turned Virgil to me`. Shared with the Japanese.

### Priority

- Medium: l. 103.

## Canto 22

Target: [en/purgatorio/22.txt](22.txt)

### Translation (`22.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 23

Target: [en/purgatorio/23.txt](23.txt)

### Translation (`23.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 24

Target: [en/purgatorio/24.txt](24.txt)

### Translation (`24.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 25

Target: [en/purgatorio/25.txt](25.txt)

### Translation (`25.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 26

Target: [en/purgatorio/26.txt](26.txt), [en/purgatorio.md](../purgatorio.md)

### Translation (`26.txt`)

- No issues found.

### Summary (`purgatorio.md`)

- **line 247** `guilty of unnatural heterosexual lust` (Low). In 26:82–84 the fault is the excess, *seguendo come bestie l'appetito*. The sin against nature is that of the other group. Suggested: `guilty of unrestrained heterosexual lust`. Shared with the Japanese.

### Priority

- Low-priority points only.

## Canto 27

Target: [en/purgatorio/27.txt](27.txt)

### Translation (`27.txt`)

- **l. 136** `While the happy, beautiful eyes come` (Low). *Mentre che vegnan* is until the eyes come. They are not coming yet. Italian: *Mentre che vegnan lieti li occhi belli*. Suggested: `Until the happy, beautiful eyes come`. Shared with the Japanese.

### Priority

- Low-priority points only.

## Canto 28

Target: [en/purgatorio/28.txt](28.txt)

### Translation (`28.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 29

Target: [en/purgatorio/29.txt](29.txt)

### Translation (`29.txt`)

- **l. 105** `John is with me and from him it departs.` (Low). John is the subject of *si diparte*: he agrees with Dante and departs from Ezekiel. “it departs” has no subject. Italian: *Giovanni è meco e da lui si diparte*. Suggested: `John is with me and departs from him.`.

### Priority

- Low-priority points only.

## Canto 30

Target: [en/purgatorio/30.txt](30.txt)

### Translation (`30.txt`)

- **l. 61** `on the left bank of the chariot,` (Low). *sponda* is the side of the chariot. A chariot has no bank. Italian: *in su la sponda del carro sinistra*. Suggested: `on the left side of the chariot,`.

### Priority

- Low-priority points only.

## Canto 31

Target: [en/purgatorio/31.txt](31.txt)

### Translation (`31.txt`)

- **l. 84** `to surpass how she surpassed others here, when she was.` (Low). *vincer pariemi più sé stessa antica, vincer che l'altre*: she surpasses her former self by more than she surpassed the others when she was here. The present line has no comparison and does not make sense. Italian: *vincer che l'altre qui, quand' ella c'era*. Suggested: `than she surpassed the others here, when she was here.`.
- **l. 123** `now with the one, now with the other of its regiments.` (Low). *reggimenti* are the ways it bears itself, now as a lion, now as an eagle. “regiments” is a false friend. Italian: *or con altri, or con altri reggimenti*. Suggested: `now with the one, now with the other of its bearings.`.

### Priority

- Low-priority points only.

## Canto 32

Target: [en/purgatorio/32.txt](32.txt), [en/purgatorio-1.md](../purgatorio-1.md)

### Translation (`32.txt`)

- **l. 73** `As those who, at seeing the little flowers of the apple tree` (Low). *a veder* goes with *condotti* (l. 76): they were led there to see the flowers. Italian: *Quali a veder de' fioretti del melo*. Suggested: `As those who, to see the little flowers of the apple tree`. Shared with the Japanese.
- **l. 139** `recovered itself, and was recovered` (Low). *si ricoperse ... ricoperta* is covered again, with feathers. “recovered” reads as made well. Italian: *si ricoperse, e funne ricoperta*. Suggested: `covered itself again, and covered again was`.

### Summary (`purgatorio-1.md`)

- **line 32** `finally dragged away by a prostitute and a giant` (Low). In 32:158 only the giant drags the cart away, and the whore with it. Suggested: `finally dragged away, together with a prostitute, by a giant`. Shared with the Japanese.

### Priority

- Low-priority points only.

## Canto 33

Target: [en/purgatorio/33.txt](33.txt), [en/purgatorio-1.md](../purgatorio-1.md)

### Translation (`33.txt`)

- No issues found.

### Summary (`purgatorio-1.md`)

- **line 33** `has Matelda immerse him in the Eunoè` (Low). Dante drinks from it: *lo dolce ber* (33:138). He is immersed in the Lethe, in canto 31. Suggested: `has Matelda lead him to drink from the Eunoè`. Shared with the Japanese.

### Priority

- Low-priority points only.

## Summaries in three languages

Target: [en/purgatorio.md](../purgatorio.md)

### Summary (`purgatorio.md`)

- **Canto 9, line 83** `Shortly before dawn, in the Valley of the Rulers, Dante, overcome by his mortal nature, falls asleep on the grass. He has a prophetic dream` (Medium). He falls asleep when the night has made nearly three steps (9:7–12). It is the dream that comes near the morning (9:13–19). Suggested: `In the Valley of the Rulers, Dante, overcome by his mortal nature, falls asleep on the grass. Shortly before dawn he has a prophetic dream`. Shared with the Japanese.
- **Canto 27, line 253** `Dante's resolve wavers and melts away` (Low). What softens is his stubbornness in not entering the fire. “resolve” says the opposite. Italian (27:40): *la mia durezza fatta solla*. Suggested: `Dante's stubbornness wavers and melts away`. Shared with the Japanese.

## Left unchanged

Places that were in doubt. The present text can stand as a reading of the Italian, or the point is one of wording, so no change is suggested. They are not counted.

- **2:55** `the day was being shot by the sun`. In the Italian the sun shoots the daylight. The sense is hardly changed.
- **8:114** `the highest enamel`. *sommo smalto* is literal here, and leaves the reading open.
- **12:5** `with sails and with oars`. The base text has *con l'ali*. The translation follows the reading *con la vela*.
- **12:21** `spurs on the pious`. *pïi* is rather those who feel pity.
- **24:103–104** `another apple tree`. *pomo* is a fruit tree. Its kind is not said.

## Cross-canto points

Matters that run through several cantos. They are only listed here and are not counted.

- **`duca`**: see 5:2, and 8:97 in the *Inferno*.
- **Lines left in Italian**: only 13:94–154, translated now. Every other canto has all its lines in English, apart from the Latin and Provençal kept from the original.
