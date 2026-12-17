# Matcha Picture Book — System Specification

*Following Xiao Xi on a Matcha Journey* — Whisking Tea, Seeking Flavour

> English version of SPEC.md.

## Document information

- Product: the web picture book *Following Xiao Xi on a Matcha Journey*, subtitled “Whisking Tea, Seeking Flavour”
- Public address (unchanging): https://muse.ai/s/mo-cha-di-tu-xfg70gxc0igxpt/WXWmO-w8QGzBIGHN7o0U04dOHkS2_McPeylQrx9mM0E
- GitHub introduction page: https://galaxymarttw-oss.github.io/matcha-travel/
- Purpose of this document: to record the settled content, functions, screens, data and updating rules, so that future revisions, the monthly update and acceptance checks can be measured against them; to be placed in the GitHub matcha-travel repository as SPEC.md, with this English version alongside it
- Precedence: a decision stated in this specification prevails over general design convention; a later decision prevails over an earlier one. No settled decision may be changed without the author's consent, and none may be quietly altered

## 1. Overview and readers

### 1.1 What the book is

This is a picture book read on the web — not an encyclopaedia, not a directory of shops, and not a course. The reader walks station by station with Xiao Xi, River: first hearing where tea came from, how it is whisked and how it is drunk, then travelling the world in search of matcha, and at last sitting down.

The whole book is held by one purpose, peace. From Bodhidharma to Eisai to Sen no Rikyū, and on to the tea ways of many lands, tea is an invitation to sit down. The closing passage in its original words, 「茶，是请人坐下」, is kept character for character at the end of the book: no character changed, no punctuation altered, and no paraphrase put in its place (see 3.10).

### 1.2 Voice

- As a mother reading to her child: spare, warm and clear, yet never childish for the adult who reads aloud
- A storybook for a journey taken in play — light in tone, leading everyone out to wander; never a task discharged, never a heap of terminology
- The author's instructions are not repeated, and the language of specifications never enters the story itself
- The story is threaded through: each station leads on from the one before, rather than standing as a row of unrelated encyclopaedia cards
- The author's own words appear once only, at the opening, distilled into the spirit of *ichi-go ichi-e* — one time, one meeting — and signed “— Clare”; the “Matchalover's View” is the author herself, placed at the opening only and drawn from her own work, never repeated chapter by chapter

### 1.3 Readers

- Parents and children reading together: the adult reads aloud, the child looks at the pictures and opens the stories
- Lovers of matcha: those who wish to know the history of tea, its utensils, the tea ways of different places, and this month's matcha-season events
- Travellers: those who, before setting out, look up a city's matcha map and its shops
- Readers overseas: those who read the book in one of its seven languages (see 3.12)

### 1.4 Aims

- That the reader close the book remembering one thing: tea is an invitation to sit down
- That matcha-season information be renewed each month, be findable, and carry dates and places that can be checked
- That the work have a fixed public address — searchable, shareable, and not dependent on any single platform account for its survival

## 2. Needs analysis

### 2.1 Where readers are left wanting

- Knowledge of tea lies scattered across encyclopaedias, videos and social posts; a child cannot find a way in, and an adult cannot thread it together
- Song-dynasty whisked tea and Japanese matcha are constantly taken for one and the same, and the names and uses of the utensils will not align
- News of matcha events goes stale quickly; by the time it is found the event has often ended, or its date and place were never clearly written
- Maps of shops abound, yet no one can tell which shop is still open, and which the author has written about herself
- Official event photographs are under copyright and cannot simply be placed in the book

### 2.2 Reader stories

- As a mother, I want a tea story that never dulls to read to my child, where touching a picture opens a small tale
- As a lover of matcha, I want Song whisked tea and Japanese matcha clearly told apart, with utensils that explain themselves when opened
- As a traveller, I want, before I set out, the local matcha map and the shops still open
- As a reader overseas, I want the whole book in my own language, not merely its headings translated
- As the author, I want to renew only the matcha-season chapter each month, the address unchanged and old links still opening

### 2.3 Order of priorities

1. Settled decisions are not undone: Xiao Xi's form, the original words at the close, the naming of places, the unchanging address
2. Correctness of content: the history of tea graded by evidence; what cannot be found is not invented
3. Ease of reading: history first and maps last, folded sections taking no room, the first screen opening first
4. Ease of renewal: the matcha season checked and renewed at the start of each month, the other chapters undisturbed
5. Findability: the public pages open to search engines, share links lasting

