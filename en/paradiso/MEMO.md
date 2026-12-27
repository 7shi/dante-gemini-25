# Review Memo

Review notes on the AI-generated English translation (`en/paradiso/*.txt`) of all 33 cantos of the *Paradiso*, made on 2026-12-28 on a9defa2. The translation was read against the Italian, twice, line by line. The Japanese translation of this repository was read in the same way, and the two lists were then compared, so that a point that concerns both has the same reading of the Italian and the same correction in both. Where a line was in doubt, the translations of `dante-commentary` (`astra/paradiso/`) and `dante-la-el` (`verse/en/it/paradiso/`) were consulted.

Only plain errors are listed: a wrong subject, object or speaker, a word taken for another, a negation or condition lost or turned round, something left out, or a sentence that cannot be understood. Wording, tone, register and literal translations that can be understood are left as they are, and the suggestions change as little as possible. Places that are not plainly wrong are under “Left unchanged”.

This memo has 38 points: 1 high (the meaning is wrong or reversed, or the text is not translated), 7 medium (a clear error of detail) and 30 low (small but plain). 1 of the medium and 3 of the low points are in the summaries (`en/paradiso.md`). 20 are shared with the Japanese and marked so (see [ja/paradiso/MEMO.md](../../ja/paradiso/MEMO.md)); the others concern the English only. “l.” is a line of the poem, which is also the line of the file. The wording before the fix and the suggested one are in `code` type, with “/” for a line break. The points under “Left unchanged” and the cross-canto points are not counted.

The fixes were applied on 2026-12-28: 37 of the 38 points as suggested, and the 15 lines of 18:100–114, which were left in Italian, by translating them again with Gemini 2.5 Pro, since the text of this repository is its translation. The new lines were read against the Italian and have no plain error. The translation of them given here is for reference. The findings below describe the text before the fixes (31dcf9a). `PROPER_NOUNS.tsv` has *Tobit* now. The names in their Italian form are left as they are.

The summaries (`en/paradiso.md`, `en/paradiso-1.md`) were checked first at the places where the translation or the Italian summary ([it/MEMO.md](../../it/MEMO.md)) has a finding, and then compared as a whole, sentence by sentence, with the Italian and Japanese ones. The second check found nothing more in the English. The points in the summaries of cantos 4, 5 and 19 were added after a reading of the Italian ones, which have been corrected in the same way.