### 2.4 What may be included

- A matcha shop need not be a specialist shop: a café with a matcha character, or a matcha cake, counts
- A shop closed or vanished is never presented as still open; a place that no longer exists is not imported
- Shops the author has written about on her blog or Facebook page, and which are still open, come first
- A blog address and its images are filled in only when found; when not found they are left blank, never invented

## 3. Functional specification

### 3.1 Xiao Xi, River — the guide

- Her opening words are fixed: in Chinese, 「我是River 小浠」; in English, “I'm River, Xiao Xi” — with no further self-introduction added
- She never calls herself a mascot, and nowhere in the book is that word used of her
- Her form: a round face, large eyes, a matcha-green leaf in her hair, modern dress with little kimono, holding a proper bamboo chasen — not a dumpling, not a stirring stick
- The little girl, the old gentleman and the other figures likewise wear modern dress
- Xiao Xi threads the journey together: at every station she leads the reader in and leads the reader out, keeping the feeling of play

### 3.2 A history of tea around the world

- The author leads the way; one picture sets the teas of many lands side by side, rather than piling up long texts country by country
- It must include Iran, Turkey, Ireland, Sri Lanka, the süütei tsai of Mongolia, and the carriage of brick tea along the Silk Road and the Tea Horse Road
- The place once given to the Americas is given to Iran — settled, and no history of tea in the Americas is to return
- Figures appear as chibi animated drawings — Lu Yu, Eisai, Sen no Rikyū and others — in a Japanese realist-anime manner, in correct chronological order, each opening onto its story
- Jingshan Temple is shown in a true photograph, never passed off in a schematic drawing

### 3.3 Song whisked tea and Japanese matcha — to be kept distinct

- Song-dynasty whisked tea is not made by simply whisking Japanese matcha powder: the cake tea is toasted, crushed, ground, sieved through silk, blended to a paste in a warmed bowl, and whisked as water is added in stages until the foam clings to the bowl — each step written out in turn
- Japanese matcha is described in its own passage; the two are never written as one, and never share one set of step pictures
- The reader who finishes can say how they differ: in the form of the tea, in the tools, and in the hand that makes it

### 3.4 Utensils

- All hand-drawn, each opening onto its explanation
- The tools of Song whisked tea and the tools of the Japanese tea way are set out separately and named separately, never mixed in one group
- Every utensil is given its name, its use, and the step at which it is used

### 3.5 Wa, kei, sei, jaku — harmony, respect, purity, tranquillity

- One composite animated picture explains harmony, respect, purity and tranquillity to a child; it is not split into four
- The picture is shown whole and never cropped when reduced; the four characters and the scene are all to be seen

### 3.6 The tea room and its architecture

- Japanese architecture unfolds from a single picture when opened, the words woven into the image, and the image finely made
- The large pictures of the tea-room series are folded away and take no room until opened
- In the tokonoma alcove hangs calligraphy, not a painting; the Mikazuki calligraphy belongs with the tea room and its alcove, not with the matcha season
- The roji garden path has no little garden — a later decision, replacing the earlier wording that marked out a small roji garden

### 3.7 The Book of Tea Ways Around the World

- The chapter title is fixed: “The Book of Tea Ways Around the World”
- Wang Xufeng is always Professor Wang, never Grandmother Wang; her place is written as Hangzhou
- Of Taiwan's books only *Gold Leaf* (《茶金》) remains, television drama included, and one book from Britain; the three tea-way novels of Iran, Turkey and Ireland are all placed in the book
- *Gold Leaf* and Professor Wang's books are introduced separately: never “the book takes us travelling”, and never any suggestion that Professor Wang's book mentions *Gold Leaf*
- At the close, thanks are given to Professor Wang and to AxMon

### 3.8 Films of the tea way

- The tea way is the subject — taking in afternoon tea in China, Taiwan, Japan and Britain — and awards are not dwelt upon
- The five best loved by viewers in each region are chosen
- Japan comes last, with only its best-known film, *Every Day a Good Day* (《日日是好日》); every other place has two
- Only one film of Sen no Rikyū is introduced

### 3.9 The matcha season