Base text: the Italian of [dante-corpus](https://github.com/7shi/dante-corpus) (Project Gutenberg ebook 1000), from which the translations are made.

## Canto 1

Target: [en/paradiso/01.txt](01.txt)

### Translation (`01.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 2

Target: [en/paradiso/02.txt](02.txt)

### Translation (`02.txt`)

- **l. 109** `so you, remaining in your intellect,` (Low). *così rimaso te* is Dante left bare of his error, as the snow is left bare of its cold and color. “remaining in your intellect” has lost this. Italian: *così rimaso te ne l'intelletto*. Suggested: `so you, left thus bare in your intellect,`.

### Priority

- Low-priority points only.

## Canto 3

Target: [en/paradiso/03.txt](03.txt)

### Translation (`03.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 4

Target: [en/paradiso/04.txt](04.txt), [en/paradiso.md](../paradiso.md)

### Translation (`04.txt`)

- **l. 48** `and the other who made Tobias healthy again.` (Low). *l'altro che Tobia rifece sano*: the one who is healed is the father, Tobit. Tobias is his son. Italian: *e l'altro che Tobia rifece sano*. Suggested: `and the other who made Tobit healthy again.`. Shared with the Japanese.

### Summary (`paradiso.md`)

- **line 35** `did not have such an integral will, otherwise they would have returned to the cloister once free, as Lawrence and Mucius did` (Low). In 4:82–86 Lawrence and Mucius are examples of a whole will. The present text has them return to the cloister. Suggested: `did not have a will as integral as that of Lawrence and Mucius, otherwise they would have returned to the cloister once free`. Shared with the Japanese.

### Priority

- Low-priority points only.

## Canto 5

Target: [en/paradiso/05.txt](05.txt), [en/paradiso.md](../paradiso.md)

### Translation (`05.txt`)

- **l. 55** `But let no one shift a cargo to his shoulder` (Low). *trasmuti carco a la sua spalla* is to change the burden on one's shoulder, that is, the matter of the vow. Italian: *Ma non trasmuti carco a la sua spalla*. Suggested: `But let no one change the burden on his shoulder`.
- **l. 120** `to be enlightened by us, satisfy yourself at your pleasure."` (Low). *di noi chiarirti* is to be told about these spirits. Italian: *di noi chiarirti, a tuo piacer ti sazia»*. Suggested: `to be enlightened about us, satisfy yourself at your pleasure."`. Shared with the Japanese.

### Summary (`paradiso.md`)

- **line 41** `Dante's unspoken question` (Low). Dante has asked it aloud in 4:136–138. Suggested: `Dante's question`. Shared with the Japanese.

### Priority

- Low-priority points only.

## Canto 6

Target: [en/paradiso/06.txt](06.txt)

### Translation (`06.txt`)

- **l. 69** `and then for Ptolemy's sake it roused itself for ill.` (Low). *mal per Tolomeo* is to Ptolemy's harm: Caesar took his kingdom from him. “for Ptolemy's sake” says that it was done for him. Italian: *e mal per Tolomeo poscia si scosse*. Suggested: `and then, to Ptolemy's harm, it roused itself.`.

### Priority

- Low-priority points only.

## Canto 7

Target: [en/paradiso/07.txt](07.txt)

### Translation (`07.txt`)

- **l. 85** `Your nature, when it sinned completely` (Low). *tota* is the nature as a whole, all of it in its seed. “completely” makes it a complete sin. Italian: *Vostra natura, quando peccò tota*. Suggested: `Your nature, when it sinned, the whole of it,`. Shared with the Japanese.

### Priority

- Low-priority points only.

## Canto 8

Target: [en/paradiso/08.txt](08.txt)

### Translation (`08.txt`)

- **l. 25** `to one who had seen those divine lights` (Low). “had seen” and “seen” (l. 26) translate the same word (*avesse ... veduti*) twice, and the sentence breaks. Italian: *a chi avesse quei lumi divini*. Suggested: `to one who had those divine lights`.
- **l. 82** `His nature, which from generous became stingy` (Low). *che di larga parca discese*: miserly, it descended from a generous nature. The present text has two verbs and does not hold together. Italian: *La sua natura, che di larga parca*. Suggested: `His nature, which, stingy, from a generous one`.

### Priority

- Low-priority points only.

## Canto 9

Target: [en/paradiso/09.txt](09.txt)

### Translation (`09.txt`)

- **l. 118** `From this heaven, in which the shadow comes to a point` (Medium). *Da questo cielo ... fu assunta*: she was received by this heaven, not taken up out of it. Italian: *Da questo cielo, in cui l'ombra s'appunta*. Suggested: `By this heaven, in which the shadow comes to a point`. Shared with the Japanese.
- **l. 129** `and by whom envy is so lamented,` (Medium). *di cui è la 'nvidia tanto pianta* is the devil's envy, for which the world weeps. The present text has the devil lament envy. Italian: *e di cui è la 'nvidia tanto pianta*. Suggested: `and whose envy is so lamented,`.

### Priority

- Medium: l. 118, l. 129.

## Canto 10

Target: [en/paradiso/10.txt](10.txt)

### Translation (`10.txt`)

- **l. 33** `in which it ever presents itself more swiftly;` (Low). *più tosto* is earlier. The sun rises a little earlier each day after the equinox; it does not move faster. Italian: *in che più tosto ognora s'appresenta*. Suggested: `in which it presents itself ever earlier;`. Shared with the Japanese.
- **ll. 126–128** `manifest to whoever hears her well. / The body from which she was driven out lies / down in Cieldauro; and she from martyrdom` (Medium). *ella*, *lei*, *essa* are the soul of Boethius, feminine only in grammar. “her” and “she” make a woman of him. Italian: *fa manifesto a chi di lei ben ode. / Lo corpo ond' ella fu cacciata giace / giuso in Cieldauro; ed essa da martiro*. Suggested: `manifest to whoever hears it well. / The body from which it was driven out lies / down in Cieldauro; and it from martyrdom`. Shared with the Japanese.

### Priority

- Medium: ll. 126–128.

## Canto 11

Target: [en/paradiso/11.txt](11.txt)

### Translation (`11.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 12

Target: [en/paradiso/12.txt](12.txt)

### Translation (`12.txt`)

- **l. 2** `the blessed flame had ceased to speak,` (Low). *per dir tolse* is took up to say. The wheel turns as soon as the last word is spoken. Italian: *la benedetta fiamma per dir tolse*. Suggested: `the blessed flame had taken up to speak,`.
- **l. 11** `two parallel and multicolored bows,` (Low). *concolori* is of the same colors, one bow like the other. Italian: *due archi paralelli e concolori*. Suggested: `two parallel and like-colored bows,`.

### Priority

- Low-priority points only.

## Canto 13

Target: [en/paradiso/13.txt](13.txt)

### Translation (`13.txt`)

- **ll. 7–8** `imagine that Wain whose bosom / suffices for our sky both night and day,` (Medium). *a cu' il seno basta del nostro cielo*: the bosom of our sky is enough for the Wain, which never sets. The present text turns this around. Italian: *imagini quel carro a cu' il seno / basta del nostro cielo e notte e giorno*. Suggested: `imagine that Wain for which the bosom / of our sky suffices both night and day,`. Shared with the Japanese.
- **l. 127** `so did Sabellio and Arrio and those fools` (Low). The names were left in Italian. `PROPER_NOUNS.tsv` has *Sabellius* and *Arius*. Italian: *sì fé Sabellio e Arrio e quelli stolti*. Suggested: `so did Sabellius and Arius and those fools`.

### Priority

- Medium: ll. 7–8.

## Canto 14

Target: [en/paradiso/14.txt](14.txt)

### Translation (`14.txt`)

- **l. 26** `to live up there, has not seen here` (Medium). *quive* is there, in heaven, after *qui* (on earth, l. 25). “here” twice makes them the same place. Italian: *per viver colà sù, non vide quive*. Suggested: `to live up there, has not seen there`. Shared with the Japanese.

### Priority

- Medium: l. 26.

## Canto 15

Target: [en/paradiso/15.txt](15.txt)

### Translation (`15.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 16

Target: [en/paradiso/16.txt](16.txt)

### Translation (`16.txt`)

- **l. 45** `it is more honest to be silent than to speak.` (Low). *onesto* is fitting, seemly. Honesty is not the point. Italian: *più è tacer che ragionare onesto*. Suggested: `it is more fitting to be silent than to speak.`. Shared with the Japanese (Medium there).

### Priority

- Low-priority points only.

## Canto 17

Target: [en/paradiso/17.txt](17.txt)

### Translation (`17.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 18

Target: [en/paradiso/18.txt](18.txt)

### Translation (`18.txt`)

- **l. 16** `until the eternal pleasure, which directly` (Low). *fin che* is as long as: his desire was free while the light contented him. Italian: *fin che 'l piacere etterno, che diretto*. Suggested: `as long as the eternal pleasure, which directly`. Shared with the Japanese.
- **ll. 100–114** `Poi, come nel percuoter d’i ciocchi arsi …` (High). These 15 lines were left in Italian. The eagle that rises from the M is not translated. The Japanese has them. Suggested:

  ```text
  Then, as at the striking of burning logs
  innumerable sparks arise,
  from which the foolish are wont to draw auguries,
  so there appeared to rise from there more than a thousand
  lights and to ascend, some much and some little,
  just as the sun that kindles them allotted;
  and when each one was quiet in its place,
  the head and the neck of an eagle I saw
  represented by that fire set in relief.
  He who paints there has no one to guide Him;
  but He himself guides, and from Him is recalled
  that power which is the form in the nests.
  The other blessedness, that seemed at first
  content to make itself a lily on the M,
  with a little motion completed the imprint.
  ```

### Priority

- High: ll. 100–114.

## Canto 19

Target: [en/paradiso/19.txt](19.txt), [en/paradiso.md](../paradiso.md)

### Translation (`19.txt`)

- **l. 81** `with a sight that is short by a span?` (Low). *corta d'una spanna* is a sight that reaches only a span. “short by a span” has it fall short by that much. Italian: *con la veduta corta d'una spanna?*. Suggested: `with a sight that is short as a span?`.

### Summary (`paradiso.md`)

- **line 181** `the avarice of Frederick of Sicily, and the cowardice of Charles II of Anjou` (Medium). In 19:130–131 both the avarice and the baseness are Frederick's. Of Charles (19:127–129) it is said that his goodness is marked with an I (one) and the contrary with an M (a thousand). Suggested: `the avarice and baseness of Frederick of Sicily, and the scant goodness and many faults of Charles II of Anjou`. Shared with the Japanese.

### Priority

- Medium: summary, line 181.

## Canto 20

Target: [en/paradiso/20.txt](20.txt)

### Translation (`20.txt`)

- **l. 25** `so, with no delay of waiting removed,` (Low). *rimosso d'aspettare indugio* is the delay removed. “no delay ... removed” says the opposite. Italian: *così, rimosso d'aspettare indugio*. Suggested: `so, with the delay of waiting removed,`.

### Priority

- Low-priority points only.

## Canto 21

Target: [en/paradiso/21.txt](21.txt)

### Translation (`21.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 22

Target: [en/paradiso/22.txt](22.txt)

### Translation (`22.txt`)

- **l. 106** `If I ever return, reader, to that devout` (Low). *S'io torni mai* is a wish on which he swears, “so may I return”, not a condition. As a condition it does not fit the rest of the sentence. Italian: *S'io torni mai, lettore, a quel divoto*. Suggested: `So may I ever return, reader, to that devout`. Shared with the Japanese.
- **l. 127** `and therefore, before you further in-her yourself,` (Low). *t'inlei*: *lei* is the final salvation (l. 124). With “her” it seems to be a woman. Italian: *e però, prima che tu più t'inlei*. Suggested: `and therefore, before you further in-it yourself,`. Shared with the Japanese (Medium there).

### Priority

- Low-priority points only.

## Canto 23

Target: [en/paradiso/23.txt](23.txt)

### Translation (`23.txt`)

- **l. 91** `and as both my eyes depicted for me` (Low). The subject of *mi dipinse* is *il quale e il quanto*: the star paints itself in his eyes, not the eyes the star. Italian: *e come ambo le luci mi dipinse*. Suggested: `and as in both my eyes were depicted`. Shared with the Japanese.
- **l. 112** `The royal mantle of all the volumes` (Low). *volumi* are the turning spheres, which the *Primum Mobile* wraps like a mantle. “volumes” reads as books. Italian: *Lo real manto di tutti i volumi*. Suggested: `The royal mantle of all the turning spheres`. Shared with the Japanese (Medium there).
- **l. 113** `of the world, which most fervently and quickens` (Low). *che più ferve e più s'avviva*: the first verb is missing. Italian: *del mondo, che più ferve e più s'avviva*. Suggested: `of the world, which most burns and quickens`.

### Priority

- Low-priority points only.

## Canto 24

Target: [en/paradiso/24.txt](24.txt)

### Translation (`24.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 25

Target: [en/paradiso/25.txt](25.txt)

### Translation (`25.txt`)

- **l. 57** `before his term of service is prescribed.` (Low). *prescritto* is brought to its end. “before his term of service is prescribed” reads as before it is ordered. Italian: *anzi che 'l militar li sia prescritto*. Suggested: `before his term of service is ended.`. Shared with the Japanese.

### Priority

- Low-priority points only.

## Canto 26

Target: [en/paradiso/26.txt](26.txt)

### Translation (`26.txt`)

- **l. 140** `I was, with a life both pure and dishonest,` (Low). *disonesta* is dishonored, stained by the sin. “dishonest” is another word today. Italian: *fu' io, con vita pura e disonesta*. Suggested: `I was, with a life both pure and dishonored,`.

### Priority

- Low-priority points only.

## Canto 27

Target: [en/paradiso/27.txt](27.txt)

### Translation (`27.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 28

Target: [en/paradiso/28.txt](28.txt), [en/paradiso.md](../paradiso.md)

### Translation (`28.txt`)

- **l. 17** `so keen, that the eye on which it focuses` (Low). *affoca* is sets on fire, burns. Italian: *acuto sì, che 'l viso ch'elli affoca*. Suggested: `so keen, that the eye which it burns`.
- **ll. 55–56** `I must yet hear how the model / and the copy do not go in the same way,` (Medium). *l'essemplo* is the copy, the world of the senses, and *l'essemplare* is the model. The present text exchanges them. Italian: *udir convienmi ancor come l'essemplo / e l'essemplare non vanno d'un modo*. Suggested: `I must yet hear how the copy / and the model do not go in the same way,`. Shared with the Japanese (Low there).

### Summary (`paradiso.md`)

- **line 263** `why the model (the essemplo) and its copy (the esemplare) do not correspond` (Low). As in 28:55–56. The second word is also misspelled. Suggested: `why the copy (the essemplo) and its model (the essemplare) do not correspond`. Shared with the Japanese.

### Priority

- Medium: ll. 55–56.

## Canto 29

Target: [en/paradiso/29.txt](29.txt)

### Translation (`29.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 30

Target: [en/paradiso/30.txt](30.txt)

### Translation (`30.txt`)

- **l. 25** `for, like the sun on a face that most trembles,` (Low). *viso* is sight here: the sun in weak eyes, not on a face. Italian: *ché, come sole in viso che più trema*. Suggested: `for, like the sun in the sight that most trembles,`.

### Priority

- Low-priority points only.

## Canto 31

Target: [en/paradiso/31.txt](31.txt)

### Translation (`31.txt`)

- **l. 140** `fixed and intent on her warm love,` (Low). *nel caldo suo caler* is the object of Bernard's own love, that is, Mary. “her” makes the love hers. Italian: *nel caldo suo caler fissi e attenti*. Suggested: `fixed and intent on the object of his warm love,`.

### Priority

- Low-priority points only.

## Canto 32

Target: [en/paradiso/32.txt](32.txt)

### Translation (`32.txt`)

- No issues found.

### Priority

- Nothing to do.

## Canto 33

Target: [en/paradiso/33.txt](33.txt)

### Translation (`33.txt`)

- **l. 132** `for which my face was wholly set on it.` (Low). *viso* is sight here. His eyes are fixed on the circle, not his face. Italian: *per che 'l mio viso in lei tutto era messo*. Suggested: `for which my sight was wholly set on it.`.

### Priority

- Low-priority points only.

## Left unchanged

Places that were in doubt. The present text can stand as a reading of the Italian, or the point is one of wording, so no change is suggested. They are not counted.

- **15:79** `will and argument`. *argomento* is the means to carry out the will.
- **28:37** `the most sincere flame`. *sincera* is pure.
- **28:121** `the other godheads`. *dee* is said of the orders of angels, as divine beings.
- **29:37–38** `a long tract / of centuries of the angels being created`. The sense, that they were created centuries before the world, can be reached but is not plain. The Japanese has a plain error here, which is in its memo.

## Cross-canto points

Matters that run through several cantos. They are only listed here and are not counted.

- **Classical and geographical names**: some keep their Italian form: Buggea (9:92), Sicheo (9:98, but Sychaeus in *Inferno* 5:62), Demofoonte (9:101), Parmenide, Melisso and Brisso (13:125). The English column of `PROPER_NOUNS.tsv` has the same forms, so they are not counted as errors. If they are to change, the table changes with them.
- **Lines left in Italian**: only 18:100–114, translated now.