- The tenth chapter holds the matcha season, its events and their photographs; no parfait picture is used
- Only three chosen posters remain, numbered 1, 2 and 3: the signed cherry-blossom poster, the AxMon poster, and the blockchain poster — the last being the SolSea 2021 Spring Event — divided between “Back to 2021” and “Looking to the Future”
- The matcha metro maps of Taipei and Kaohsiung are shown folded
- At the start of each month the overseas matcha season is renewed once (see chapter 7): date, place and source checked, nothing invented
- Official event photographs are not used; where a scene is needed, a hand-drawn illustration stands in its place and is marked as an illustration

### 3.10 The close of the book

- The original passage 「茶，是请人坐下」 — tea is an invitation to sit down — is kept character for character: no character changed, simplified and traditional forms untouched, no punctuation altered, no sentence removed
- Signed “— Clare”
- The footer is fixed: Copyright@ Chen Yu, Chu
- Thanks are given to Professor Wang and to AxMon; the words “Clare FB 图片” appear nowhere in the book

### 3.11 Maps — placed last

- The structure is fixed: first the history and its stories, the maps last, following Xiao Xi around the world in search of matcha
- Every regional map can be folded: the maps of Taiwan, China and Japan alike, none unfolded by default
- To China are added Chengdu, Shenzhen and Tianjin; the Taiwan map includes Penghu; Japan is given more cities
- The old maps of Taipei and Kaohsiung are brought in for a comparison of then and now, the map interface made easy to use, and any picture not shown supplied
- Places are named by their names, without China/Taiwan contrast labels, avoiding a politicised pairing — throughout the book, not in the maps alone

### 3.12 Seven languages

- Seven complete versions: 繁體中文, 简体中文, English, 日本語, Español, Deutsch, Français
- Changing the language changes the whole book, not its headings alone; Xiao Xi's English opening remains fixed as “I'm River, Xiao Xi”
- The English type is to be elegant, in keeping with the temper of the book
- The original passage at the close is not rewritten when the language changes (see 3.10)

### 3.13 The LINE bot — Taiwan, Hong Kong and Macau

- The LINE bot holds the shops of Taiwan, Hong Kong and Macau, 707 in all; places beyond Taiwan belong to the web picture book and its maps
- A reply carries the shop's blog address and image where found; where not found they are left blank, never invented
- Shops whose place no longer exists, and shops that have closed, are not imported and never treated as still open
- The bot is a private service and its back office is not public; its deployment address does not change, redeployment uses the same deployment, and no new deployment is created and no shops pasted in again

## 4. Screens and flow

### 4.1 Visual temper

- The aesthetic of the Song: simplicity, wabi-sabi, yūgen — much empty space, little ornament, nothing piled to fill the page
- The background is the author's own picture of Galaxy Mart beneath the cherry tree; the co-created AxMon picture may be used
- Cherry blossom drifts down slowly, as in Kyoto or Liangzhu: no flickering, no sound
- Pictures are fine yet made small, and the first screen opens first (see chapter 8)

### 4.2 The order of reading

1. The cover: the title, the subtitle “Whisking Tea, Seeking Flavour”, and Xiao Xi's opening, 「我是River 小浠」
2. The author's words — here only, in the *ichi-go ichi-e* version, signed — Clare
3. The history of tea around the world and the stories of its figures, opened to be read
4. Song whisked tea, Japanese matcha, and the utensils, hand-drawn and opened one by one
5. The composite animated picture of harmony, respect, purity and tranquillity; the tea room and its architecture, folded and unfolded
6. The Book of Tea Ways Around the World, and the films of the tea way, Japan last
7. The tenth chapter, the matcha season: the three chosen posters and this month's events
8. The maps, last: each region folded, opened to find a shop
9. The close: the original passage, the thanks, and the copyright footer

### 4.3 Rules of interaction

- What opens — a figure, a utensil, a building — unfolds when touched and folds again at another touch; unfolding never leaves the page and never loses the reader's place
- Folded sections rest closed by default, their headings making clear what lies within; the maps, the large tea-room pictures and the metro maps are all alike in this
- The language switch rests in a fixed place on the page, and changing language leaves the reader in the same chapter
- On a phone the book is read one-handed: no words spilling over, no picture cropped at its edge, every fold easy to touch

## 5. Data specification

### 5.1 Fields for a shop

| Field | Meaning |
| --- | --- |
| Shop name | The official form; never renamed |
| City / region | Named by place, no contrast label |
| Address | Entered once checked; marked to follow |
| Standing | Open / closed / place no longer exists |
| Blog address | Only when found; else left blank |
| Image | Only when found; source noted |
| Source | Blog, page or map list |
| Date checked | Last confirmed open |

- A shop whose standing is not “open” appears neither in search results nor among the maps' recommendations
- A shop whose address is still to follow may be included, but must be marked as such and never dressed as complete

### 5.2 Fields for an event — the matcha season

| Field | Meaning |
| --- | --- |
| Event name | The official name, as written |
| Dates | First and last day, in full |
| Place | City and venue |
| Substance | What it is, in one sentence |
| Source link | Official or checkable origin |
| Date checked | The day it was checked |
| Illustration | Hand-drawn, marked as such |

- Where date, place or source is missing, the event is not listed; what cannot be found is not used, and nothing is invented
- An event that has ended is removed from the month's list; no stale news is left to mislead the reader
- Official photographs are not used, and an illustration never passes itself off as a photograph of the scene

### 5.3 Keeping the data

- The original manuscripts (md) are not public; what is public is the introduction page and the picture-book web pages, and nothing private is written into a public page
- Large pastes for deployment are done in batches: pasted in parts, each part saved, deployed once before the rest is pasted — never everything pasted before anything is saved
- The author's cloud space is not used to pass files, and large files are not relayed through the assistant

## 6. Content and evidence

### 6.1 Grades of evidence

- Confirmed: a checkable source exists, and it is written as it stands
- Tradition, or a later account: it must be marked “it is said”, never written as settled
- Inference: marked as inference, never spoken of as fact
- No evidence: it is said plainly that there is none, or it is not written; no answering ahead of the evidence, no filling with imagination

### 6.2 The tea history of Jingshan — as corrected

- Dōgen visited Ruyan at Jingshan around 1224; it is not that he practised Zen at Jingshan in 1223
- That Enni studied under Wuzhun Shifan at Jingshan can be confirmed; of the tea seed one may say only that he brought it back from Song — it cannot be shown to be Jingshan seed, and there is no evidence he brought back the Jingshan tea banquet
- That Nanpo Shōmyō transmitted the tea stand, and that Shinchi Kakushin transmitted miso, are later accounts and are marked “it is said”

### 6.3 Lines not to be crossed in writing

- Places are named by their names, without China/Taiwan contrast labels; Professor Wang is written with Hangzhou
- No competitor is attacked, and no other product or shop disparaged
- No price, link, address, blog address, image or rating is invented
- Nothing private of the author's — birthday, birth chart, address, telephone and the like — is written into public content

## 7. The monthly renewal — the matcha season

Once at the start of each month, the matcha-season chapter alone is renewed and the other chapters are left undisturbed.

1. Check: find the month's overseas matcha-season events and verify each in turn — name, dates, place, source link
2. Choose: only what has date, place and source complete is taken; what cannot be found, has ended, or rests on an unreliable source is not
3. Write: fill the fields of 5.2, keeping the picture book's narrative voice and never writing a press release
4. Illustrate: official photographs are not used; where a scene is needed, a hand-drawn illustration is made, marked as such, and placed only with the author's consent
5. Publish: renew at the original public address, the address unchanged; before publishing, the author's consent is obtained
6. Verify: open the public link itself and confirm the new events and illustration are truly in the public version before reporting completion; before that opening and checking, no claim of synchronisation is made
7. Clear: last month's ended events are removed, and no stale news remains

## 8. Non-functional requirements

### 8.1 Speed

- Speed is a hard requirement: pictures compressed and loaded lazily, as the reader scrolls to them; the first screen opens first and does not wait for every picture in the book
- Folded large pictures do not load their unfolded content by default; it loads when opened
- Animation — the slow fall of cherry blossom — never slows the reading, never flickers, and makes no sound

### 8.2 Layout and compatibility

- The phone comes first: no words spilling over, no picture cropped at its edge, folds and the language switch easy to use
- After a change among the seven languages the layout holds, and long strings do not burst their buttons
- The public address does not change over the long term, and old share links keep working

### 8.3 Being found

- The GitHub introduction page and the picture book's public pages can be taken up by search engines: title, description, sitemap and robots all complete
- The three sites — matcha, Jingfang and AIGP — link to one another in their footers, so a reader can find each from the others
- Whether a search engine has in fact taken a page up is settled by an actual query; what has not been taken up is never claimed as taken up

## 9. Acceptance checklist

### 9.1 Settled decisions, held fast

- [ ] The public address is unchanged and old links open
- [ ] Xiao Xi opens with 「我是River 小浠」, and nowhere in the book calls herself a mascot
- [ ] Xiao Xi has a round face and large eyes, a matcha-green leaf in her hair, modern dress, and a proper bamboo chasen in hand
- [ ] The closing passage 「茶，是请人坐下」 stands character for character unchanged
- [ ] The author's words appear at the opening only, signed — Clare; the footer reads Copyright@ Chen Yu, Chu
- [ ] Places are named by their names, without China/Taiwan contrast labels; Wang Xufeng is Professor Wang
- [ ] History comes first and the maps last, and every regional map can be folded

### 9.2 Content

- [ ] The history of tea around the world includes Iran, Turkey, Ireland, Sri Lanka, the süütei tsai of Mongolia, and the Silk Road / Tea Horse Road
- [ ] The steps of Song whisked tea are complete and written apart from Japanese matcha; the utensils are hand-drawn and open one by one, Song and Japanese apart
- [ ] Harmony, respect, purity and tranquillity stand in one composite animated picture, shown whole and uncropped
- [ ] In The Book of Tea Ways Around the World, *Gold Leaf* and Professor Wang's books are kept apart, and the books of Iran, Turkey and Ireland are all present
- [ ] Among the films Japan comes last with *Every Day a Good Day* alone; there is only one film of Sen no Rikyū
- [ ] The matcha season holds three chosen posters numbered 1, 2 and 3, divided between Back to 2021 and Looking to the Future
- [ ] The tea history of Jingshan follows the corrected account of 6.2, and tradition is marked “it is said”

### 9.3 Data and renewal

- [ ] Shop fields are complete, blog links filled in only when found, and closed shops absent from every recommendation
- [ ] The LINE bot's 707 shops — Taiwan, Hong Kong and Macau — answer normally, and its deployment address is unchanged
- [ ] Matcha-season events carry date, place and source complete, with no ended event remaining and no official photograph passed off as the book's own
- [ ] After the monthly renewal, the public link itself is opened and checked before completion is reported

### 9.4 Non-functional

- [ ] The first screen opens first; pictures are compressed and lazily loaded; cherry blossom falls slowly, soundless and unflickering
- [ ] The seven languages change completely and the layout holds
- [ ] On a phone, no words spill over, no picture is cropped at its edge, and every fold is easy to touch

## 10. Out of scope

- No commerce, nothing sold, no coin issued; the picture book carries no transaction
- The original manuscripts (md) and the LINE bot's back office are not public; what is public is the introduction page and the picture-book web pages
- No message or post is sent out on the author's behalf, and no revision is published without her consent
- Nothing of the author's is deleted; deletion requires her explicit consent and reaches only the scope she names
- Nothing private of the author's is written into public content

## Appendix: the five-part framework and this specification

Set against this product are the five parts of the framework — needs analysis, PRD writing, agent design, project practice and product thinking — with only the place of the corresponding evidence shown. No score is given by the author to herself, and where there is no evidence, no mark is given.

| Framework | What it means for the matcha picture book | Where the evidence stands |
| --- | --- | --- |
| Needs analysis | Reading together, threading tea history, checking events, shops still open | Chapter 2 |
| PRD writing | This specification: functions, screens, data fields, acceptance | Chapters 3–5 and 9 |
| Agent design | Xiao Xi's guiding narrative, the 707-shop LINE bot, monthly checking | 3.1, 3.13, chapter 7 |
| Project practice | The web book live in public, seven languages, posters, folded maps | 3.9, 3.11, 3.12 |
| Product thinking | Peace; an invitation to sit down; places named; drawings for photos | 1.1, 3.9, 6.3 |

- This appendix sets the correspondence out only; it gives no marks and makes no ranking
- Should a report of capability be made one day, its measures and sources of evidence must be settled afresh; this table is not to be used directly to award marks
