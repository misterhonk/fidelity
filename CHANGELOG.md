# Changelog

Alle nennenswerten Änderungen an diesem Projekt werden hier dokumentiert.

Das Format basiert auf [Keep a Changelog](https://keepachangelog.com/de/1.1.0/),
dieses Projekt folgt [Semantic Versioning](https://semver.org/lang/de/).

Für eine App bedeutet SemVer:
**MAJOR** = Breaking Change am IndexedDB-Schema ohne automatische Migration ·
**MINOR** = Features · **PATCH** = Fixes.

## [0.123.2](https://github.com/misterhonk/fidelity/compare/v0.123.1...v0.123.2) (2026-12-24)


### Fixed

* **deps:** move the base images to nginx 1.30.9 and node 24.24.0 ([c195e5d](https://github.com/misterhonk/fidelity/commit/c195e5d9b3eb585efb7b76fa5167f4a25c00d492))
* **deps:** raise hono to 4.13.28 in the hub and the catalogue ([1c3246c](https://github.com/misterhonk/fidelity/commit/1c3246c380044d1eb87b5a7441a17ef81a3b685e))

## [0.123.1](https://github.com/misterhonk/fidelity/compare/v0.123.0...v0.123.1) (2026-11-08)


<!-- en -->
**Under the hood: the server side got sturdier.** Nothing changes on your screen.

- The app is now served by a current nginx, with the latest security fixes in the system
  underneath it.
- The catalogue no longer stalls when somebody asks for a very large label or artist. Such
  answers are worked out on the side and kept for the month.
- A shared hub can no longer fill up the disk it runs on.

<!-- de -->
**Unter der Haube: Der Server-Teil ist robuster.** Auf deinem Bildschirm ändert sich nichts.

- Die App kommt jetzt von einem aktuellen nginx, mit den neuesten Sicherheitsupdates im System
  darunter.
- Der Katalog hängt nicht mehr, wenn jemand ein riesiges Label oder einen sehr fleißigen
  Künstler abfragt. Solche Antworten entstehen nebenher und bleiben für den Monat gespeichert.
- Ein geteilter Hub kann die Platte, auf der er läuft, nicht mehr volllaufen lassen.

### Fixed

* **deps:** move the app image to nginx 1.30, the branch that still gets rebuilt ([524f9e7](https://github.com/misterhonk/fidelity/commit/524f9e7db9ea9b2d17fdde7fc21774b222596782))
* **hub:** give the hub's database file a ceiling of 512 MB ([42f4f9c](https://github.com/misterhonk/fidelity/commit/42f4f9c9a872f139c25292e20d2d9fcdd99512b9))
* **hub:** read a large catalogue answer off the request thread, once a month ([9dc6c88](https://github.com/misterhonk/fidelity/commit/9dc6c884a4a34b009c8112a29633104a7493e287))

## [0.123.0](https://github.com/misterhonk/fidelity/compare/v0.122.0...v0.123.0) (2026-11-02)


<!-- en -->
**Pass your finds on, and Sleeveside now speaks French.** A shared list lives in the link itself,
without prices, and the top find can go out as a picture.

- Share a dig: the list travels inside the link. Whoever opens it needs no account and no token.
  It never carries prices, conditions, the shop or covers, and the page credits Discogs.
- Share the top find as a picture, drawn without cover art and with "Data provided by Discogs"
  in the image.
- Sleeveside speaks French. The reasons behind each find are now built per language, so they
  read naturally in English, German and French.
- Your pressing rules now travel between your devices through your own cloud storage.

<!-- de -->
**Gib deine Funde weiter, und Sleeveside spricht jetzt Französisch.** Eine geteilte Liste steckt
im Link selbst, ohne Preise, und den besten Fund kannst du als Bild verschicken.

- Teil einen Dig: Die Liste steckt im Link. Wer ihn öffnet, braucht kein Konto und keinen
  Token. Preise, Zustand, Laden und Cover kommen nie mit, und die Seite nennt Discogs als Quelle.
- Teil den besten Fund als Bild, gezeichnet ohne Cover und mit "Data provided by Discogs" im Bild.
- Sleeveside spricht Französisch. Die Gründe zu jedem Fund werden jetzt pro Sprache gebaut, so
  lesen sie sich auf Englisch, Deutsch und Französisch natürlich.
- Deine Pressungsregeln wandern jetzt über deinen eigenen Cloud-Speicher zwischen deinen Geräten.

### Added

* **dig:** share a find list in the link itself, without a hub or prices ([a0f5257](https://github.com/misterhonk/fidelity/commit/a0f52571b221d06920262b458560c6c698a3bf6f)), closes [#249](https://github.com/misterhonk/fidelity/issues/249)
* **dig:** share the top find as a picture without cover art ([57f9725](https://github.com/misterhonk/fidelity/commit/57f97250e39f2d5a386ed16aa0f09d437fc7efb8)), closes [#250](https://github.com/misterhonk/fidelity/issues/250)
* **i18n:** build reason sentences per language and add French ([f341616](https://github.com/misterhonk/fidelity/commit/f341616b329f639c5d326ed50b893226aa04eb6e))
* **sync:** carry pressing rules through the vault ([298ab98](https://github.com/misterhonk/fidelity/commit/298ab983c3757459f61ab5ef74ce6ce4222db79b))


### Fixed

* **dig:** draw the share card before the tap so WebKit lets it share ([ceca8fe](https://github.com/misterhonk/fidelity/commit/ceca8feb011024d7d46dfc6f53ad35e3d9775757))
* **dig:** drop the old share picture when a new link is made ([63339b8](https://github.com/misterhonk/fidelity/commit/63339b8172d033edb622f0320302438b20589413))
* **dig:** refuse an oversized share link before inflating it ([95de39c](https://github.com/misterhonk/fidelity/commit/95de39cffc22214b9cbd724544212235c3763cb1))
* **dig:** share only the evidence a plate reads ([85b1afc](https://github.com/misterhonk/fidelity/commit/85b1afcd7ffd889defff684ea44861e692123b5f))
* **i18n:** carry the share-link strings into the French pack ([886a581](https://github.com/misterhonk/fidelity/commit/886a581ed88aac3411d4c0a2eb5c3de32a9b1b54))
* **sync:** keep a pressing rule set while the vault round runs ([b0db967](https://github.com/misterhonk/fidelity/commit/b0db967edeb47e5fecbaa60872a98e7ae2aeed6f))

## [0.122.0](https://github.com/misterhonk/fidelity/compare/v0.121.0...v0.122.0) (2026-11-02)


<!-- en -->
**New finds come to you.** Today shows what is new in the shops you watch since your last visit,
your wants can say which pressing will do, and a friend's wantlist turns into gift ideas.

- Since your last visit: when you open Sleeveside, the shops you watch are checked for what is
  new, and the finds wait on Today.
- A want can say which pressing will do: first pressing only, or not this one. Digs follow it.
- Gift finder: enter a friend's username and see what from their public wantlist a shop has.
  Nothing of theirs is kept after you leave the page.
- Record fairs: a pick list per stand that works offline. After six hours it keeps the record
  facts, the reason and your max price, but no prices from Discogs.
- Filter finds by size (12", LP, 10", 7"), search and sort the shelf by catalogue number, and
  filter shops by the UK, North America and Japan.
- The basket estimates import duty and VAT into the UK and the US too.
- A shop's page counts how much of its stock was listed more than five years ago. Only you see it.
- Catalogue runs you collect show as badges on the map.

<!-- de -->
**Neue Funde kommen zu dir.** Heute zeigt, was seit deinem letzten Besuch in deinen beobachteten
Läden neu ist, deine Wünsche können sagen, welche Pressung es sein darf, und aus der Wantlist
eines Freundes werden Geschenkideen.

- Seit deinem letzten Besuch: Wenn du Sleeveside öffnest, schauen wir in deinen beobachteten
  Läden nach Neuem, und die Funde warten auf Heute.
- Ein Wunsch kann sagen, welche Pressung es sein darf: nur die Erstpressung oder diese nicht.
  Digs halten sich daran.
- Geschenkefinder: Gib den Namen eines Freundes ein und sieh, was ein Laden von seiner
  öffentlichen Wantlist hat. Sobald du die Seite verlässt, ist nichts davon mehr gespeichert.
- Plattenbörsen: eine Liste pro Stand, die offline funktioniert. Nach sechs Stunden bleiben die
  Fakten zur Platte, der Grund und dein Höchstpreis, aber keine Preise von Discogs.
- Funde nach Größe filtern (12", LP, 10", 7"), das Regal nach Katalognummer suchen und sortieren
  und Läden nach Großbritannien, Nordamerika und Japan filtern.
- Der Korb schätzt Zoll und Einfuhrumsatzsteuer jetzt auch für Großbritannien und die USA.
- Die Seite eines Ladens zählt, wie viel seines Bestands vor mehr als fünf Jahren eingestellt
  wurde. Das siehst nur du.
- Katalogreihen, die du sammelst, erscheinen als Abzeichen auf der Karte.

### Added

* **basket:** estimate import duty and VAT into the UK and the US too ([b43438f](https://github.com/misterhonk/fidelity/commit/b43438fa6f76785d3e0df395eb18e396dea64ee8)), closes [#243](https://github.com/misterhonk/fidelity/issues/243)
* **collection:** search and sort the shelf by catalogue number ([9725f42](https://github.com/misterhonk/fidelity/commit/9725f42d0b34eaab6581a731e3fa511cbf26b026)), closes [#246](https://github.com/misterhonk/fidelity/issues/246)
* **dealers:** count a shop's stock listed more than five years ago ([9ead8d9](https://github.com/misterhonk/fidelity/commit/9ead8d90e6ae8ad57ff28ef7ab0dd1222108121f)), closes [#244](https://github.com/misterhonk/fidelity/issues/244)
* **dealers:** filter shops by the UK, North America and Japan ([4f0a312](https://github.com/misterhonk/fidelity/commit/4f0a312553d52f4fbee39389fb421bb450cbc6c1)), closes [#246](https://github.com/misterhonk/fidelity/issues/246)
* **dealers:** find a gift from a friend's public wantlist ([bbd6e34](https://github.com/misterhonk/fidelity/commit/bbd6e347bf7b3c94ebdd23390bb80596d0a66f27)), closes [#245](https://github.com/misterhonk/fidelity/issues/245)
* **dig:** filter the finds by size, 12" versus LP versus 10" versus 7" ([72d37ee](https://github.com/misterhonk/fidelity/commit/72d37eee71bf4b8a53c7385eba52468372e682e5)), closes [#246](https://github.com/misterhonk/fidelity/issues/246)
* **match:** honour pressing rules in WANTLIST_PRESSING ([7876d73](https://github.com/misterhonk/fidelity/commit/7876d730c57ce1f8cd2842b38348e8bc6c921118))
* **ui:** set a pressing rule from the wanted record's sheet ([a7f3890](https://github.com/misterhonk/fidelity/commit/a7f38909a589ffd4579132bbcf70196e0d664f8d))
* **ui:** show catalogue facts and your max price on stands past six hours ([d590533](https://github.com/misterhonk/fidelity/commit/d590533ab8953bddef07dbcfc6eeee5cd91edc9e)), closes [#241](https://github.com/misterhonk/fidelity/issues/241)
* **ui:** show catalogue runs as badges on the map ([085a3f4](https://github.com/misterhonk/fidelity/commit/085a3f4e64e29c0b336b14462464b7518bac1de7)), closes [#247](https://github.com/misterhonk/fidelity/issues/247)
* **watch:** dig moved shops for what is new and show the finds on Start ([830c393](https://github.com/misterhonk/fidelity/commit/830c393c798c02f9a9e6185cb8b35415458bd255)), closes [#240](https://github.com/misterhonk/fidelity/issues/240)


### Fixed

* **collection:** keep lone numbers in catalogue number search ([28c7363](https://github.com/misterhonk/fidelity/commit/28c73631ca7c64125112b5f1a900fc4b4708b6ae))
* **collection:** show no run badge for a label cut short ([74cdb21](https://github.com/misterhonk/fidelity/commit/74cdb21e6e75d5e33439f3c08e7d1c5cb003bac6))
* **dealers:** count only the gift candidates a friend already owns ([b4ada07](https://github.com/misterhonk/fidelity/commit/b4ada07c44d4702ceb2cf18e01044adf2f113372))
* **dealers:** count stale stock only from a whole, unbroken dig ([2f9cd62](https://github.com/misterhonk/fidelity/commit/2f9cd62a48395a71c732d8a0b5f29d7e3584a379))
* **dealers:** stop reading a friend's lists when the gift page is left ([3096051](https://github.com/misterhonk/fidelity/commit/3096051011d7b8264a6f0bafb2df4523f48ef238))
* **i18n:** call the fair max 'Höchstpreis' like the setting ([91b58c1](https://github.com/misterhonk/fidelity/commit/91b58c1e2e22c1e62c744d202532db34938836f5))
* **i18n:** say 'Nach Großbritannien' in the UK customs notes ([e586721](https://github.com/misterhonk/fidelity/commit/e586721995abee02cf9252a346dab6be7c116aaf))
* **i18n:** say the US carrier may add a fee in German as in English ([ad9b7b4](https://github.com/misterhonk/fidelity/commit/ad9b7b47c90ec4ce7839fd0015cfc5a0e268b844))
* **sync:** carry pressing rules in the backup file ([4075fb4](https://github.com/misterhonk/fidelity/commit/4075fb4ff360eee17763d16656df301066d97a84))
* **ui:** keep the in-store screen loading when the max cannot be read ([732f5cf](https://github.com/misterhonk/fidelity/commit/732f5cf798db74fc9613d5ad443f4fe740e04b00))
* **ui:** name a run below a thousand by the label alone ([fedbe2e](https://github.com/misterhonk/fidelity/commit/fedbe2ef968f819f955e5f22dfdc41ef01ad2322))
* **ui:** say out loud when an excluded pressing is not a release ([04675e2](https://github.com/misterhonk/fidelity/commit/04675e2727463e7f271318dd84b82eab1e2cec81))
* **ui:** say the US duty is not known instead of 'ordinary rules' ([9253982](https://github.com/misterhonk/fidelity/commit/92539821a4f3d8117eb892b66fc605fdc3d400e0))
* **watch:** drop the digests when the shops are checked again ([d7191d2](https://github.com/misterhonk/fidelity/commit/d7191d24a78c2e96bd97440e16581e245a8f9df9))
* **watch:** drop the finds on Start when their dig expires ([f65c4c4](https://github.com/misterhonk/fidelity/commit/f65c4c4e2a8cb46eba72550fc0815af3d7d3fed2))
* **watch:** keep a round from starting while the digest holds the dig slot ([9850a24](https://github.com/misterhonk/fidelity/commit/9850a244bfeb35c188cb5d1b16e62684d38b866d))


### Changed

* **dealers:** ask a friend's shelf only about the gift candidates ([41a684d](https://github.com/misterhonk/fidelity/commit/41a684df28a7dad1a92c0803cdc1242d86eb6bff))

## [0.121.0](https://github.com/misterhonk/fidelity/compare/v0.120.0...v0.121.0) (2026-11-02)


<!-- en -->
**Tidy a whole shelf at once.** Show the shelf as a list and edit it in place, change many records
in one go, and see every change that is still waiting for Discogs.

- The shelf can be a list: pressing, rating, condition, place and folder, each editable right in
  its row. Filters such as Unplaced, Ungraded, Doubles or Condition ≤ VG narrow it, and every
  view is an address you can bookmark.
- Tick records with x, shift-click or a long press, then give them all a place, a rating, a
  grade or a folder. Sleeveside says how long Discogs will take to hear of it, and "Undo all"
  takes it back.
- The new outbox shows what is still on its way, grouped by record, with tries and the last
  answer. If Discogs changed something you changed too, you choose: keep yours or take theirs.
- A record that disappears from Discogs keeps its place for 30 days, in case it comes back.

<!-- de -->
**Räum ein ganzes Regal auf einmal auf.** Zeig das Regal als Liste und bearbeite es direkt, ändere
viele Platten auf einmal und sieh jede Änderung, die noch auf Discogs wartet.

- Das Regal kann eine Liste sein: Pressung, Bewertung, Zustand, Platz und Ordner, jeweils direkt
  in der Zeile bearbeitbar. Filter wie Ohne Platz, Ohne Zustand, Doppelte oder Zustand ≤ VG
  grenzen ein, und jede Ansicht ist eine Adresse, die du dir merken kannst.
- Hak Platten mit x, Umschalt-Klick oder langem Drücken an und gib allen einen Platz, eine
  Bewertung, einen Zustand oder einen Ordner. Sleeveside sagt dir, wie lange Discogs dafür
  braucht, und "Alles rückgängig" nimmt es zurück.
- Der neue Ausgang zeigt, was noch unterwegs ist, nach Platte sortiert, mit Versuchen und der
  letzten Antwort. Hat Discogs etwas geändert, das du auch geändert hast, entscheidest du:
  deins behalten oder das von Discogs nehmen.
- Verschwindet eine Platte bei Discogs, behält sie ihren Platz 30 Tage, falls sie zurückkommt.

### Added

* **collection:** add a shelf row view with inline edit, chips and saved views ([c2c41f0](https://github.com/misterhonk/fidelity/commit/c2c41f07acf045a26ce9a14c5a94c3f1a01f70f1))
* **collection:** add the outbox sheet with keep mine / take Discogs ([06f11cc](https://github.com/misterhonk/fidelity/commit/06f11ccf0526b77bedf98ea3f2efde3405dac08f)), closes [#238](https://github.com/misterhonk/fidelity/issues/238)
* **collection:** bulk edit with a cost estimate and undo all ([7edd4dd](https://github.com/misterhonk/fidelity/commit/7edd4dddc4f7be3c21d0da2a5b87f66b00ea3064))
* **sync:** merge waiting changes three ways and keep gone copies 30 days ([58a2415](https://github.com/misterhonk/fidelity/commit/58a241596526468e0f52136aa82cef5d35573495)), closes [#238](https://github.com/misterhonk/fidelity/issues/238)


### Fixed

* **collection:** keep a ticked box ticked on shift-click ([8a96a92](https://github.com/misterhonk/fidelity/commit/8a96a92d90c4f338bf163b5fced5aaa15a4e62d0))
* **collection:** mark a retrying row in the error colour, not the rating colour ([95f9595](https://github.com/misterhonk/fidelity/commit/95f95959e457ea3e6226042260f86476dd6e1882))
* **collection:** reload the shelf after putting records in a place or taking it back ([57ea101](https://github.com/misterhonk/fidelity/commit/57ea101230c01af3dcb0ca955ed83121fb8d6035))
* **collection:** reload the shelf when the record sheet closes ([92c5085](https://github.com/misterhonk/fidelity/commit/92c50854325169dd4b1fcb241a25d9f2c76bc063))
* **collection:** skip the bulk line when nothing changed ([de6c103](https://github.com/misterhonk/fidelity/commit/de6c103323d60ec840d89ce72261f896a46fcd33))
* **i18n:** say once that the hub and the catalogue are optional ([a2bf15d](https://github.com/misterhonk/fidelity/commit/a2bf15d376744406a440587327bad2147b0d7c50))
* **i18n:** say one record leaves and stays in the bulk lines ([732ae66](https://github.com/misterhonk/fidelity/commit/732ae66a4880fc7a3ecee2a43d66038ae0181d07))
* **sync:** send a kept folder move from the folder Discogs holds ([249ae2a](https://github.com/misterhonk/fidelity/commit/249ae2a0a3dfb4d6b7f620a79e77ea371af13a10))
* **sync:** send waiting changes even when the library read fails ([9e5bead](https://github.com/misterhonk/fidelity/commit/9e5bead285fce4bcae8b63f78a6d87d92791cfde))
* **sync:** take Discogs' row under the values still waiting ([93691bf](https://github.com/misterhonk/fidelity/commit/93691bf815b6cc4ad42b583676e93dc91e7e742b))

## [0.120.0](https://github.com/misterhonk/fidelity/compare/v0.119.0...v0.120.0) (2026-11-02)


<!-- en -->
**You can now add a record to your shelf in two to four taps.** Scan the barcode or type the
catalogue number, pick the pressing, say what shape it is in and where it goes, done.

- Add a record from the shelf's "+", from Search, with the key a, or straight from a result in
  a shop. Copies you already own come first, and a second copy gets a gentle warning.
- Open a record and you see your copy first: rating, place, what you paid and since when. With
  two copies or more, switch between them.
- Each record says whether it is in step with Discogs or still waiting. A copy that has not
  landed yet keeps trying by itself, and you can undo it.
- What you paid is only what you type in. Sleeveside never takes it from an order.

<!-- de -->
**Du kannst jetzt eine Platte mit zwei bis vier Tipps ins Regal stellen.** Barcode scannen oder
Katalognummer tippen, Pressung wählen, Zustand und Platz sagen, fertig.

- Hinzufügen geht über das "+" im Regal, über die Suche, mit der Taste a oder direkt aus einem
  Treffer im Laden. Pressungen, die du schon hast, stehen oben, und bei einem zweiten Exemplar
  gibt es einen kurzen Hinweis.
- Öffnest du eine Platte, siehst du zuerst dein Exemplar: Bewertung, Platz, was du bezahlt hast
  und seit wann. Bei zwei oder mehr Exemplaren schaltest du zwischen ihnen um.
- Jede Platte sagt dir, ob sie mit Discogs übereinstimmt oder noch wartet. Ein Exemplar, das
  noch nicht angekommen ist, versucht es von selbst weiter, und du kannst es rückgängig machen.
- Was du bezahlt hast, ist nur das, was du selbst eintippst. Sleeveside nimmt es nie aus einer
  Bestellung.

### Added

* **collection:** add a record in two to four taps ([8f3f555](https://github.com/misterhonk/fidelity/commit/8f3f555ada5fe2f5151ad893c67fcd5e079ceb6d)), closes [#233](https://github.com/misterhonk/fidelity/issues/233)
* **collection:** give every pending copy its own key and folder ([fa50194](https://github.com/misterhonk/fidelity/commit/fa501940e23a06d0295a1282083802fb28e6c6f9))
* **collection:** open the record sheet on your copy first ([ede82c1](https://github.com/misterhonk/fidelity/commit/ede82c1e808a7cfb01ecdba16ac7c1cf1d44cc21)), closes [#234](https://github.com/misterhonk/fidelity/issues/234)


### Fixed

* **collection:** count only collection jobs as waiting on a copy ([5f25d1f](https://github.com/misterhonk/fidelity/commit/5f25d1f70f73d15ab9709dda12163b83823a38b5))
* **collection:** file a settled legacy copy in the folder it was sent to, not folder 0 ([e5c34cb](https://github.com/misterhonk/fidelity/commit/e5c34cbf35848675f8a9b15ef896659080a49564))
* **collection:** ignore a second tap on 'Add to shelf' while the add runs ([8f0332f](https://github.com/misterhonk/fidelity/commit/8f0332f771bbcd0043a5a157ba9ed069989e9034))
* **collection:** mark the 'not a price' line with the alert icon ([72d540e](https://github.com/misterhonk/fidelity/commit/72d540e92050f95a660dcd90417e2a1f40025424))
* **collection:** never hand two pending copies the same provisional key ([1ea5dfe](https://github.com/misterhonk/fidelity/commit/1ea5dfebf9c236d19e174a4c1545e238588b4403))
* **collection:** open add mode only when signed in ([04148be](https://github.com/misterhonk/fidelity/commit/04148bee8cb729e48ce3971f3b8e824b4b54e6be))
* **collection:** place an add under the entry it landed as ([8e34ce8](https://github.com/misterhonk/fidelity/commit/8e34ce81f39866f23004a81705227e0aff0bc209))
* **collection:** read each queued add afresh, so two copies landing in one round both stay ([b737b0c](https://github.com/misterhonk/fidelity/commit/b737b0c95ed9dade0e4f049316b33823d51c359b))
* **collection:** show an add that is still retrying as waiting, with its undo ([68dda47](https://github.com/misterhonk/fidelity/commit/68dda477699c5154fc79dc65dbb5a5434e1a34bc))
* **i18n:** say 'we keep trying' for a copy still waiting for Discogs ([cb3f4fa](https://github.com/misterhonk/fidelity/commit/cb3f4fa716512089b87ba708cf527e679d376dd5))
* **i18n:** say 'we' while add mode looks up a code ([121bb24](https://github.com/misterhonk/fidelity/commit/121bb2498d57c2ceafb9a5b79dfa54266983bae4))
* **sync:** check paid and arrival on a placement row from a backup or vault ([6445a6e](https://github.com/misterhonk/fidelity/commit/6445a6ee66d63839a5a9b3975ea59841cb6561ab))

## [0.119.0](https://github.com/misterhonk/fidelity/compare/v0.118.0...v0.119.0) (2026-11-02)


<!-- en -->
**Sleeveside has four rooms now: Today, Shops, Collection and Basket, plus Search.** The start
page shows your records first, and on a big screen the details open beside the list.

- The bar at the bottom is shorter: Today, Shops, Collection, Basket and Search. Settings live
  behind your name. Old bookmarks still work.
- A shop has one page for its finds, its profile and your visits.
- Collection has Shelf, Wantlist, Places and Insights in one row; "On watch" is a filter there.
- Today puts the covers on the first screen: one status line, a small update chip and a short
  next step. Paste a Discogs shop link into Search to open that shop.
- Settings fit on five pages and an advanced one.
- On a desk, the details open next to the list instead of covering it.
- Many small fixes: one undo in the basket, the in-store bar no longer covers the last row,
  and screen-reader messages stay audible while a sheet is open.

<!-- de -->
**Sleeveside hat jetzt vier Räume: Heute, Läden, Sammlung und Korb, dazu die Suche.** Die
Startseite zeigt zuerst deine Platten, und auf einem großen Bildschirm öffnen sich Details
neben der Liste.

- Die Leiste unten ist kürzer: Heute, Läden, Sammlung, Korb und Suche. Die Einstellungen
  findest du hinter deinem Namen. Alte Lesezeichen funktionieren weiter.
- Ein Laden hat eine Seite für seine Funde, sein Profil und deine Besuche.
- Die Sammlung hat Regal, Wunschliste, Orte und Einblicke in einer Reihe. "Im Blick" ist dort
  ein Filter.
- Heute zeigt die Cover gleich auf dem ersten Bildschirm: eine Statuszeile, ein kleiner
  Update-Hinweis und ein kurzer nächster Schritt. Füg einen Discogs-Ladenlink in die Suche ein,
  dann öffnet sich der Laden.
- Die Einstellungen passen auf fünf Seiten und eine für Fortgeschrittene.
- Am Schreibtisch öffnen sich Details neben der Liste, statt sie zu verdecken.
- Viele kleine Fixes: ein Rückgängig im Korb, die Leiste im Laden verdeckt nicht mehr die
  letzte Zeile, und Ansagen für Screenreader bleiben hörbar, solange ein Blatt offen ist.

### Added

* **ui:** dock the detail sheet beside its list on a desk ([f13685d](https://github.com/misterhonk/fidelity/commit/f13685de9595c28a48bcf5230b6dd3a249dc124b)), closes [#230](https://github.com/misterhonk/fidelity/issues/230)
* **ui:** fold the settings into five pages and an advanced one ([6d6b07a](https://github.com/misterhonk/fidelity/commit/6d6b07aff5e5d1239d45196514f430d1acbf9005))
* **ui:** navigate by Today, Shops, Collection, Basket and Search ([6627f21](https://github.com/misterhonk/fidelity/commit/6627f217523e1acc81a9c627ec0c99493299cf03)), closes [#228](https://github.com/misterhonk/fidelity/issues/228)
* **ui:** put records before sentences on the start page ([b2f16a9](https://github.com/misterhonk/fidelity/commit/b2f16a9ff874386475a287d8640a0579c265a3a1)), closes [#314](https://github.com/misterhonk/fidelity/issues/314)


### Fixed

* **basket:** keep one undo, say postage tiers, sticky under the nav ([1d98b63](https://github.com/misterhonk/fidelity/commit/1d98b6349be96fd276f3bb3fc9937887fad76fdf)), closes [#313](https://github.com/misterhonk/fidelity/issues/313)
* **collection:** name a single dropped want, and undo it with FidButton ([ef14710](https://github.com/misterhonk/fidelity/commit/ef14710294800a0a563575e2ffaa39648ffb9d42)), closes [#313](https://github.com/misterhonk/fidelity/issues/313)
* **dig:** follow the segment with j and ?dealer=, and count only a synced collection ([3ff37eb](https://github.com/misterhonk/fidelity/commit/3ff37ebd28c1ea3e073738e9fb280b0896834f92)), closes [#313](https://github.com/misterhonk/fidelity/issues/313)
* **ui:** build the shared link from the app root, not from /shop ([02f309c](https://github.com/misterhonk/fidelity/commit/02f309c23aeaec79cf661589d9b0b294e2b0fd75))
* **ui:** keep the offline status mounted so a sheet cannot bury it ([fbfbc5f](https://github.com/misterhonk/fidelity/commit/fbfbc5f22d9325c1298031c9ffcb13e410d2f8ef))
* **ui:** leave a live region whole when a sheet silences the page ([088c98b](https://github.com/misterhonk/fidelity/commit/088c98be36844f10f20aba8fca8e4736cbd055b4))
* **ui:** leave sync out of the account status while no vault is set up ([dcc6d41](https://github.com/misterhonk/fidelity/commit/dcc6d41f44e0761f12e7c504e1dc0cd8391bc4ad))
* **ui:** measure the in-store spacer, keep live regions under a sheet, one stagger ([f6d76d8](https://github.com/misterhonk/fidelity/commit/f6d76d82715ba06dd18654d38667d408063b8e02)), closes [#313](https://github.com/misterhonk/fidelity/issues/313)
* **ui:** offer a pasted shop address in the palette instead of following it ([91e88e1](https://github.com/misterhonk/fidelity/commit/91e88e1f0f16b5c086da2c97c6b2599f8abe5422))
* **ui:** open a pasted shop on /shop, and count only visible lines above the fold ([e275384](https://github.com/misterhonk/fidelity/commit/e275384f72875112d498a7c0a66d795ac1c4d0a4))
* **ui:** point the empty review at the sync card on the account page ([42ec793](https://github.com/misterhonk/fidelity/commit/42ec79383540ef734e6817546f0c611b19f02aa4))

## [0.118.0](https://github.com/misterhonk/fidelity/compare/v0.117.0...v0.118.0) (2026-11-02)


<!-- en -->
**Sleeveside looks calmer and reads the shop first.** A dig opens on its finds, the score is a
price sticker with its word on it, and every screen has one clear main button.

- The dig page leads with the shop's finds and its four best; the shop profile and your visits
  are one tap away.
- The basket reads like a receipt: lines, postage, total, and one button to put it all in at
  Discogs. The tiers and the paste box wait under Tools.
- In a shop: one field at the bottom for barcode, catalogue number or title, a big scan button
  in reach of your thumb, and a dark screen.
- On an iPhone, Sleeveside now reads barcodes with the camera. The reader loads once, the first
  time you tap Scan, and works offline after that.
- Every destructive tap has an undo, every button is big enough for a thumb, and Back closes any
  sheet.
- Moving between screens has a short, quiet animation. With reduced motion it is off.

<!-- de -->
**Sleeveside ist ruhiger und zeigt den Laden zuerst.** Ein Dig öffnet mit seinen Funden, der
Score ist ein Preisschild mit seinem Wort, und jeder Bildschirm hat einen klaren Hauptknopf.

- Die Dig-Seite zeigt zuerst die Funde des Ladens und seine besten vier. Ladenprofil und deine
  Besuche sind einen Tipp entfernt.
- Der Korb liest sich wie eine Quittung: Posten, Porto, Summe und ein Knopf, der alles bei
  Discogs einlegt. Staffeln und Einfügen warten unter Werkzeuge.
- Im Laden: ein Feld unten für Barcode, Katalognummer oder Titel, ein großer Scan-Knopf in
  Daumennähe und ein dunkler Bildschirm.
- Auf dem iPhone liest Sleeveside jetzt Barcodes mit der Kamera. Der Leser lädt einmal, beim
  ersten Tipp auf Scannen, und läuft danach auch offline.
- Jeder Tipp, der etwas löscht, lässt sich rückgängig machen. Jeder Knopf ist groß genug für den
  Daumen, und Zurück schließt jedes Blatt.
- Zwischen den Bildschirmen gibt es eine kurze, ruhige Bewegung. Mit reduzierter Bewegung ist
  sie aus.

### Added

* **basket:** read each shop's basket as a receipt with one primary action ([aa07202](https://github.com/misterhonk/fidelity/commit/aa07202c0aa587ff67e10c9749eaab4828f79682)), closes [#224](https://github.com/misterhonk/fidelity/issues/224)
* **dig:** open the dig page on its finds, with the tools a segment away ([ac5b458](https://github.com/misterhonk/fidelity/commit/ac5b4584d81e46e7858f758f622478335a626449)), closes [#223](https://github.com/misterhonk/fidelity/issues/223)
* **ui:** motion pass with platform CSS ([17d68b0](https://github.com/misterhonk/fidelity/commit/17d68b0eb51637388128242727168a24eb32887b)), closes [#226](https://github.com/misterhonk/fidelity/issues/226)
* **ui:** one FidButton with four tiers, and an undo after every destructive tap ([08cba1e](https://github.com/misterhonk/fidelity/commit/08cba1e3e1625597c6de151407c837c5d2d9ea36))
* **ui:** one smart field at the bottom of the in-store screen ([be54a7c](https://github.com/misterhonk/fidelity/commit/be54a7c35db3d64eaacdf27fbcb09a79e05cf5b2)), closes [#225](https://github.com/misterhonk/fidelity/issues/225)
* **ui:** read barcodes in Safari with a lazily loaded zxing-wasm reader ([9cb5a72](https://github.com/misterhonk/fidelity/commit/9cb5a7242329af51e1b12e6251b0fac310b25dd3))
* **ui:** show the score as a price sticker with its band word ([d50875e](https://github.com/misterhonk/fidelity/commit/d50875eddc0981edcb31c0282602b0823ae3d90d)), closes [#222](https://github.com/misterhonk/fidelity/issues/222)
* **ui:** skip link, Back closes every sheet, page behind a sheet inert ([0662ba7](https://github.com/misterhonk/fidelity/commit/0662ba7c147e3b2e64f6a21a87e2b2be436c4e83)), closes [#227](https://github.com/misterhonk/fidelity/issues/227)


### Fixed

* **basket:** drop the undo line on clear, on a toggle and when the page is left ([e53c83f](https://github.com/misterhonk/fidelity/commit/e53c83f5417d9d4a47a76573d741890f5a9f60a9))
* **basket:** keep the undo when a restore fails, and show remove and undo errors ([9a18307](https://github.com/misterhonk/fidelity/commit/9a183071c8d49789ba774e512870747ffc316f7f))
* **basket:** make the basket's outlined buttons secondary FidButtons ([0ad2c2d](https://github.com/misterhonk/fidelity/commit/0ad2c2dcb7df6387b186dd7ff434c61a0ac1d43d))
* **basket:** open the tools fold when the postage is unknown ([9ff2e49](https://github.com/misterhonk/fidelity/commit/9ff2e497d3539210078756f51c1777c6f58711f4))
* **basket:** put the total and its button ahead of the lines on a phone ([0ba23d0](https://github.com/misterhonk/fidelity/commit/0ba23d06cc16fb47ff33d7f98c1abc7dd918be25))
* **deploy:** serve the barcode reader's .wasm as application/wasm on Apache ([d7fb36d](https://github.com/misterhonk/fidelity/commit/d7fb36da305fb4108ede66d11808d83c852be2d7)), closes [#304](https://github.com/misterhonk/fidelity/issues/304)
* **dig:** show the small-collection hint on a dig with no finds too ([fa86f72](https://github.com/misterhonk/fidelity/commit/fa86f7213397c5d36110a15bbd35fd5b505b6aa4))
* **i18n:** split the small-collection hint into sentences ([105a973](https://github.com/misterhonk/fidelity/commit/105a973f4694480a76715441aba1d835ac78ab03))
* **ui:** dark status bar over the dark in-store screen ([9f55332](https://github.com/misterhonk/fidelity/commit/9f55332b2d0b3a8b05570950abc46f6a3d20cfc5))
* **ui:** drop a ?place= naming a compartment that is gone ([f4f4800](https://github.com/misterhonk/fidelity/commit/f4f4800d627865859c0a9661aecbb73fadfce8d1))
* **ui:** drop a ?want= the wantlist cannot show, so the next tap pushes ([cc00085](https://github.com/misterhonk/fidelity/commit/cc00085cbebd2542812341af37f090896beaa9fa))
* **ui:** float back-to-the-top above the in-store field ([3f57680](https://github.com/misterhonk/fidelity/commit/3f576802dd29ae547eb0dfa65e107e94fd692d8d))
* **ui:** give text actions, origin chips and want stars 44 px under a thumb ([5dc159d](https://github.com/misterhonk/fidelity/commit/5dc159d222f997d682e480ce801c30722810f8e8))
* **ui:** give up on a barcode worker that stops answering ([605c388](https://github.com/misterhonk/fidelity/commit/605c3881228b55ec3ff2944fc5c919e6f8d84150))
* **ui:** keep a code queued while the queue drains ([9172733](https://github.com/misterhonk/fidelity/commit/9172733d625f63b80574a393172429726a39651a))
* **ui:** let screen readers hear the score sticker ([7621a6f](https://github.com/misterhonk/fidelity/commit/7621a6fc9d16cd566509fca5ab2022620bc75ade))
* **ui:** let the cover grow into the sheet once the sheet has one ([65b524a](https://github.com/misterhonk/fidelity/commit/65b524a46e9fa157682298948c4133c5b0297b93))
* **ui:** make the in-store screen actually dark on a light OS ([481f4d7](https://github.com/misterhonk/fidelity/commit/481f4d7029c33241e3c49371c372fc0080716407))
* **ui:** never let a view transition hold the first paint ([db5499c](https://github.com/misterhonk/fidelity/commit/db5499c9b3363b1a1c876a912818a863f9717192))
* **ui:** no 'nothing anywhere' for a catalogue number not yet looked up ([efbf3db](https://github.com/misterhonk/fidelity/commit/efbf3db0c68083cfe9c422afe022da645d349041))
* **ui:** set aside a queued lookup that fails with signal ([14b24f1](https://github.com/misterhonk/fidelity/commit/14b24f1b89817aec6b6a68b8a06bf7a546ac80fb))
* **ui:** terminate a barcode worker that reports an error ([89fba67](https://github.com/misterhonk/fidelity/commit/89fba670e46fe8a2ede35913fe594b73b203941e))


### Changed

* **ui:** decode barcodes in a worker of their own, off the main thread ([3a1d691](https://github.com/misterhonk/fidelity/commit/3a1d691c7ca3ca0fd9a65ece418d3db0eb766fa3)), closes [#304](https://github.com/misterhonk/fidelity/issues/304)
* **ui:** drop the unused inList flag from useLeads ([7dbb7d2](https://github.com/misterhonk/fidelity/commit/7dbb7d2323aa2056f3500e2404db479b43a7e985))

## [0.117.0](https://github.com/misterhonk/fidelity/compare/v0.116.0...v0.117.0) (2026-11-01)


<!-- en -->
**The first find comes faster, and you can find any record again.** Setting up is three steps that
end in your first dig; looking up your artists and credits now happens afterwards, in the
background. And the app got lighter on the way.

- The search (⌘K, or the field on Start) finds records on your shelf, on your wantlist and in your
  last dig, by artist, title, label or catalogue number.
- Every long job, a dig, a sync or the artist lookup, can be stopped, and a running dig shows on
  every screen.
- Finds without a cover show their record label instead of a grey square.
- Colours mean one thing each: rarity reads as good news, stars and priority share one colour.
- Paste a Discogs shop or listing link on Start to open that shop. On an iPhone, Sleeveside
  explains how to install it and how to read a barcode with Scan Text; on Android you can share a
  Discogs link straight into it.
- The first screen loads about 19 kB less, because the background worker no longer comes along
  before it is needed.

<!-- de -->
**Der erste Fund kommt schneller, und jede Platte findest du wieder.** Die Einrichtung hat jetzt
drei Schritte und endet im ersten Dig. Künstler und Credits schlägt Sleeveside danach im
Hintergrund nach. Und die App ist unterwegs leichter geworden.

- Die Suche (⌘K oder das Feld auf Start) findet Platten im Regal, auf der Wunschliste und im
  letzten Dig, nach Künstler, Titel, Label oder Katalognummer.
- Jede lange Arbeit lässt sich stoppen, ob Dig, Abgleich oder Künstlersuche. Ein laufender Dig ist
  auf jedem Bildschirm zu sehen.
- Funde ohne Cover zeigen ihr Plattenetikett statt eines grauen Quadrats.
- Jede Farbe heißt eine Sache: Seltenheit sieht nach guter Nachricht aus, Sterne und Priorität
  teilen sich eine Farbe.
- Ein Discogs-Laden- oder Angebotslink auf Start öffnet den Laden. Auf dem iPhone erklärt
  Sleeveside, wie du es installierst und Barcodes mit „Text scannen“ liest. Auf Android kannst du
  Discogs-Links direkt an Sleeveside teilen.
- Der erste Bildschirm lädt etwa 19 kB weniger, weil der Hintergrund-Worker erst kommt, wenn er
  gebraucht wird.

### Added

* **dig:** search records from the command palette in the worker ([a61ac40](https://github.com/misterhonk/fidelity/commit/a61ac40fb1a10815a43942db6472b7bbedccb021)), closes [#215](https://github.com/misterhonk/fidelity/issues/215)
* **dig:** stop any long job and show a running dig everywhere ([d6d8514](https://github.com/misterhonk/fidelity/commit/d6d8514dc6ca19f4cb62eb00f5541ee857be253d)), closes [#216](https://github.com/misterhonk/fidelity/issues/216)
* **pwa:** add an in-shop shortcut and an Android share target ([ba685de](https://github.com/misterhonk/fidelity/commit/ba685de21743ac43e12f21b01db0449265e34c09)), closes [#218](https://github.com/misterhonk/fidelity/issues/218)
* **ui:** open a shop from a pasted Discogs link on Start, explain the iPhone install and Live Text ([a0a4cde](https://github.com/misterhonk/fidelity/commit/a0a4cde1f711f44dfb839f8f52df775b11af5cab))
* **ui:** set up in three steps that end in the first dig ([6d75794](https://github.com/misterhonk/fidelity/commit/6d757947af846b0f701723c31307efb4e86ed739)), closes [#214](https://github.com/misterhonk/fidelity/issues/214)
* **ui:** show a label sleeve for finds without a cover ([866ade1](https://github.com/misterhonk/fidelity/commit/866ade1b47929e9558446d562ec7a51502a02b6d)), closes [#220](https://github.com/misterhonk/fidelity/issues/220)


### Fixed

* **dig:** harvest credits fifty at a time after a dig ([57cfb4e](https://github.com/misterhonk/fidelity/commit/57cfb4e9bcdceecc75418e984d97982be0490497))
* **dig:** stop announcing the horizon lane counter on every page ([8cc501f](https://github.com/misterhonk/fidelity/commit/8cc501fe781f9b1ae408e77cef729dedc57e7a3c))
* **discogs:** set zod's jitless flag in the worker's first import ([0b4701d](https://github.com/misterhonk/fidelity/commit/0b4701d415a57a55b8b39492ee5d70079e7de7d4))
* **horizon:** run one credit harvest at a time ([4436d2e](https://github.com/misterhonk/fidelity/commit/4436d2e07aa511c59cbd02b9e53122f249a0e021))
* **i18n:** say that a dig during the background build runs slower ([6537f32](https://github.com/misterhonk/fidelity/commit/6537f329462adc13c34fd1da5725ae805587ccba))
* **ui:** announce the first library sync at milestones and let it stop ([a3a15a9](https://github.com/misterhonk/fidelity/commit/a3a15a9a486cf8854ed1149d7d41ab393f57f9b3))
* **ui:** draw distribution bars in cardboard with one shellac highlight ([f03c9d5](https://github.com/misterhonk/fidelity/commit/f03c9d5552d8b5a6e9ee76ad235eccc6dcc2ccf3))
* **ui:** drop stale records on every palette keystroke ([d3a0acc](https://github.com/misterhonk/fidelity/commit/d3a0acc178dd51b24ca05722c05761433756f603))
* **ui:** give scarcity a colour that reads as good news ([e6428bb](https://github.com/misterhonk/fidelity/commit/e6428bb86399e563067fef0a1c9e60e5720a80f2)), closes [#219](https://github.com/misterhonk/fidelity/issues/219)
* **ui:** give stars and priority one importance colour ([4cd138b](https://github.com/misterhonk/fidelity/commit/4cd138bb4d4f29969d4622e7cfcdfe1358cef466))
* **ui:** hold the palette's empty state until the records are back ([0d638da](https://github.com/misterhonk/fidelity/commit/0d638dad5c72f9f496ad0d2f61e7fdd0358d8efe))
* **ui:** label the setup's way back when it leads back ([773f5ec](https://github.com/misterhonk/fidelity/commit/773f5ec98a340f0908551e1e04a476eb9166d4a5))
* **ui:** list no records when the palette search fails ([198e7a6](https://github.com/misterhonk/fidelity/commit/198e7a6d7f8c1b15351ce225941fc8a44227a33f))
* **ui:** put the label sleeve on every cover, not only the finds ([48d2f0f](https://github.com/misterhonk/fidelity/commit/48d2f0f4914ec4bb71508b89401c020acd444c4c)), closes [#220](https://github.com/misterhonk/fidelity/issues/220)
* **ui:** show high-severity pressing warnings in the error role ([2de6bee](https://github.com/misterhonk/fidelity/commit/2de6bee2c4252220c02761dc19307742fd0c11c0))


### Changed

* **basket:** load the basket and hub handler groups on first use ([553b332](https://github.com/misterhonk/fidelity/commit/553b332d7e32c72f0275fcb2e5b72f62993dc019)), closes [#299](https://github.com/misterhonk/fidelity/issues/299)
* **discogs:** set zod's jitless flag without importing zod in the worker entry ([0e2b69c](https://github.com/misterhonk/fidelity/commit/0e2b69c291ecd351f43203d97645d9979118ef91)), closes [#299](https://github.com/misterhonk/fidelity/issues/299)
* **pwa:** lower the worker budget to 22 kB and refuse a preloaded worker ([fce81d2](https://github.com/misterhonk/fidelity/commit/fce81d28c0ac442481c038280ce3ef02d3b66077)), closes [#299](https://github.com/misterhonk/fidelity/issues/299)
* **pwa:** stop preloading the worker from index.html ([66c7dc8](https://github.com/misterhonk/fidelity/commit/66c7dc89fa1edffb4c540036a5630fa9fa68e207)), closes [#299](https://github.com/misterhonk/fidelity/issues/299)

## [0.116.0](https://github.com/misterhonk/fidelity/compare/v0.115.0...v0.116.0) (2026-11-01)


<!-- en -->
**Sleeveside has its own address now: sleeveside.martinmelcher.de.** Nothing else lives there, so
no other site can reach the data on your device. Under the hood, this release closes the doors the
security review found:

- The audio preview plays without loading any script from Google into the app.
- The app only talks to the places it needs, and every link, backup and vault file is checked
  before it is read.
- Signing out also clears covers, the push sign-up and the cloud sign-ins.
- The demo reads the part of a shop where the promised artist is, and never ends empty.
- Setting up the key explains what it is, has a paste button and tells you how to revoke it.
- When the disk is full, Sleeveside clears covers first instead of losing your data.

<!-- de -->
**Sleeveside hat jetzt eine eigene Adresse: sleeveside.martinmelcher.de.** Dort wohnt sonst
nichts, also kommt keine andere Seite an die Daten auf deinem Gerät. Unter der Haube schließt diese
Version die Türen, die die Sicherheitsprüfung gefunden hat:

- Die Hörprobe spielt, ohne ein Skript von Google in die App zu laden.
- Die App spricht nur mit den Stellen, die sie braucht. Links, Backups und Tresor-Dateien werden
  geprüft, bevor sie gelesen werden.
- Abmelden räumt jetzt auch Cover, die Push-Anmeldung und die Cloud-Anmeldungen weg.
- Die Demo liest den Teil eines Ladens, in dem der versprochene Künstler steht, und endet nie leer.
- Beim Schlüssel steht jetzt, was er ist, es gibt einen Einfügen-Knopf, und du siehst, wie du ihn
  widerrufst.
- Ist der Speicher voll, räumt Sleeveside zuerst Cover weg, statt Daten zu verlieren.

### Added

* **auth:** token step that explains itself ([e90cd73](https://github.com/misterhonk/fidelity/commit/e90cd737defd91365425ed138b3377ac5ca4b743))
* **deploy:** attest build provenance for images and the release zip ([d3955e0](https://github.com/misterhonk/fidelity/commit/d3955e0423754ab9d3594e8a572edc86c74dcdb6)), closes [#209](https://github.com/misterhonk/fidelity/issues/209)
* **deploy:** refuse a base path other than '/' ([8cbff46](https://github.com/misterhonk/fidelity/commit/8cbff46a6b38e3a5ca2b34fa4bd0b43b696197a7))
* **deps:** add Renovate with a seven-day release age, pin base images by digest ([bb3f571](https://github.com/misterhonk/fidelity/commit/bb3f571e6d31c2d151954267f0b65b662e0825cf)), closes [#209](https://github.com/misterhonk/fidelity/issues/209)
* **ui:** show the storage estimate under Settings, Your data ([ad39db7](https://github.com/misterhonk/fidelity/commit/ad39db737030638b219588c7eb240300b23c2104))


### Fixed

* **auth:** clear hub, cloud and cover traces on sign-out and redact every secret ([eb1e0f5](https://github.com/misterhonk/fidelity/commit/eb1e0f5655ffbed2f610e59fd797c42ce73b7e55))
* **auth:** drop the failed-paste line once the key is typed ([93b76b8](https://github.com/misterhonk/fidelity/commit/93b76b802966a4864a8e108a807b6e4e2c27527c))
* **auth:** sign out even when a cleanup chunk fails to load ([8ee681c](https://github.com/misterhonk/fidelity/commit/8ee681c491a701611b526fcb7333a24c8a6b708a))
* **auth:** treat an empty clipboard as a failed paste ([a01fa58](https://github.com/misterhonk/fidelity/commit/a01fa58817cc6f2a3e24f5c6921ac689a25f4ae3))
* **auth:** validate the Dropbox renewal before revoking with it ([0ea76a8](https://github.com/misterhonk/fidelity/commit/0ea76a8423808721842823fa5170749bcef06eee))
* **db:** drop the cover cache and retry once when a write hits the quota ([afdcd50](https://github.com/misterhonk/fidelity/commit/afdcd503cad4329106c52d3b1573c74e580ed1d5))
* **demo:** count the pages read against the shop's size, not a page number ([12657d9](https://github.com/misterhonk/fidelity/commit/12657d961aa0a884ce7f746b850a24dfcbca0c4c))
* **demo:** read the shop around the clue artist, and never end empty ([cab948c](https://github.com/misterhonk/fidelity/commit/cab948cc800d176416513f0ba71eca3abf38bec9))
* **demo:** show a refused first page as an error, not an empty shop ([e9a9763](https://github.com/misterhonk/fidelity/commit/e9a9763d3b99c0411fa3e855c1a088538a5ed422))
* **deploy:** count failures by cf-connecting-ip on the homelab hub ([38afb0d](https://github.com/misterhonk/fidelity/commit/38afb0d792bdc5e52bb5c41e83e097bd47cc08a3))
* **deploy:** make every e2e spec import the CSP fixture ([4974576](https://github.com/misterhonk/fidelity/commit/4974576e1d4de88d65fe121603d3320ad158bfa9))
* **deploy:** narrow connect-src to an allowlist ([1f81d98](https://github.com/misterhonk/fidelity/commit/1f81d98f7083e121bb5eb130d5a8370a7f9770e7)), closes [#204](https://github.com/misterhonk/fidelity/issues/204)
* **deploy:** trust a pinned known_hosts secret instead of ssh-keyscan ([0fb09b1](https://github.com/misterhonk/fidelity/commit/0fb09b19ea3abed2f40648b9d1eda7f1b6da3568)), closes [#209](https://github.com/misterhonk/fidelity/issues/209)
* **deploy:** wait for both copies of a provoked CSP violation ([b947d51](https://github.com/misterhonk/fidelity/commit/b947d51774b00da1d57fa6baa67173dfe6bd1c3c))
* **deps:** gate CI on production advisories, move build tooling to devDependencies ([1c19a3d](https://github.com/misterhonk/fidelity/commit/1c19a3d8a1b615af035bc778dc2ddeb03166dcd7)), closes [#209](https://github.com/misterhonk/fidelity/issues/209)
* **deps:** list the client runtime Nuxt and Nuxt UI ship as dependencies ([399349b](https://github.com/misterhonk/fidelity/commit/399349bf96c886ec9feeba362a16c00fe142250e))
* **hub:** count only wrong secrets, not a stale access key ([ef034a4](https://github.com/misterhonk/fidelity/commit/ef034a45b9b16b61c2d8746138248c96e8b12313))
* **hub:** probe localhost only when the app runs on localhost ([dd21409](https://github.com/misterhonk/fidelity/commit/dd21409b405ea989114f67280bf35a227b97c3a0))
* **hub:** refuse short secrets, slow wrong guesses, drop the cover pool ([05cadfa](https://github.com/misterhonk/fidelity/commit/05cadfa268581000aa3df65e8669127adaf74f88))
* **hub:** stop asking the hub for covers, knock at the push key route ([4e65ffd](https://github.com/misterhonk/fidelity/commit/4e65ffd37899d5ba983b40d79e90931e5c55e4c2))
* **pwa:** drive the YouTube frame by postMessage, no Google script in the origin ([a4038f6](https://github.com/misterhonk/fidelity/commit/a4038f6992daf72aa7928b43fa7cf696a6200ab5)), closes [#203](https://github.com/misterhonk/fidelity/issues/203)
* **pwa:** let /.well-known/ past the navigation fallback ([a990da2](https://github.com/misterhonk/fidelity/commit/a990da27547d740d702ee211e78bd4dfee9fe1c4))
* **pwa:** stop zod probing for eval under the CSP ([a7e6fd7](https://github.com/misterhonk/fidelity/commit/a7e6fd7ef470b52421f0f5338a74b31c9e360f45))
* **pwa:** tear the YouTube frame down when it stays silent ([ddaca1a](https://github.com/misterhonk/fidelity/commit/ddaca1ad937ac9b8fb3753aa9e7dfdf0d2c33316))
* **sync:** carry only allowlisted preferences through the vault ([dbd6737](https://github.com/misterhonk/fidelity/commit/dbd6737fcfb066561368fda25d9c630894033de9))
* **sync:** check a shared list's version before its shape ([b994024](https://github.com/misterhonk/fidelity/commit/b994024a481523f2b0c4334055a1f92c3fe27cea))
* **sync:** filter preferences inside the merge, not only on write ([e7c7098](https://github.com/misterhonk/fidelity/commit/e7c7098ddad8066fb165480df82814a91467d79c))
* **sync:** parse shared links, vault blocks and backups instead of casting ([cb1c3d4](https://github.com/misterhonk/fidelity/commit/cb1c3d4cc395ba62c9f34502fc867bda66e3ed23)), closes [#207](https://github.com/misterhonk/fidelity/issues/207)
* **ui:** say how much of the storage estimate is data, not covers ([dca985e](https://github.com/misterhonk/fidelity/commit/dca985e748522f638110d929071b493e2b7697ad))
* **ui:** say so where the browser gives no storage estimate ([d2ecfc0](https://github.com/misterhonk/fidelity/commit/d2ecfc04ae738b226a781a8d149a4d9630f00af3))

## [0.115.0](https://github.com/misterhonk/fidelity/compare/v0.114.1...v0.115.0) (2026-11-01)


<!-- en -->
**Fidelity is now called Sleeveside.** Same app, same data: your collection, your digs and your
basket stay on your device exactly as they were. With the new name come a dozen small repairs:

- Signal colours are readable in light mode, and errors are red with an icon.
- On an iPhone home screen nothing hides under the status bar or the home indicator any more.
- The screen stays on in a shop and while a dig runs.
- A change that never reached Discogs is now named on screen instead of quietly undone, and a
  second copy of a record you already own is no longer lost when the connection drops.
- The command palette opens the shop or the find you pick.
- No more German in the English app, settings only promise what exists, and the price ceiling is
  in your currency.
- The key goes to api.discogs.com and nowhere else, and a seller's endless shipping text can no
  longer stall the app.

<!-- de -->
**Fidelity heißt jetzt Sleeveside.** Dieselbe App, dieselben Daten: Sammlung, Digs und Korb
bleiben genau so auf deinem Gerät. Mit dem neuen Namen kommen ein Dutzend kleine Reparaturen:

- Signalfarben sind im hellen Modus gut lesbar. Fehler sind rot und haben ein Symbol.
- Auf dem iPhone-Homescreen verschwindet nichts mehr unter Statusleiste oder Home-Balken.
- Im Laden und während ein Dig läuft, bleibt der Bildschirm an.
- Kommt eine Änderung nicht bei Discogs an, sagt Sleeveside das jetzt, statt sie still
  zurückzunehmen. Eine zweite Kopie einer Platte geht nicht mehr verloren, wenn das Netz abreißt.
- Die Befehlssuche öffnet den Laden oder Fund, den du wählst.
- Kein Deutsch mehr in der englischen App, die Einstellungen versprechen nur, was es gibt, und die
  Preisgrenze steht in deiner Währung.
- Der Schlüssel geht nur an api.discogs.com. Ein endloser Versandtext eines Händlers bremst die
  App nicht mehr aus.

### Added

* **i18n:** a what's-new lead per language ([6457326](https://github.com/misterhonk/fidelity/commit/6457326e9c46c6ba5b41e1d82bab317f48d469cf))
* **pwa:** keep the screen on in the shop and while a dig runs ([e4e5e9e](https://github.com/misterhonk/fidelity/commit/e4e5e9e16d5899d80d98fa0dda007fa4f60025cc))
* **pwa:** name Sleeveside in the icon label and the self-hoster readme ([11e327f](https://github.com/misterhonk/fidelity/commit/11e327fa27fcc86daef114deea3eada8e42e6964))
* **ui:** add readable text roles for signal colours and an error role ([7542d39](https://github.com/misterhonk/fidelity/commit/7542d39be15a37b3c4975f1e2f1abd5d734d0080))
* **ui:** call the product Sleeveside wherever a user sees it ([e521f89](https://github.com/misterhonk/fidelity/commit/e521f89f79bc0f8909ff8985bbc149ef042818bd))
* **ui:** say which change did not reach Discogs and was undone ([fd8db62](https://github.com/misterhonk/fidelity/commit/fd8db626fd833b996c8f402163a4a820841eb810)), closes [#197](https://github.com/misterhonk/fidelity/issues/197)


### Fixed

* **basket:** cap shipping text at 4,000 chars and keep digit runs linear ([8a8107e](https://github.com/misterhonk/fidelity/commit/8a8107ea6cdc1ea14c53bbf8cff1a7edbb3ce7a5)), closes [#196](https://github.com/misterhonk/fidelity/issues/196)
* **collection:** count copies before an add, so a second copy is never dropped ([08f5556](https://github.com/misterhonk/fidelity/commit/08f55564ba316e77ae8930c0af3d62994fc7146a)), closes [#197](https://github.com/misterhonk/fidelity/issues/197)
* **collection:** keep instance ids before an add, not a count ([a54d58c](https://github.com/misterhonk/fidelity/commit/a54d58ca081f99bc78a174aadd953c76ce0c8b5e)), closes [#197](https://github.com/misterhonk/fidelity/issues/197)
* **deps:** update zod to 4.6.7 ([edb541e](https://github.com/misterhonk/fidelity/commit/edb541ec9eeab2b823e2f4d3d6580cc3ccac8446)), closes [#196](https://github.com/misterhonk/fidelity/issues/196)
* **discogs:** refuse any address off api.discogs.com before the token is read ([2e85c16](https://github.com/misterhonk/fidelity/commit/2e85c163f187eccd46c6cb9934efe5f9166b5542)), closes [#196](https://github.com/misterhonk/fidelity/issues/196)
* **hub:** update zod to 4.6.7 ([53693e9](https://github.com/misterhonk/fidelity/commit/53693e9c8b9508f70e8fedafe60af83025537a4c)), closes [#196](https://github.com/misterhonk/fidelity/issues/196)
* **i18n:** English word order at the token step, English figures in the cost table ([48a9b2a](https://github.com/misterhonk/fidelity/commit/48a9b2a63f8334c80a11cfb3f420d5bb83ec2ad8))
* **i18n:** say a reverted change in two short sentences, each record once ([3ce10ef](https://github.com/misterhonk/fidelity/commit/3ce10eff4fe3aa3b35a6bb8011b86b0eb3360bf7)), closes [#197](https://github.com/misterhonk/fidelity/issues/197)
* **i18n:** say einer neueren Sleeveside-Version, and test the manifest name ([7b06fb3](https://github.com/misterhonk/fidelity/commit/7b06fb3adfbe1bc5590d8f1df299a4c0e7279e19))
* **i18n:** settings hints name only what exists ([0cab5d9](https://github.com/misterhonk/fidelity/commit/0cab5d98ab47aecfa3c5a4151d07faaf3229abd7))
* **match:** keep decades as numbers in the worker, label them per language ([38b8468](https://github.com/misterhonk/fidelity/commit/38b8468716be8997231996ce9da720b551348ee3))
* **pwa:** clear the status bar and home indicator on installed iPhones ([ac4b497](https://github.com/misterhonk/fidelity/commit/ac4b497a5ff6930252e8c93723d45e61b9e8d774)), closes [#192](https://github.com/misterhonk/fidelity/issues/192)
* **pwa:** clear the status bar on stack and shared, and the home indicator in bar-less sheets ([2f788bc](https://github.com/misterhonk/fidelity/commit/2f788bc06411cfe3123121d9f800653f936144be))
* **sync:** put a change back even when its name cannot be read ([79e2237](https://github.com/misterhonk/fidelity/commit/79e2237c35f983fdccc1171aa8fc858ed68b7df0)), closes [#197](https://github.com/misterhonk/fidelity/issues/197)
* **sync:** say which change the manual sync's drain gave up on ([90144d5](https://github.com/misterhonk/fidelity/commit/90144d5f55ac0163bca5402efc6613de2c5eb66a)), closes [#197](https://github.com/misterhonk/fidelity/issues/197)
* **ui:** follow ?shop= while the shops screen is open ([0b2b466](https://github.com/misterhonk/fidelity/commit/0b2b466e341d6ed8d1079d1ce88726c9cb482ac8))
* **ui:** format release sheet evidence by kind of number ([5809b87](https://github.com/misterhonk/fidelity/commit/5809b87fd012711c75c4430662f76716c8a51bb5)), closes [#191](https://github.com/misterhonk/fidelity/issues/191)
* **ui:** name the record when the flush after a change gives up on it ([e298c52](https://github.com/misterhonk/fidelity/commit/e298c52667e8ce8dc5f8b6be743d4a947dff21de)), closes [#197](https://github.com/misterhonk/fidelity/issues/197)
* **ui:** open the chosen shop and find from the command palette ([79bae09](https://github.com/misterhonk/fidelity/commit/79bae092caff3942c28d413e931d58596cb02d3d))
* **ui:** search summary writes the price ceiling in your currency ([9cffe99](https://github.com/misterhonk/fidelity/commit/9cffe9975769478c58f57bca976043c586c9e73d))
* **ui:** style the undone line as an error, not in a raw signal colour ([3ca48cb](https://github.com/misterhonk/fidelity/commit/3ca48cb1a493bb5d58962000ea999c5ad50d69e5)), closes [#197](https://github.com/misterhonk/fidelity/issues/197)
* **ui:** use signal text roles, give errors their own colour and an icon ([ce61b62](https://github.com/misterhonk/fidelity/commit/ce61b6244e5a22ffdb6c4c887dddc94f35f9bf4c))

## [0.114.1](https://github.com/misterhonk/fidelity/compare/v0.114.0...v0.114.1) (2026-11-01)


**Rechnet in Cent, und der Mindestbestellwert zählt in der richtigen Währung.** Die zweite
Runde aus der gründlichen Durchsicht:

- Das Budget, der Wantlist-Plan und der Vergleich mit anderen Läden rechnen jetzt in Cent. Vorher
  lagen 41,78 € + 1,02 € + 7,20 € Porto knapp über 50 €, und eine Platte fiel aus dem Budget.
- Der Vergleich rechnet das Porto wie die Karte im Korb, mit „Porto frei ab“ und der Tabelle für
  LPs. Ein teurerer Laden sah dort sonst manchmal günstiger aus.
- Ein Laden nennt seinen Mindestbestellwert in seiner Währung. Fidelity rechnet ihn jetzt mit dem
  Kurs von Discogs um, statt Pfund mit Euro zu vergleichen. Ohne Kurs sagt die Karte nichts dazu.
- Bricht das Eintragen in die Sammlung mitten im Senden ab, schaut Fidelity erst nach, statt die
  Platte ein zweites Mal einzutragen.
- Reißt die Verbindung mitten in einer Antwort ab, versucht Fidelity es kurz noch einmal, statt
  den Dig abzubrechen.
- Ein Stern hängt nicht mehr minutenlang auf „wird gesendet“, und die Anmeldung sagt nach ein paar
  Sekunden Bescheid, wenn Discogs nicht antwortet.
- Eine Versandbeschreibung voller Leerzeichen hält Fidelity nicht mehr auf, und eine falsch
  gehende Uhr legt die Anfragen an Discogs nicht mehr still.

### Fixed

* **basket:** collapse runs of spaces before the shipping parser reads them ([3aeca84](https://github.com/misterhonk/fidelity/commit/3aeca84642ee7dafce1b5eff25239226f4253245))
* **basket:** plans in cents, on the card's own postage, against a minimum in its currency ([d26b310](https://github.com/misterhonk/fidelity/commit/d26b31044838cc4f55f53bed56892741222c5f5f))
* **collection:** look before resending an add that a run was cut off in ([2d3b963](https://github.com/misterhonk/fidelity/commit/2d3b963e142be03974d00ce1aa69ae45a401f1a8))
* **discogs:** cap the pacer's wait, retry a body that drops, and let writes fail fast ([741067c](https://github.com/misterhonk/fidelity/commit/741067c1d025160a1d9055e876d251f66c6714e7))
* **hub:** keep the catalogue's body inside its two-second bound ([ae8ca89](https://github.com/misterhonk/fidelity/commit/ae8ca89b5737b7b38a917b862a71352ea9878c7f))

## [0.114.0](https://github.com/misterhonk/fidelity/compare/v0.113.3...v0.114.0) (2026-11-01)


**Fidelity sagt jetzt an jeder Stelle, woher die Daten kommen.** Neben jedem Fund, jedem Blatt
und jeder Liste steht „Daten von Discogs“, und der Link führt genau zu der Platte oder dem Angebot,
um das es geht. So verlangen es die Regeln von Discogs, und so findest du schneller hin.

- Die Hörprobe ist überall mindestens 200 Pixel groß und rückt ins Bild, bevor sie startet.
- Der Hinweis vor der Hörprobe sagt jetzt auch, dass YouTube nach dem Start etwas auf deinem Gerät
  speichern kann. Die Datenschutzerklärung nennt YouTube und Google genauer.
- Die Lizenzen der Schrift und der Symbole liegen jetzt jeder Version bei.

### Added

* **ui:** credit Discogs beside the data it provided ([0ea50bb](https://github.com/misterhonk/fidelity/commit/0ea50bba6b7aa303d3f2999c06e9a64d22c39f0f))


### Fixed

* **ui:** keep the YouTube player at 200 px and say what it may store ([5596470](https://github.com/misterhonk/fidelity/commit/5596470ca792c909df37c99aa197e9dc7b66db55))

## [0.113.3](https://github.com/misterhonk/fidelity/compare/v0.113.2...v0.113.3) (2026-11-01)


**Der Tresor bringt nichts mehr zurück, was du weggeräumt hast.** Eine gründliche Durchsicht
hat ein paar Stellen gefunden, an denen still etwas schiefging:

- Eine verkaufte Platte oder ein gelöschter Wunsch kam über den Tresor vom anderen Gerät zurück.
  Sammlung und Wantlist holt jetzt jedes Gerät selbst von Discogs, sie fahren nicht mehr mit.
- Ein zurückgenommenes Urteil kam genauso zurück. Jetzt bleibt es weg, auf allen Geräten.
- Auf einem zweiten Gerät hat der Tresor deine nachgeschlagenen Künstler und Labels kaputt
  gemacht, und Treffer über sie fehlten dort ohne Meldung. Fidelity repariert das beim ersten
  Öffnen, ganz ohne neue Anfragen.
- Wer mehrere Wünsche entfernt und auf „Rückgängig" tippt, während Fidelity gerade an Discogs
  sendet, bekommt sie jetzt zurück. Bisher waren sie dort trotzdem weg.
- Preise im Korb und in geteilten Links verschwinden pünktlich nach sechs Stunden, auch wenn der
  Tab offen bleibt.

### Fixed

* **basket:** take basket and shared-link prices down at six hours ([981ff82](https://github.com/misterhonk/fidelity/commit/981ff8208148868ce45dc5a6a30f49bf1c16087a))
* **collection:** let a wantlist undo wait for a running drain ([6ec769c](https://github.com/misterhonk/fidelity/commit/6ec769c471ca03f3c6974b1f5549a679cc0efbf1))
* **i18n:** say the vault no longer carries your artists and labels ([26d5c1e](https://github.com/misterhonk/fidelity/commit/26d5c1e1814862df9eaca79d77c7177a542e0e82))
* **sync:** clear a verdict with a tombstone so the vault cannot bring it back ([99295d1](https://github.com/misterhonk/fidelity/commit/99295d106cca30b2e049b7b8d709971ffb9cad8d))
* **sync:** keep the collection, wantlist and horizon out of the vault ([db48ea9](https://github.com/misterhonk/fidelity/commit/db48ea9732f759f1aca610ee5925db377217c316))

## [0.113.2](https://github.com/misterhonk/fidelity/compare/v0.113.1...v0.113.2) (2026-10-28)


**Aufgeräumt nach einer gründlichen Durchsicht.** Nichts Neues zu sehen, aber weniger, das
heimlich schiefgeht:

- Abmelden löscht keine Änderungen mehr, die noch nicht bei Discogs sind. Es fragt erst.
- Ein abgebrochener Abgleich legt eine Platte nicht mehr doppelt in die Sammlung.
- Ein Preis ohne Wert gilt nicht mehr als frisch, und im Korb steht keine 0-€-Zeile mehr.
  Der Vergleich mit anderen Läden wartet, bis die Preise im Korb aktualisiert sind.
- Der Korb wandert nicht mehr über den Tresor: eine entfernte Zeile kam sonst vom anderen
  Gerät zurück. Die Sicherungsdatei behält ihn.
- Ein Cover, das nicht lädt, wird vergessen statt 90 Tage lang kaputt gezeigt.

### Fixed

* **basket:** no €0 lines priced now, and no comparison against an expired price ([adf77ab](https://github.com/misterhonk/fidelity/commit/adf77abc6907095e846621c6cb932cec6bbc753b))
* **dig:** count a resumed scan once and never stamp an old price as fresh ([ce28004](https://github.com/misterhonk/fidelity/commit/ce280042ba5a9af2b98b12b1381ecb02d8f133b9))
* **discogs:** read FastAPI string errors, and let a cancel end a backoff ([cfce5e9](https://github.com/misterhonk/fidelity/commit/cfce5e92ef3e1061a8d5dbc20cf2d17315b8be57))
* **hub:** cap what one key may store, and give every slow call a timeout ([ca224be](https://github.com/misterhonk/fidelity/commit/ca224be61530e8fee9ce6d82d8c9be470edb34b4))
* **match:** read year 0 as unknown, and keep credits through a passing network error ([899caaf](https://github.com/misterhonk/fidelity/commit/899caafb9eb6a1fd17f81968d875ed80bd13c335))
* **pwa:** forget a cover that failed to draw instead of serving it for 90 days ([4f20d3a](https://github.com/misterhonk/fidelity/commit/4f20d3a26661520bfbef566ba56da6affd8ea482))
* **sync:** keep changes not yet sent safe through sign-out, sync and cancel ([c630470](https://github.com/misterhonk/fidelity/commit/c630470d71a99dac096158333938952b0fc8f7c0))
* **sync:** take the basket out of the vault, and import a backup in one transaction ([16b7223](https://github.com/misterhonk/fidelity/commit/16b7223d49999249de0e802573b4f10d083a3138))


### Changed

* **ui:** one fid-toast utility for the undo line on four pages ([aa07e50](https://github.com/misterhonk/fidelity/commit/aa07e50f6ccca9500afbc2703c33392375015359))

## [0.113.1](https://github.com/misterhonk/fidelity/compare/v0.113.0...v0.113.1) (2026-10-21)


**Kleinigkeiten, die beim Benutzen stören.** Im selben Commit wie der Vergleich, darum steht
unten nur eine Zeile:

- Mit zwei Läden im Korb zeigten die Beschriftungen der zweiten Karte auf die Felder der
  ersten. Jede Karte hat jetzt eigene IDs.
- Trefferquoten und Bewertungen standen im Deutschen als „13.0" da. Jetzt mit Komma.
- Über einem leeren Korb stand „Eine Platte ist drin". Steht jetzt nur noch da, wenn es stimmt.
- „Alle leeren" leert erst beim zweiten Tippen.
- Die Rückgängig-Hinweise bei Läden, Wantlist, Räumen und Regal lagen auf dem Handy über der
  Tab-Leiste. Jetzt stehen sie darüber.

**Und der Vergleich mit anderen Apps ist auf dem Stand von Oktober:** Seller Matches seit
September, Wantlister gehört Discogs, RUNOUT. und Deadwax lesen die Auslaufrille, und Reccogs
stellt dieselbe Frage wie Fidelity.

### Fixed

* **ui:** the comparison page says what changed since September ([8e0e794](https://github.com/misterhonk/fidelity/commit/8e0e79476b8355edc34e98054b228d731237b8ce))

## [0.113.0](https://github.com/misterhonk/fidelity/compare/v0.112.0...v0.113.0) (2026-10-21)


**Was ein Paket von außerhalb der EU wirklich kostet.** Seit dem 1. Juli 2026 kostet jedes Paket
unter 150 € aus einem Nicht-EU-Land 3 € Zoll pro Warenart. Zwei LPs sind 3 €, eine LP und eine CD
6 €. Dazu kommt die Einfuhrumsatzsteuer. Discogs zeigt den Zoll nirgends an, und in den Preisen
der API steckt beides nicht. Ein Laden in Großbritannien, der zwei Euro günstiger aussah, war so
schnell vier Euro teurer.

Im Korb steht jetzt bei solchen Paketen unter der Summe: der geschätzte Zoll, die Steuer zum Satz
deines Landes und „Alles zusammen". Darunter ein Satz, wo was bezahlt wird. Über 150 € raten wir
beim Zoll nicht, dann gelten die normalen Regeln, und das steht auch so da. Gerechnet wird nur in
Euro, weil der Zoll eine Euro-Regel ist und wir keine Kurse umrechnen.

### Added

* **basket:** what a parcel from outside the EU costs at the border ([3d75da5](https://github.com/misterhonk/fidelity/commit/3d75da5f124b0c1aec246fe88440cb20923cffb5))

## [0.112.0](https://github.com/misterhonk/fidelity/compare/v0.111.3...v0.112.0) (2026-10-21)


**Schneller zum ersten Fund.** Nach dem Holen der Sammlung hat die Startseite bisher zuerst das
Nachschlagen der Künstler vorgeschlagen. Das dauert bei einer normalen Sammlung rund zwölf
Minuten, und erst danach kam der erste Dig. Jetzt ist es andersrum: Erst ein Laden, nach zwei bis
vier Minuten liegt die Liste da. Danach schlägst du deine Künstler nach, und wenn das fertig ist,
sagt die Startseite: grab den Laden nochmal, jetzt mit Produzenten, Katalogreihen und Pressungen.

**Und wer noch keinen Laden kennt, bekommt fünf zum Anfangen**, direkt auf der Dig-Seite. Ein
Tipp, und der Laden steht im Feld.

### Added

* **dig:** shops to start with, on a dig screen with none of one's own ([08ab2b5](https://github.com/misterhonk/fidelity/commit/08ab2b5c128fb827a6b808dbbeae0778677bff72))
* **ui:** the first dig before the artist lookup, and "dig it again" after it ([3f133b2](https://github.com/misterhonk/fidelity/commit/3f133b27410a1c1ac6e29df3d8d8d20d075ed19e))

## [0.111.3](https://github.com/misterhonk/fidelity/compare/v0.111.2...v0.111.3) (2026-10-21)


**Der Hub ist jetzt für mehr als einen Freundeskreis gebaut.** Bisher konnte ein Mitglied eines
geteilten Hubs den anderen schaden. Das geht nicht mehr:

- Ein Horizont-Eintrag mit einem Datum in der Zukunft hat jede spätere Aktualisierung
  ausgestochen, für immer und für alle. Der Hub lehnt solche Einträge jetzt ab, und die App
  glaubt sie auch nicht mehr.
- Sechzig erfundene Läden auf der Beobachtungsliste haben den Wächter lahmgelegt. Ein Laden ohne
  Antwort wartet jetzt, jedes Mal länger, und steht hinten an.
- Riesige Anfragen werden abgewiesen, bevor sie im Speicher landen.
- Benachrichtigungen gehen nur noch an echte Push-Dienste, nicht mehr an Adressen im Netz
  hinter dem Hub.

**Wichtig für alle, die selbst einen Hub betreiben:** Ein Hub ohne Secret und ohne
Zugangsschlüssel startet nicht mehr. Wer ihn im Heimnetz absichtlich offen laufen lässt, setzt
`HUB_OPEN=1`.

### Fixed

* **horizon:** a chunk dated in the future is not fresh, it is wrong ([d71784e](https://github.com/misterhonk/fidelity/commit/d71784eab09a896d0a4ce6599700159bb432007c))
* **hub:** no door, no start — an open hub is HUB_OPEN=1 ([a3ecc45](https://github.com/misterhonk/fidelity/commit/a3ecc45c8e79bc2e47d05e37cc157f31c0502800))
* **hub:** what one member of a shared hub can no longer do to the others ([983a963](https://github.com/misterhonk/fidelity/commit/983a96344647713a253067ac92f3e7f3a58e4b00))

## [0.111.2](https://github.com/misterhonk/fidelity/compare/v0.111.1...v0.111.2) (2026-10-21)


**Das Probieren ohne Anmeldung geht wieder.** In 0.111.1 stand, es scheitere an einem alten
Token. Das war falsch. Die Beispiel-Platten auf der Willkommensseite sind feste Angebote, und
acht von dreizehn waren inzwischen verkauft. Discogs antwortet auf ein verkauftes Angebot ohne
Token mit „du musst dich anmelden". Daraus wurde bei uns „Discogs kennt diesen Token nicht",
ausgerechnet auf dem Bildschirm, der „ohne Anmeldung" verspricht. Jetzt kennt jedes Beispiel
seinen Laden und seine Platte selbst und braucht das Angebot gar nicht mehr. Ein Request
weniger, und nichts kann ausverkauft sein. Ein eingefügter Link zu einer verkauften Platte
sagt jetzt genau das.

### Fixed

* **demo:** the look without signing in survives a sold record ([f4c8cab](https://github.com/misterhonk/fidelity/commit/f4c8cab1ed72e4fbce0f962fcb6770e51647d518))

## [0.111.1](https://github.com/misterhonk/fidelity/compare/v0.111.0...v0.111.1) (2026-10-21)


**Alte Preise verschwinden jetzt auch vom Bildschirm.** Nach sechs Stunden darf kein Preis
mehr zu sehen sein. Gelöscht wurde er brav, angezeigt aber weiter: Die Fundliste, der Stapel und
der Laden-Bildschirm haben nur einmal beim Laden auf die Uhr geschaut. Ein offener Tab zeigte die
Preise also stundenlang weiter. Jetzt wacht die Seite genau zur Frist auf und holt die Liste
neu, und der Worker gibt gar keinen abgelaufenen Preis mehr heraus.

**Keine doppelten Platten mehr in deiner Sammlung.** Wer einen Fund als gekauft markiert und
gleich danach zwei Bewertungen tippt, konnte die Platte zweimal bei Discogs landen sehen. Die
Warteschlange läuft jetzt nur noch einmal zur Zeit, auch über mehrere Tabs.

**Discogs hat Adressen umgebaut, Fidelity zieht nach.** Läden heißen seit September
`discogs.com/shop/…`. Diese Adresse wird jetzt erkannt, genauso wie Bestellnummern aus dem
neuen Checkout (`12345-C-1`).

**Ehrlicher beim Einrichten.** Da stand „Wir lesen nur". Stimmt seit Bewertungen, Ordnern und
Wantlist nicht mehr. Jetzt steht da, was passiert: Was du hier änderst, geht an Discogs. Sonst
nichts. Außerdem: alle fünf Schritte haben wieder einen Namen, der Laden-Bildschirm ist von der
Startseite aus erreichbar, das Probieren ohne Anmeldung klappt auch mit altem Token, und im
Backup stehen keine Hub-Schlüssel mehr.

### Fixed

* **auth:** the look without signing in needs no token, and checks keep the gap ([1aab227](https://github.com/misterhonk/fidelity/commit/1aab2275b8cb3c8fa954da0eb96099a75f609416))
* **collection:** one drain of the outbox at a time, and undo the right row ([0471655](https://github.com/misterhonk/fidelity/commit/04716558edd9ca6b51101f590c1db2b6f3d46faf))
* **dig:** no price past its six hours, on the screen as on disk ([972c51d](https://github.com/misterhonk/fidelity/commit/972c51d8a30037c7562996ba2f50560df3703a96))
* **discogs:** read the shop addresses and order numbers Discogs uses now ([a8a1e7a](https://github.com/misterhonk/fidelity/commit/a8a1e7a084f2fc47156120034617011114f64d17))
* **hub:** keep the hub's secret and the access key out of the backup ([bdfb4f9](https://github.com/misterhonk/fidelity/commit/bdfb4f9e77bab8730ad51c4be2bb15bf53a685be))
* **ui:** say that we write what you tap, label every setup step, and show the way into the shop ([cee814d](https://github.com/misterhonk/fidelity/commit/cee814dcf15f25e19eef16b258c69a0612529541))

## [0.111.0](https://github.com/misterhonk/fidelity/compare/v0.110.0...v0.111.0) (2026-09-21)


**Ein Kopf, eine Zeile mit dem, was du hier machen kannst.**

Über den Funden standen vier Aufrufe, bevor die erste Platte kam: „nochmal graben", ein Kasten
mit „Preise auffrischen", ein umrandeter Knopf „Eine nach der anderen" und „Liste teilen". Jeder
in seiner eigenen Form und Lautstärke. Jetzt ist es eine Zeile aus Plates, in der Reihenfolge,
in der man danach fragt: nochmal hinsehen, anders hinsehen, die Preise reparieren, weitergeben.
Keine Füllung, kein Rahmen, keine Symbole. Was im Kasten sonst noch stand, ist jetzt ein Satz,
weil es einer ist.

**Und „Wie der Score entsteht" steht einmal da, nicht siebenundzwanzigmal.** Das Fragezeichen
unter jedem Score öffnete auf jeder Karte denselben Absatz. Es steht jetzt einmal über der
Liste. Wo ein Score allein steht — in der Top Five, im Blatt, im Stapel, im Korb — bleibt es,
wo es war.

**Auf der Startseite stehen gleiche Scores jetzt nach Preis.** Fünf Funde auf 48 standen dort
bei 16 €, 16 €, 15 €, 14,50 €, 11 €: der teuerste zuerst, ohne erkennbaren Grund. Die Fundliste
selbst hat schon immer nach Preis geordnet, die Startseite ging nie durch denselben Weg. Jetzt
gibt es die Regel einmal, und alle drei Stellen lesen sie.

**Was zu tun ist:** Nichts.


### Added

* **dig:** one head with one row of plates, the score explained once, and the rail ranked ([70dbd26](https://github.com/misterhonk/fidelity/commit/70dbd260c31ca73493da70b962c0ccabfd5283fa))

## [0.110.0](https://github.com/misterhonk/fidelity/compare/v0.109.2...v0.110.0) (2026-09-21)


**Ein Grund, der zwanzigmal dasteht, ist kein Grund mehr, sondern eine Kategorie.**

Bei einem Dig über einen Laden, der genau das führt, was du sowieso sammelst, sagten zwanzig
von siebenundzwanzig Karten denselben Satz: „X steht schon in deiner Sammlung – diese Platte
nicht." Einmal gelesen ist das genau das, wofür es Fidelity gibt. Zwanzigmal gelesen ist es
eine Spaltenüberschrift, die jemand in jede Zeile geschrieben hat.

Wo ein Grund die Liste beherrscht, steht er jetzt als Plate: „IM REGAL · 5". Kurz, und der
Künstler steht ohnehin darüber. Der Satz bleibt für die Karten, die noch etwas zu sagen haben
— „Du sammelst Blue Note, 14 stehen schon im Regal" — und für die Top Five, die nie so lang
ist, dass ein Grund sich abnutzt.

**Und gleiche Scores stehen jetzt nach Preis.** Zwanzig Funde auf 48: „nach Score" ordnete da
gar nichts, die Reihenfolge war, was der Dig zufällig zuerst geschrieben hatte. Jetzt
entscheidet der Preis, und die Sortierleiste sagt es: „SCORE ↓ · DANN PREIS".

**Was zu tun ist:** Nichts.


### Added

* **dig:** a reason said twenty times is a plate, and equal scores break on the price ([672bb76](https://github.com/misterhonk/fidelity/commit/672bb7639b52c7f1afe318a252ab4211c35fa7cd))

## [0.109.2](https://github.com/misterhonk/fidelity/compare/v0.109.1...v0.109.2) (2026-09-21)

**Der Verbindungstest zum Hub sagt in einem Satz, ob es geht.**

Bisher stand nach dem Test eine Kette aus Teilbefunden: „mit Geheimnis gesichert · kein
Geheimnis eingetragen, nichts kommt durch · dein Zugangsschlüssel öffnet ihn". Drei Antworten
auf eine Frage, und Martin konnte nicht sagen, ob der Hub nun geht. Jetzt steht da ein Urteil:
„Erreichbar. Dein Zugangsschlüssel öffnet ihn, alles kommt durch." Oder, wenn nicht: warum
nicht, und dass solange nichts durchkommt. Was der Hub drin hat, steht in einer eigenen Zeile.

**Was zu tun ist:** Nichts.


### Fixed

* **hub:** the connection test gives one verdict, not a chain of findings ([762a3c0](https://github.com/misterhonk/fidelity/commit/762a3c05cee64cd1a1a61814a52e652467b60561))

## [0.109.1](https://github.com/misterhonk/fidelity/compare/v0.109.0...v0.109.1) (2026-09-21)

**Der Lesedurchgang: jede Seite in beiden Sprachen einmal am Stück gelesen.**

Das war M35.5. Gefunden und geändert: „1 Wünsche" und „1 Platten gesucht" heißen jetzt Wunsch
und Platte. Auf der Landkarte stand Discogs' eigenes „€610.00" neben „1.220,00 €", jetzt ist
es eine Schreibweise. „Horizont" als Überschrift, Knopf und Hilfefrage heißt jetzt „Deine
Künstler und Labels" und „Künstler und Labels nachschlagen", weil das ist, was passiert.
„Merkliste" heißt wie der Reiter „Gemerkt". Und die Kopfzeile der Wantlist ist ein Satz.

**Was zu tun ist:** Nichts.


### Fixed

* **i18n:** the reading pass — plurals, the map's figure, and the horizon said as what it is ([7548085](https://github.com/misterhonk/fidelity/commit/7548085b99637183273bbe5f2abb82fc8c3d7123))

## [0.109.0](https://github.com/misterhonk/fidelity/compare/v0.108.2...v0.109.0) (2026-09-21)

**Zwei Besuche nebeneinander: neu, weg, noch da.**

Der letzte Schritt von M36. Unter den Top Five eines vollen Digs steht jetzt eine zugeklappte
Zeile „Seit dem Besuch vom 12.09.: 5 neu, 12 weg, 14 noch da". Aufgeklappt liegen drei kompakte
Listen darunter: was dieser Dig gefunden hat und der vorige nicht, was der vorige fand und
seitdem weg ist, und was von damals noch da ist. Alles vom Gerät, ohne Anfrage. Hat der Dig
nicht den ganzen Laden gesehen, sagt er „weg unbekannt", statt zu raten.

**Was zu tun ist:** Nichts. Der Vergleich erscheint, sobald ein Laden zwei volle Digs hat.


### Added

* **dig:** two visits side by side — new, gone, still there ([0d7300a](https://github.com/misterhonk/fidelity/commit/0d7300ac5a93aa078961b09f3badd33617b547b2))

## [0.108.2](https://github.com/misterhonk/fidelity/compare/v0.108.1...v0.108.2) (2026-09-21)

**Kompakt auf dem Handy zeigt wieder die Platte, und das Sheet hat richtige Pfeile.**

Auf dem iPhone quetschte die Kompaktzeile den Namen der Platte auf zwei Buchstaben, weil daneben
noch der Grund, das Format, ein „+0,00 €" und vier unsichtbare Urteilsknöpfe standen. Jetzt
bleiben auf schmalen Schirmen Platte und Preis, der Rest wartet auf mehr Breite, und ein Porto
von nichts steht nirgends mehr. Dazu waren die Zeilen auf iOS bis zum ersten Scrollen leer, weil
Safari sie als „weit weg" übersprang; für eine 34-Pixel-Zeile brauchen wir das nicht.

Und im Sheet einer Platte waren Pfeile und Schließen nackte Icons in Grau. Der Stil dafür war in
vier Sheets benutzt und nirgends definiert. Jetzt sind es Knöpfe mit Rand auf der Fläche, die
Icons eine Nummer größer, die Zählung „21 von 27" gut lesbar.

**Was zu tun ist:** Nichts.


### Fixed

* **ui:** the compact table works on a phone, and the sheet's arrows stand on the surface ([613926b](https://github.com/misterhonk/fidelity/commit/613926bf196f7d537e0c50a8abef1ff3cae2312f))

## [0.108.1](https://github.com/misterhonk/fidelity/compare/v0.108.0...v0.108.1) (2026-09-20)

**Alte leere Nachschau-Läufe lesen sich jetzt wie neue.**

Nachschau-Läufe von vor 0.108.0, die nichts Neues gesehen hatten, lagen noch als eigene Digs da
und standen in den Besuchen als „0 Funde unter 0 neuen". Die Liste faltet sie jetzt in die Zeile
„3× nachgeschaut, nichts Neues", so wie es für neue Läufe seit 0.108.0 gilt.

**Was zu tun ist:** Nichts.


### Fixed

* **dig:** a quiet check-in from before M36 reads as a quiet look ([8a93d69](https://github.com/misterhonk/fidelity/commit/8a93d690e5433b4f88f5d64de224393bcebf2158))

## [0.108.0](https://github.com/misterhonk/fidelity/compare/v0.107.0...v0.108.0) (2026-09-20)

**Frühere Digs sind jetzt Besuche: je Laden eine Zeile, und ein alter Dig sagt, was seitdem war.**

M36, nach dem Konzept „Fidelity Besuche". Unter dem Suchfeld auf der Dig-Seite stand eine flache
Reihe der letzten fünf Digs, bei Martin vier davon „nur das Neue" und drei aus derselben Minute.
Jetzt heißt der Abschnitt „Deine Besuche" und zeigt je Laden eine Zeile: der letzte volle Dig mit
seinen Funden, dahinter „seitdem 2× nachgeschaut, 1 neu" oder „3× nichts Neues". Zum Aufklappen
stehen darunter alle Läufe, jeder zum Öffnen. Ein Nachschau-Lauf, der nichts Neues gesehen hat,
hinterlässt keinen Dig mehr, der Laden merkt sich nur den Blick. Aufbewahrt werden je Laden die
letzten zwei vollen Digs samt Nachschau, statt fünf über alle Läden.

Ein voller Dig, der den ganzen Laden gesehen hat, markiert die Funde des vorigen vollen Digs, die
er nicht mehr gesehen hat. Auf der Karte und in der Zeile steht dann „weg", und der Kopf eines
alten Digs sagt „Seit diesem Dig: 1 neu, 12 davon weg" mit einem Sprung zum Laden heute. Ob
verkauft oder rausgenommen, wissen wir nicht. Die Runde läuft nur noch eine auf einmal und nicht
zweimal in zehn Minuten.

**Was zu tun ist:** Nichts. Alte Digs bleiben; „weg" erscheint ab dem nächsten vollen Dig eines
Ladens, weil erst der sagen kann, was fehlt.


### Added

* **dig:** the history as the shops' story — visits, quiet check-ins, what left ([6a557d5](https://github.com/misterhonk/fidelity/commit/6a557d554c35f576244642269a5d9069199f9242))

## [0.107.0](https://github.com/misterhonk/fidelity/compare/v0.106.0...v0.107.0) (2026-09-20)

**Der Korb sagt, wie viel für dasselbe Porto noch reinpasst, und der Laden, wie schnell hier was weggeht.**

M34.6, der Abschluss des Läden-Meilensteins. Im Korb steht jetzt unter der Versandzeile „Für
dasselbe Porto passen noch 3 Platten rein" und dazu, wie viele der letzte Dig hier hat, die dir
gefallen könnten. Hat die Staffel keine Obergrenze, sagt er das: leg rein, so viel du willst.
In der Ladenliste steht hinter dem Porto, bis wie viele Platten die Zahl gilt, etwa „Porto ab
4,50 €, bis 3 Platten". Und auf dem Ladenprofil unter „Neu reingekommen" steht das Tempo:
„12 von 31 Funden vom 12.09. waren 9 Tage später weg." Das rechnen wir aus den letzten zwei
vollen Digs, ein Nachschau-Lauf zählt nicht, weil er nie sieht, was gegangen ist. Ob verkauft
oder rausgenommen, wissen wir nicht, und der Satz behauptet es auch nicht.

**Was zu tun ist:** Nichts.


### Added

* **basket:** how much more fits at this postage, and how fast a shop's finds go ([d1b6e56](https://github.com/misterhonk/fidelity/commit/d1b6e56384be0d44667af88d9d6e0133e22881e8))

## [0.106.0](https://github.com/misterhonk/fidelity/compare/v0.105.2...v0.106.0) (2026-09-20)

**Eine geteilte Portostaffel sagt jetzt, wie viele Leute dasselbe eingetragen haben.**

Letzte Portion vom Versandprofil, damit ist M34.3 fertig. Der Hub merkt sich je Schlüssel und
Laden eine Stimme, gibt die Staffel heraus, auf die sich die meisten einigen, und bei
Gleichstand die neuere. Im Korb steht bei der Versandzeile dann „geteilt, 3 Leute haben
dasselbe eingetragen" statt nur „aus den mitgelieferten Profilen". Hinter der Geheimwort-Tür
und auf einem offenen Hub sind alle dieselbe Person, dort bleibt die Zahl bei eins. Der Hub
kann ohne Schlüssel zwei Leute nicht auseinanderhalten und sagt das lieber, als zu raten.

**Was zu tun ist:** Nichts in der App. Der Hub im Homelab liefert die Zahl, sobald sein Image
neu gebaut ist; bis dahin antwortet er ohne sie, und das gilt als eins.


### Added

* **hub:** a shared ladder says how many keys stand behind it ([fa4c603](https://github.com/misterhonk/fidelity/commit/fa4c603d5052ce431df35b284d774bd211660dca))

## [0.105.2](https://github.com/misterhonk/fidelity/compare/v0.105.1...v0.105.2) (2026-09-20)

**„Kompakt" im Dig bleibt jetzt stehen.**

Die Dichte lebte nur in der Adresse. Wer Kompakt wählte, zur Startseite ging und zurückkam,
hatte wieder die ausführlichen Karten vor sich. Jetzt merkt sich das Gerät die letzte Wahl, so
wie das Regal es seit M26 tut. Steht in der Adresse etwas anderes, gilt die Adresse.

**Was zu tun ist:** Nichts.


### Fixed

* **dig:** the density sticks between visits ([aa9ba89](https://github.com/misterhonk/fidelity/commit/aa9ba898321d414cf3da16418632dcbfc05d1ddf))

## [0.105.1](https://github.com/misterhonk/fidelity/compare/v0.105.0...v0.105.1) (2026-09-20)

**Die Hörprobe geht wieder, und die Frage danach steht jetzt bei den Clips.**

Seit 0.91.2 waren die Abspielknöpfe weg, und zwar leise. Die Content-Security-Policy erlaubte
den Rahmen des YouTube-Players, aber nicht sein Script von `www.youtube.com`. Die App liest ein
abgelehntes Script als „Google ist hier blockiert" und nimmt den Knopf weg, ohne ein Wort. Jetzt
darf das Script laden, und ein Test hält das fest. Die Links zu YouTube bei ausgeschalteter
Hörprobe waren nie betroffen.

Und der Schalter dafür stand unter Einstellungen → Deine Daten, wo niemand hinschaut, der
gerade eine Platte mit Clips vor sich hat. Jetzt fragt die Platte selbst: „Die Clips gleich
hier abspielen?", drei Sätze, was dann passiert, und ein Knopf. Auf dem Stapel eine Zeile und
der Knopf. Der Knopf legt denselben Schalter um wie die Einstellungen, und der Schalter ist
unter Suche → Reinhören gezogen, neben „Reinhören bei". Sonst bleibt alles wie in ADR-012:
aus, bis du es willst, nichts lädt vor dem Tippen.

**Was zu tun ist:** Nichts. Wer die Hörprobe schon an hatte, hat die Knöpfe wieder.


### Fixed

* **pwa:** the policy lets the audio preview load its player, and the consent stands where the clips are ([57b6cf0](https://github.com/misterhonk/fidelity/commit/57b6cf004c9ebaec726f1dbbb6e89f06d3afd9ed))

## [0.105.0](https://github.com/misterhonk/fidelity/compare/v0.104.0...v0.105.0) (2026-09-17)

**Der Catalogue sagt jetzt, aus wie vielen Scheiben eine Platte besteht.**

Letzte kleine Portion vom Versandprofil. Die Antworten für ein Release und für jede Pressung
einer Familie tragen jetzt `discs`, so gezählt wie der Sync es für deine Sammlung zählt: eine
Doppel-LP mit Bonus-7" sind drei. Die Zahl steht neben den Formatwörtern, nicht darin, damit
die Wörter, die der Abgleich vergleicht, bleiben, was sie waren. In der App liest das noch
niemand aus, der Korb zählt an der Zeile selbst mit dem Format von Discogs. Die Zahl liegt für
das Auffüllen des Pakets bereit, das als Nächstes kommt.

**Was zu tun ist:** Nichts in der App. Der Catalogue im Homelab bringt die Zahl mit, sobald
das Image neu gebaut ist; bis dahin antwortet er ohne sie, und das gilt als eine Scheibe.


### Added

* **hub:** the catalogue answers how many discs a release is ([d755a88](https://github.com/misterhonk/fidelity/commit/d755a88b7a8ecc44db6661d0ca07699cdd5e73bc))

## [0.104.0](https://github.com/misterhonk/fidelity/compare/v0.103.0...v0.104.0) (2026-09-17)

**Liest du eine Bestellung ein, merken wir uns, was der Laden dir fürs Porto berechnet hat.**

Fünfte Portion vom Versandprofil, mit einer eigenen Entscheidung dazu (ADR-017). Der Preis
einer Platte in deiner Bestellung ist der Preis des Angebots, und den behalten wir weiter
nicht. Das Porto ist etwas anderes: Was dein Paket gekostet hat, für so viele Platten, an
deine Adresse, steht für immer auf deiner Einkaufsseite und ist deine eigene Zahl. Dieselbe
Zahl hältst du schon fest, wenn du sie aus dem Warenkorb abliest oder die Seite einfügst.
Also nimmt der Import sie jetzt mit und trägt sie als Staffel beim Laden ein, beschriftet
mit „aus deiner Bestellung". Im Korb steht bei der Versandzeile, woher die Staffel kommt,
die für diese Anzahl greift, nicht mehr nur die Tabelle als Ganzes.

**Was zu tun ist:** Nichts. Wer will, liest unter „Gemerkt" eine alte Bestellnummer ein.


### Added

* **basket:** the postage of your own order becomes the shop's tier (ADR-017) ([029b318](https://github.com/misterhonk/fidelity/commit/029b318c79896b60e7409d963773f9f93ce599b5))

## [0.103.0](https://github.com/misterhonk/fidelity/compare/v0.102.0...v0.103.0) (2026-09-17)

**Singles, CDs und LPs haben jetzt ihre eigene Portotabelle, wenn der Laden es so schreibt.**

Vierte Portion vom Versandprofil, gegen die Texte von green_hell, recordsale-de und
wheniamfortyfive. Bisher waren „LPs", „7inches" und „cd" für uns dasselbe Wort, und ein Karton
LPs hätte den Single-Tarif bekommen. Jetzt merkt sich jede Staffel, was sie zählt. Ein Korb
voller Singles rechnet mit der Single-Tabelle, ein gemischter Korb mit der für Platten. Dazu
liest der Parser drei neue Formen: Grundpreis plus Aufschlag je Einheit („Base Price €2,90
+ €2,00 per LP"), ein Deckel je Ziel („3,90 EUR -> Germany", und wo der Text sonst nichts
hergibt, ist der Deckel der Preis, der Warenkorb hat das für eine und zwei Platten
bestätigt), und ein Preis für beliebig viele („unlimited number of 45s for €6,-"). Die
Nachkommastellen eines Preises sind keine Stückzahl mehr, das hatte bei recordsale eine
Staffel „ab 90" erfunden.

Eine Doppel-LP zählt nur dann als zwei, wenn der Laden das selbst schreibt. Sonst zählt eine
Zeile als ein Stück, so wie der Discogs-Warenkorb auch. Gewichtstabellen bleiben ein Hinweis
zum Abtippen, weil es kein ehrliches Gramm je Platte gibt.

**Was zu tun ist:** Nichts. Zeilen, die schon im Korb lagen, gelten als eine Platte; neue
bringen ihr Format mit.


### Added

* **basket:** tables per unit, a base price with a step, and a ceiling per destination ([6fed2bd](https://github.com/misterhonk/fidelity/commit/6fed2bdad0f56f3dd3bd1421f9b6ab4f54af49cc))

## [0.102.0](https://github.com/misterhonk/fidelity/compare/v0.101.0...v0.102.0) (2026-09-17)

**Kopier deinen Discogs-Warenkorb in den Korb, und wir wissen, was jeder Laden fürs Porto nimmt.**

Dritte Portion vom Versandprofil. Die Warenkorb-Seite bei Discogs zeigt für jeden Laden, was
das Porto für genau diese Platten kostet, und die API sagt es für mehr als eine Platte nicht.
Markier die Seite, kopier sie, füg sie in den Kasten „Aus dem Discogs-Warenkorb" ein. Wir lesen
daraus pro Laden die Anzahl und das Porto und merken es uns als Staffel, so weit die Seite
sagt, dass es hält („bis zu 42 weitere ohne Aufpreis"). Dazu die Grenze, ab der der Laden
portofrei schickt, und den Mindestbestellwert, wenn die Seite sagt, wie viel noch fehlt.
Kostet keine Anfrage. Links zu Platten gehen weiter wie bisher in denselben Kasten.

Gelesen gegen drei echte Warenkörbe mit sieben Läden, deutsche und englische Oberfläche.
Die Texte von green_hell, recordsale-de und wheniamfortyfive liegen als Muster für die
nächste Portion bereit, das Modell mit Einheiten.

**Was zu tun ist:** Nichts. Wer will, kopiert einmal seinen Warenkorb.


### Added

* **basket:** the pasted cart page tells each shop's postage for this parcel ([f501075](https://github.com/misterhonk/fidelity/commit/f50107524a6680bcc9f7432b86a7cb61d3f58726))


### Fixed

* **basket:** the paste outcome starts like a sentence ([48c7233](https://github.com/misterhonk/fidelity/commit/48c7233af463dd57f157a91089a3f3f831fe9dd4))
* **i18n:** the paste box explains itself within the sixty words ([84773d7](https://github.com/misterhonk/fidelity/commit/84773d7d69be86f07efc840d1f754c8606db7bce))

## [0.101.0](https://github.com/misterhonk/fidelity/compare/v0.100.0...v0.101.0) (2026-09-17)

**Jede Ladenzeile sagt, was eine Platte von dort im Porto kostet.**

Zweite Portion vom Versandprofil. In der Liste der Läden steht jetzt hinter Land, Größe und
letztem Dig auch „Porto ab 4,50 €", so weit dein Gerät es weiß: die Zahl, die Discogs für
eine frische Korbzeile genannt hat, sonst die Staffel, die du eingetragen hast, sonst das,
was wir aus dem Text des Ladens lesen. In der Währung des Ladens, nicht umgerechnet; die
Quelle steht als Tooltip dran.

**Was zu tun ist:** Nichts.


### Added

* **dealers:** the row says what one record costs to post from here ([525dbb6](https://github.com/misterhonk/fidelity/commit/525dbb62ce926e5927621b10436c5bbc61dbabe8))

## [0.100.0](https://github.com/misterhonk/fidelity/compare/v0.99.0...v0.100.0) (2026-09-17)

**Der Porto-Text eines Ladens wird ganz gelesen, und die Staffel rechnet in deiner Währung.**

Erste Portion vom Versandprofil. Der Verkäufertext hinter dem Angebot, das Martin gestern
gemessen hat, ist jetzt das erste Muster, und der Leser versteht, was er vorher übersehen hat:
„1st LP", „LP discs", einen Bindestrich vor dem Preis, „upto" in einem Wort, Überschriften mit
Klammer oder mit zwei Zielen („USA/ REST OF THE WORLD"), die Zusatzplatte mit dem Preis
vorneweg („+ £1.50 PER ADDITIONAL LP"). Eine Klammer bleibt nur stehen, wenn ein Preis drin
steht; „(over £5 value)" hat vorher eine ganze Staffel versteckt. Und er liest, ab welchem
Bestellwert das Porto wegfällt, je Zielland getrennt.

Im Korb rechnet eine Staffel in Pfund jetzt in Euro, und zwar zu dem Kurs, den Discogs selbst
für die Preise genommen hat; ohne so einen Kurs rechnen wir lieber gar nicht als falsch. Liegt
der Korb über der Schwelle, ist das Porto null, und die Karte sagt, wie weit es noch bis dahin
ist. Neu ist auch das Ablese-Feld: „Was Discogs für 3 Platten zeigt", einmal eintippen, und
die Zahl gilt für genau diese Anzahl.

**Was zu tun ist:** Nichts. Wer eine Staffel von Hand eingetragen hat, behält sie.


### Added

* **basket:** the parser reads the whole shop text, and the table adds up in your currency ([5f3ffdd](https://github.com/misterhonk/fidelity/commit/5f3ffdd30f5b9ebff0351d67973c1dff77484012))

## [0.99.0](https://github.com/misterhonk/fidelity/compare/v0.98.0...v0.99.0) (2026-09-17)

**Die Einstellungen und die Hilfe sprechen jetzt auch vom Tresen aus. Damit sind alle Pakete durch.**

Die letzte Portion der neuen Stimme, in beiden Sprachen: die Einstellungen mit ihren
Hilfe-Kapiteln, die Hub- und Katalog-Felder, der Tresor, die Suchfilter und die Hinweise zu
Pressungen an einem Fund. „Wir lesen nur. Wir ändern nichts an deinem Discogs-Konto, kaufen
nichts und schreiben nichts zurück." Der Horizont heißt in Sätzen „deine Künstler und Labels"
und behält seinen Namen auf den Knöpfen. Die Hilfe antwortet wie ein Freund: „Du kannst
währenddessen weggehen. Den Fortschritt behalten wir, auch wenn du den Tab schließt."

Zehn Sprachpakete stehen jetzt unter dem Test, der Rückfälle meldet. Nur die Vergleichsseite
bleibt in der dritten Person, weil sie Fidelity neben anderen Produkten nennt.

**Was zu tun ist:** Lesen. Beide Sprachen einmal mit der Demo-Sammlung durchgehen und
anstreichen, was noch nach Büro klingt.


### Added

* **i18n:** the settings and the help speak from behind the counter ([61da6bb](https://github.com/misterhonk/fidelity/commit/61da6bbd83180f35d425ba2793690813ef6ebe55))

## [0.98.0](https://github.com/misterhonk/fidelity/compare/v0.97.0...v0.98.0) (2026-09-17)

**Fehler, Hinweise und der Token-Bildschirm sprechen jetzt vom Tresen aus.**

Die vierte Portion der neuen Stimme, in beiden Sprachen. Fehlermeldungen sagen, was passiert
ist und was als Nächstes kommt: „Discogs bittet um eine Pause. Alles bis hier ist gespeichert.
Ein, zwei Minuten, dann graben wir weiter." Aus „Der Sechs-Stunden-Rahmen ist abgelaufen" wird
„Die Preise sind älter als sechs Stunden", aus jedem „Scan" ein Dig, und auf dem
Token-Bildschirm redet Fidelity nicht mehr über sich selbst: „Wir reden direkt mit Discogs,
ohne Server dazwischen."

Die nächsten Schritte auf der Startseite heißen jetzt „Deine Künstler und Labels
nachschlagen" statt „Horizont bauen". Der Bildschirm im Laden, die Demo und die
Push-Nachricht („12 Angebote mehr als beim letzten Mal") ziehen mit.

**Was zu tun ist:** Nichts. Es fehlen noch die Einstellungen, dann sind alle Pakete durch.


### Added

* **i18n:** the errors, the notices and the token screen speak from behind the counter ([8b0bfb3](https://github.com/misterhonk/fidelity/commit/8b0bfb39270a737b93fe2b567bcd1c43383a59c8))

## [0.97.0](https://github.com/misterhonk/fidelity/compare/v0.96.0...v0.97.0) (2026-09-17)

**Korb und Sammlung sprechen jetzt auch vom Tresen aus.**

Die dritte Portion der neuen Stimme: der Korb mit Vergleich, Budget und Übergabe, und die
ganze Sammlung mit Regal, Landkarte, Wantlist, Orten, Beobachtung und Merkliste. Beide
Sprachen, nur die Prosa; Knöpfe, Beschriftungen und Zahlenzeilen bleiben, wie sie waren.

So klingt es jetzt: „Eine Platte ist drin. Was du sonst noch bei dem Laden findest, kommt
fürs gleiche Porto mit." „Wir konnten das Porto nicht lesen. Was hätten wir verstanden?"
„Am günstigsten: 1 Laden, 15,00 € für die Platten plus 9,00 € Porto, 24,00 € zusammen." Wo
„der Horizont" stand, stehen deine Künstler und Labels, aus „gescannt" wird „gegraben", aus
„Treffer" werden „Funde", und kein Satz klemmt seinen zweiten Gedanken mehr zwischen zwei
Gedankenstriche.

**Was zu tun ist:** Nichts. Es fehlen noch die Einstellungen und die allgemeinen Texte,
Fehlermeldungen zum Beispiel.


### Added

* **i18n:** the basket and the collection speak from behind the counter ([b934730](https://github.com/misterhonk/fidelity/commit/b93473023caa4920e422c25e1ad5ed0eb3dd5190))

## [0.96.0](https://github.com/misterhonk/fidelity/compare/v0.95.0...v0.96.0) (2026-09-17)

**Die Startseite, der Dig und jeder Grund an einem Fund sprechen jetzt vom Tresen aus.**

Die zweite Portion der neuen Stimme, in beiden Sprachen geschrieben statt übersetzt. Die
Begründungssätze sind das Herz der App, und sie klingen jetzt so: „Steht auf deiner Wantlist,
und zwar ganz oben." „Wuppdeck ist Robag Wruhme. Du hast 3 Platten von Robag Wruhme, diese
nicht." „Kompakt sammelst du mit Absicht: 14 Platten, dreimal so viel wie erwartet." Kein
Gedankenstrich mehr als Satzbau, keine App, die über sich selbst redet.

Der Dig sagt, was er tut: „Graben bei fatplastics", „12 von 19.864 durch", „Funde" statt
„Treffer", ein „tiefer Dig" statt „Tiefenscan". Fehler sagen, was als Nächstes passiert:
„Discogs bittet um eine Pause. In etwa 30 s machen wir weiter, genau da, wo wir waren." Wo
vorher „der Horizont" stand, stehen jetzt deine Künstler und Labels.

**Was zu tun ist:** Nichts. Als Nächstes kommen Korb, Sammlung, Wantlist und Einstellungen dran.


### Added

* **i18n:** the start, the reasons and the dig speak from behind the counter ([a877d1d](https://github.com/misterhonk/fidelity/commit/a877d1d82130326b16d3d716aeee0f6e5b3735d1))

## [0.95.0](https://github.com/misterhonk/fidelity/compare/v0.94.0...v0.95.0) (2026-09-17)

**Fidelity spricht jetzt wie der Mensch hinterm Tresen. Erst mal auf zwei Bildschirmen.**

Das Produktkonzept sagt seit dem ersten Tag, wer Fidelity ist: die Person hinterm Tresen, die
dein Regal kennt und dir die nächsten Platten zusammensucht. Die Texte klangen bisher wie ein
sorgfältiger Ingenieur, der nichts Falsches sagen will. Ab jetzt reden wir mit dir, nicht über
uns: du und wir, kurze Sätze, keine Gedankenstrich-Ketten, und wo wir etwas nicht wissen, steht
„wissen wir nicht". Die Wörter des Ladens bleiben, die Wörter der Technik verschwinden aus den
Sätzen. Das Stilbuch dazu liegt in den Docs, ein Test passt auf, dass es so bleibt.

Den Anfang machen der Willkommen-Bildschirm und die Läden, in beiden Sprachen neu geschrieben.
Ein paar Wörter, die Knöpfe sind, haben sich dabei geändert: Aus „ausblenden" wird „weglegen"
und „wieder hervorholen", aus dem „Rundgang" die „Runde", aus „Listings" in Sätzen „Angebote".
„Beobachten" bleibt. Die übrigen Bildschirme folgen Stück für Stück.

**Was zu tun ist:** Nichts. Wer die Läden-Seite auf Deutsch liest, hört den Unterschied sofort.


### Added

* **i18n:** the voice, with the welcome and the shops in it ([7e9d459](https://github.com/misterhonk/fidelity/commit/7e9d459659e6d2eafc90b524ecf5606c3b2a9912))

## [0.94.0](https://github.com/misterhonk/fidelity/compare/v0.93.0...v0.94.0) (2026-09-16)

**Der Rundgang wird eine Zeile, die Läden-Seite wird schneller und lockerer.**

Wer den Rundgang einmal gelaufen war, bekam beim nächsten Besuch zehn Zeilen quer über den
Bildschirm, acht davon „nichts für dich". Jetzt steht da eine Zeile: wie viele Läden, wie
lange, der Knopf, und das letzte Ergebnis als „1 Treffer · 6 ohne Neues · 2 übersprungen".
Die Treffer werden aufgezählt, der Rest steckt in einem Klapp.

Jede Zeile in der Liste trägt zwei Wörter mehr: „mehr Treffer" oder „weniger Treffer",
„günstiger" oder „teurer", jeweils gemessen an deinen anderen Läden. Im Profil zeigen
Passung und Preislage dasselbe als Balken mit einem Strich für den Median der anderen.
Ein Gerät ohne Läden bekommt fünf zum Anfangen, alle groß, gut bewertet und geprüft.

Unter der Haube holt die Seite alles mit einer Nachricht statt sechs nacheinander, die
Datenbank hat zwei neue Indexe, damit das Profil eines Ladens nicht mehr deine ganze
Sammlung durchliest, und der Hub wird erst nach dem Zeichnen gefragt. Die deutschen Texte
der Läden-Seite sind neu geschrieben: kürzere Sätze, weniger Gedankenstriche.

**Was zu tun ist:** Nichts. Die Datenbank hebt sich beim ersten Öffnen selbst auf
Stand 15, das dauert keinen Wimpernschlag.


### Added

* **dealers:** one call, two indexes, four components ([c8d9aa7](https://github.com/misterhonk/fidelity/commit/c8d9aa76785bc299229f12317124adb84a7dd293))

## [0.93.0](https://github.com/misterhonk/fidelity/compare/v0.92.0...v0.93.0) (2026-09-16)

**Discogs nennt das Porto doch – und Fidelity liest es jetzt.**

Ein Jahr lang galt: Discogs rechnet Versandkosten nur im eigenen Warenkorb aus, die API
schweigt. Das stimmte nur ohne Token. Heute gemessen, mit Token, auf einem echten Konto: das
einzelne Angebot trägt das Porto für genau diese eine Platte an deine Adresse, umgerechnet in
deine Währung, und dazu die exakte Zahl des Verkäufers in seiner Währung – „£12.00" bei einem
britischen Laden, „14,11 €" für dich.

Was das ändert: Wer ein Angebot in den Warenkorb einfügt oder den Korb auffrischt, bekommt
diese Zahl an die Zeile. Ein Korb mit einer Platte rechnet damit, als Quelle steht „von Discogs
für diese Platte genannt". Bei zwei oder mehr Platten bleibt die Staffel des Ladens zuständig,
Discogs' Zahl steht daneben als Boden, unter den keine Staffel fallen darf. Sagt Discogs, dass
ein Laden nicht an deine Adresse liefert, steht auch das da. Die Versand-Plate im Ladenprofil
führt mit derselben Zahl, solange eine frische Korbzeile sie trägt – sechs Stunden, wie der
Preis daneben.

Nebenbei lernt jeder Dig jetzt Mindestbestellwert und Zahlungsweise des Ladens aus den
Zeilen, die er ohnehin liest.

**Was zu tun ist:** Nichts. Zeilen von früher bekommen die Zahl beim nächsten „Preise
auffrischen" im Warenkorb.


### Added

* **basket:** postage as Discogs names it, one listing at a time ([091a5d0](https://github.com/misterhonk/fidelity/commit/091a5d047f1bb8e536a525b58e2ad256e4ab8c01))

## [0.92.0](https://github.com/misterhonk/fidelity/compare/v0.91.3...v0.92.0) (2026-09-16)

**Der Laden stellt sich vor, wie ein Käufer fragt.**

Das Profil eines Ladens war ein Absatz Zahlen und eine Reihe gleich schwerer Knöpfe. Jetzt
beginnt es mit einem Kopf: Name, Zeichen, und darunter die Vertrauenszeile mit der Zahl vor
dem Prozent – „7.680 Bewertungen · 99,9 %", seit wann der Laden bei Discogs ist, wie groß er
ist, woher er versendet, wann du zuletzt gegraben hast. Ein gesperrter Laden sagt das als
Erstes. Genau ein Knopf ist gefüllt, das Graben; Beobachten, der Laden bei Discogs und
Ausblenden tragen ihr Wort neben dem Zeichen. Wer ausblendet, bekommt unten links die eine
Zeile zurück: „Plattenkiste ausgeblendet. Rückgängig".

Darunter Plates in der Reihenfolge der Käuferfragen: Passung, Versand, Preislage, aus deinem
Regal, Sortiment, Bewegung, deine Käufe. Jede Erklärung ist ein Klapp statt eines Satzes.
Versand nennt die günstigste bekannte Stufe und ihre Quelle – oder sagt, dass noch nichts
erfasst ist, und zeigt auf den Warenkorb. Bewegung nennt, was seit dem letzten Blick
dazukam, das neueste Angebot und die Push-Option.

Die Liste: Gründe als Plate-Wörter statt Chips, das Land als zwei Buchstaben, die Sortierung
als Plate-Reiter, an jedem Herkunfts-Chip die Zahl, die er übrig ließe. Am Schreibtisch
wandern j und k durch die Läden, auf dem Telefon hat das Sheet Pfeile zum Nachbarn. Die
Suche über Bestellungen und Freunde ist zu ihrem Schalter in die Einstellungen gezogen;
eine importierte Bestellung setzt ihren Verkäufer von selbst auf die Liste.

**Was zu tun ist:** Nichts. Beim ersten Öffnen eines Ladens von früher holt Fidelity
einmal das Profil nach; ab dem zweiten Öffnen stehen Jahr und Bewertungen in der Kopfzeile.


### Added

* **dealers:** the masthead and the plates ([aaab4ef](https://github.com/misterhonk/fidelity/commit/aaab4ef1ce3a849d9a794de7d753013732bacef5))

## [0.91.3](https://github.com/misterhonk/fidelity/compare/v0.91.2...v0.91.3) (2026-09-16)

**Das App-Image für das Homelab, mit der Schranke aus 0.91.2.**

0.91.2 hat die Content-Security-Policy auf die Website gebracht, das Docker-Image der App aber
nicht gebaut bekommen: die neue nginx-Konfiguration lag außerhalb dessen, was der Build sehen
durfte. Jetzt sieht er sie. Wer den Hub und die App selbst betreibt, bekommt beides mit dem
nächsten Pull.

**Was zu tun ist:** Nichts.


### Fixed

* **deploy:** the app image finds this build's nginx.conf ([c5df70a](https://github.com/misterhonk/fidelity/commit/c5df70a57c3b3c34e10971e9a40070e9c23243d1))

## [0.91.2](https://github.com/misterhonk/fidelity/compare/v0.91.1...v0.91.2) (2026-09-16)

**Eine Schranke im Browser, die seit M6 versprochen war.**

Die Seite schickt jetzt eine Content-Security-Policy mit: nur Skripte dieses Builds, Bilder nur
von Discogs, Verbindungen nur über https. Selbst wenn fremder Code je in die Seite käme, dürfte
er den Token nirgendwohin schicken. Für dich ändert sich nichts Sichtbares.

Und der Hub prüft strenger, was ihm über Läden gemeldet wird: nur Discogs-Namen, nur Bilder von
Discogs, keine Meldung aus der Zukunft, und auch mit dem geteilten Secret nicht beliebig viele.

**Was zu tun ist:** Nichts. Wer den Hub selbst betreibt, zieht das neue Image.


### Fixed

* **hub:** a shop's path is a username, a reading cannot come from the future, the secret door has a ceiling ([0738d51](https://github.com/misterhonk/fidelity/commit/0738d51680d581ade8af765e9c0bf3819ab2cdf0))
* **pwa:** a Content-Security-Policy computed from the build, and the hub's answers held to bounds ([08579f3](https://github.com/misterhonk/fidelity/commit/08579f36a949c8a21faae7a41c94fd5dbeb6ed47))

## [0.91.1](https://github.com/misterhonk/fidelity/compare/v0.91.0...v0.91.1) (2026-09-16)

**Zwei Dinge, die die Demo-Sammlung beim dritten Rundgang gezeigt hat.**

Ein Dig, der fertig war und dann seine sechs Stunden hinter sich hatte, stand auf der
Startseite als „unterbrochen – 2.871 von 2.871 waren durch". Abgelaufen ist nicht
abgebrochen; der Satz kommt nur noch, wenn ein Scan wirklich stehen geblieben ist.

Und unter Konto stand „Belegt 3.898 MB" für sechsundsechzig Platten. Das waren keine
Bytes: Chrome verbucht jedes gecachte Cover mit rund sieben Megabyte, weil die Bilder von
Discogs ohne CORS-Kopf kommen. Der Cover-Cache hält jetzt dreihundert statt sechstausend,
und die Zeile sagt, was wirklich da ist — „6 MB Daten · 300 Cover im Cache".

**Was zu tun ist:** Nichts. Der Cache räumt sich beim nächsten Öffnen selbst auf.


### Fixed

* **dig:** a dig that finished and then expired is not "interrupted" ([6b16441](https://github.com/misterhonk/fidelity/commit/6b16441e018164b849ca63fc23baff68f627021a))
* **pwa:** the cover cache holds three hundred, and the settings tell data and cache apart ([440f112](https://github.com/misterhonk/fidelity/commit/440f11272188592f04e81d2c865f5e3df8970fe4))

## [0.91.0](https://github.com/misterhonk/fidelity/compare/v0.90.2...v0.91.0) (2026-09-16)

**Ein Fach darf jetzt enden, wo du sagst — und der Rest verteilt sich darum herum.**

Das stand seit M27.3 offen, mit einem guten Einwand: „Eine Regel schlägt vor, und eine von
Hand verschobene Grenze wäre eine zweite Regel." Das stimmt nur, wenn eine Regel eine Sache
ist. Sie sind **zwei**: Eine Regel *ordnet* die Platten und sie *teilt* sie auf Fächer auf.
Ein gesetztes Ende übernimmt nur das Teilen. Die Reihenfolge bleibt immer die der Regel —
deshalb kann ein Ende nie eine Platte aus der Ordnung bringen, und es gibt keine zweite
Regel, mit der sich die erste streiten könnte.

Gesagt wird es durch Antippen, nie getippt: Das Fach fragt „welche Platte soll hier die
letzte sein", und die Hüllen antworten. Damit man das sehen kann, listet ein Fach seine
Platten jetzt **in der Reihenfolge der Regel** statt nach Titel — was ohnehin das ist, was
wirklich im Fach steht.

An einer echten Sammlung gemessen, Kallax 2×2, 66 Platten: Aus `A–C`/`C–J`/`J–M`/`N–Y` mit
17/17/16/16 wird nach einem Ende hinter Autechre ein Fach **`A`** mit 6 — alle A-Künstler
beisammen — und die anderen drei teilen sich die restlichen 60 zu je 20. Ein Ende legt eine
Grenze fest und friert nicht die ganze Wand ein.

Die Wand markiert ein von Hand gesetztes Ende gepunktet, denn beim nächsten „Einsortieren"
wandert eine gezählte Grenze und eine gesetzte nicht. Eine andere Regel gibt alle Enden
wieder frei — das sagt der Schirm vorher, nicht hinterher.


### Added

* **collection:** the end of a compartment, set by hand ([fb5141c](https://github.com/misterhonk/fidelity/commit/fb5141ce2be45aba55c7a0dfe2e028904e8c14e5))

## [0.90.2](https://github.com/misterhonk/fidelity/compare/v0.90.1...v0.90.2) (2026-09-16)

**Der Worker startet mit der Hälfte an Code: 39,5 kB → 20,3 kB.**

Zod war 18,9 kB davon — und im Start, weil `worker/auth.ts` zwei Antwort-Schemas oben in
der Datei benannte. Das Modul ist der Eingang, also wird alles, was dort oben steht,
bezahlt, bevor die erste Nachricht beantwortet ist. Beide Stellen liegen in einer
Anmeldung, die gleich 2,4 Sekunden für zwei getaktete Discogs-Anfragen ausgibt; dort
nachgeladen fällt es nicht auf.

Die Obergrenze geht mit runter, von 40 auf 25 kB — das ist der wichtigere Teil. Eine Grenze
bei 40 über einem Worker von 20 hält nichts auf: Zod könnte morgen durch irgendeinen
statischen Import zurückkommen, und der Build bliebe grün.

Zu sehen ist davon nichts. Der Worker lädt neben dem ersten Bild, nicht davor.


### Changed

* the worker starts without Zod, and the ceiling comes down ([6e2c99e](https://github.com/misterhonk/fidelity/commit/6e2c99e31f7405504d457cf356bc0df4f38e1bd5))

## [0.90.1](https://github.com/misterhonk/fidelity/compare/v0.90.0...v0.90.1) (2026-09-16)

**Ein geteilter Dig-Link mit `?dicht=kiste` öffnet weiterhin die Kiste — geschrieben wird
ab jetzt `?density=crate`.**

ADR-010 sagt: Adressen sind englisch. Auf dem Dig-Schirm war jede Ansichts-Einstellung das
auch — `sig`, `sort`, `dir`, `q`, `upto` — nur die Dichte nicht, mit einem Kommentar
daneben, der das feststellte statt es zu ändern. Gelesen werden die deutschen Wörter für
immer: Die Adresse eines Digs ist das, was man sich schickt, und seit `?find=` zeigt ein
Link auf eine einzelne Platte.

Dazu die sechs Zeichen, die Lucide nicht hat: `platte`, `huelle`, `kiste`, `nadel` und
`regal` hießen so in jeder Vorlage und heißen jetzt `record`, `sleeve`, `crate`, `stylus`,
`shelf`. Nichts davon ist auf dem Schirm zu sehen — es ist dieselbe Zeichnung.


### Fixed

* **ui:** the icon set and the last German address, in English ([45999d6](https://github.com/misterhonk/fidelity/commit/45999d6f9b72d05a6c6481a631c134dd67622da2))


### Changed

* **i18n:** the identifiers ADR-010 never reached, and a guard for them ([01fac54](https://github.com/misterhonk/fidelity/commit/01fac54218a74edcaf40a2df61968dbe94c2803c))

## [0.90.0](https://github.com/misterhonk/fidelity/compare/v0.89.0...v0.90.0) (2026-09-16)

**Die Wantlist lässt sich jetzt armweise aufräumen — und das Zurücknehmen kostet nichts.**

„Auswählen" gibt es im Regal seit M27.5; auf der Wantlist fehlte es, also ging der Weg von
der Liste, die am schnellsten veraltet, über ein Blatt pro Platte. Eine zugeklappte Zeile ist
ein **Album**: ein Haken kann vier Pressungen meinen, und der Knopf zählt deshalb Wünsche und
nicht Hüllen — sonst verspricht er zwei und nimmt sechs. „Alle" nimmt die ganze Antwort, nicht
die sechzig, die gerade gezeichnet sind.

Das Zurücknehmen ist in den ersten Sekunden gratis: Die Entfernung wird erst lokal
geschrieben und wartet in der Outbox, Discogs weiß also noch nichts davon — rückgängig heißt
dann, den wartenden Auftrag wegzuwerfen. Erst wenn er schon gelaufen ist, wird die Platte
drüben neu angefragt, und nur dann sagt die Zeile das auch.


### Added

* **collection:** the wantlist, an armful at a time ([73c3aff](https://github.com/misterhonk/fidelity/commit/73c3aff87c96c35d8bbcd1174ab73f4b361e4ae1))

## [0.89.0](https://github.com/misterhonk/fidelity/compare/v0.88.0...v0.89.0) (2026-09-14)

**Ein Dig, der langsam wird, sagt jetzt warum — auch wenn es nicht an Discogs liegt.**

Ein Tab im Hintergrund bekommt seine Timer vom Browser gedrosselt, und der Takt eines Digs
besteht aus Timern. Aus vier Minuten wird dann eine Stunde, und an einem Balken, der sich
einmal pro Minute bewegt, sieht man das nicht. Die Seite misst deshalb, was tatsächlich
rausgeht: bricht das ein, ohne dass Discogs um eine Pause gebeten hat, steht die gemessene
Zahl da und daneben die wahrscheinliche Ursache. Und der Satz vor dem Dig sagt es gleich mit:
„Dauert etwa vier Minuten – mit diesem Tab im Vordergrund."

Nachgetragen aus 0.88.0, wo die Zeile im Changelog fehlte: **die Abdeckungszeile zählt
Platten statt gelesener Seitenzeilen.** „20.000 von 19.864 gescannt (100 %)" war keine
Aussage, die stimmen konnte — ein Laden wird von beiden Enden gelaufen, die Mitte kommt
zweimal zurück.


### Added

* **dig:** when the lane is not ours, the screen says so ([7377207](https://github.com/misterhonk/fidelity/commit/7377207cdc4f18ee461835ac3b1267903d4a29c0))

## [0.88.0](https://github.com/misterhonk/fidelity/compare/v0.87.0...v0.88.0) (2026-09-14)

**Wenn Discogs bremst, steht das jetzt auf dem Bildschirm.**

Ein sehr großer Laden braucht zweihundert Anfragen über vier Minuten und trifft dabei
irgendwann auf Discogs' Limit. Ein Browser sieht diese Absage nie — sie kommt ohne
CORS-Header, `fetch()` lehnt einfach ab — und Fidelity macht das Richtige: es wartet das
Fenster ab und läuft weiter. Nur sagte das niemand, der Balken stand still, und es sah aus,
als ginge der Laden nicht zu diggen. Jetzt steht dort, wie lange noch, und dass nichts
verloren geht.

Dazu zwei Kleinigkeiten, die beide aus dem kommen, was die App längst weiß: **der Laden bei
Discogs** ist aus dem Profil einen Tipp entfernt — dort steht, was kein Sortiment verrät,
Porto in Prosa, Urlaubshinweise, Rücknahme —, und der Preflight sagt **„weiterhin 2.881 im
Angebot, dieselbe Zahl wie beim letzten Dig"**, wenn sich nichts bewegt hat. Das kostet keine
einzige Anfrage und spart im Zweifel den ganzen Dig.


### Added

* **dealers:** the shop at Discogs, and the dig nobody has to run ([c52cee9](https://github.com/misterhonk/fidelity/commit/c52cee9dd23e7b9ef077540c8919041d3cf44285))
* **discogs:** waiting is a state, not a silence ([fa2d414](https://github.com/misterhonk/fidelity/commit/fa2d41481279d3d01a69796a591e7bc50aaebe1c))

## [0.87.0](https://github.com/misterhonk/fidelity/compare/v0.86.0...v0.87.0) (2026-09-14)

**Der Preis lässt sich jetzt von günstig nach teuer sortieren — oder anders herum.**

Bis hierher hatte jede Sortierung genau eine Richtung: der Pfeil steckte im Wort. Jetzt nimmt
eine Taste beim Auswählen ihre eigene Richtung, und nochmal gedrückt dreht sie sie um — so,
wie das Regal es schon macht. Der Spaltenkopf in der kompakten Dichte tut dasselbe.

Was dabei nicht kippt: Platten, deren Preis nach sechs Stunden verschwunden ist, bleiben von
**beiden** Enden hinten. Die Richtung dreht die Werte, nicht die Leerstellen.

Und die Leiste über der Liste sieht im Dig jetzt aus wie im Regal: ein Akzent-Strich unter
dem, was gilt, statt einer getönten Pille — und ohne das Wort „Sortieren" davor, das die
andere Seite auch nie hatte.


### Added

* **dig:** one bar for both lists, and an ordering that turns round ([919a0e7](https://github.com/misterhonk/fidelity/commit/919a0e7c00e93a9a30f88788300e1a67408a37fd))

## [0.86.0](https://github.com/misterhonk/fidelity/compare/v0.85.0...v0.86.0) (2026-09-14)

**Die kompakte Dichte bekommt ihre Spaltennamen.**

Sie war seit jeher eine Tabelle — Cover, Score, Platte, Preis — mit unbenannten Spalten, von
denen sich keine dort sortieren ließ, wo man hinsieht. Der Kopf steht jetzt da, klebend unter
der Filterleiste, weil er dreihundert Zeilen später noch da sein muss. Die Namen tragen
dieselben Pfeile wie die Leiste darüber, weil sie dieselben Sortierungen auswählen: ein
zweiter Weg dorthin, wo das Auge ohnehin ist — kein zweiter Mechanismus.


### Added

* **dig:** the compact density gets its column names back ([a17a500](https://github.com/misterhonk/fidelity/commit/a17a500a585ee38ab70a1f22c2b5382f512e78ee))

## [0.85.0](https://github.com/misterhonk/fidelity/compare/v0.84.0...v0.85.0) (2026-09-14)

**`j` und `k` gehen durch die Funde, `/` springt in den Filter.**

Die zwei Gesten aus jedem Mailprogramm und jedem Ticketsystem. In einem offenen Blatt
gegen dieselbe Reihenfolge, die auch die Pfeile benutzen; ohne offenes Blatt heißt `j`
„oben anfangen". Im Filter ist `j` wieder der Buchstabe j — nicht, während jemand tippt,
und nicht mit gehaltener Modifikatortaste.

Dabei fiel ein Fehler auf: Weiterblättern ersetzt jetzt den History-Eintrag, statt jeden
Schritt zu pushen. „Zurück" schließt damit das Blatt, statt die Platten rückwärts
durchzugehen.


### Added

* **dig:** j and k walk the list, / jumps into the filter ([619f363](https://github.com/misterhonk/fidelity/commit/619f363696753855ec2977adfe9639859103ce22))

## [0.84.0](https://github.com/misterhonk/fidelity/compare/v0.83.0...v0.84.0) (2026-09-14)

**„Zurück" schließt jetzt das Blatt, statt den Dig zu verlassen.**

Der offene Fund steht in der Adresse. Drei Dinge folgen daraus: ein Reload behält die Platte
offen — das Blatt war bisher das eine auf einem Dig, das man durch Neuladen verlieren konnte
—, ein Link kann auf einen Fund zeigen statt nur auf den Dig, und auf dem Telefon tut die
Zurück-Geste das, was sie überall sonst tut. Bisher verließ sie die Seite; wer kurz auf eine
Platte schaute und zurückwischte, verlor die Liste und ihre Scrollposition gleich mit.


### Added

* **dig:** the open find stands in the address ([8164cd9](https://github.com/misterhonk/fidelity/commit/8164cd93ff6e1adc67ad8c8df36c9e116a827dc3))

## [0.83.0](https://github.com/misterhonk/fidelity/compare/v0.82.0...v0.83.0) (2026-09-14)

**Die Fundliste lässt sich jetzt durchblättern wie eine Kiste.**

Eine Karte mit großem Cover ist auf dem Telefon ein Bildschirm pro Platte — zweihundert Funde
sind dann zweihundert Wischer. Die neue Dichte „Kiste" zeigt stattdessen Hüllen, zwei
nebeneinander auf dem Telefon und bis zu sechs am Schreibtisch, mit Titel, Interpret und
Preis darunter. Der Score fehlt mit Absicht: eine Zahl wägt man ab, und dafür sind die
anderen beiden Dichten da. Die Kiste ist dafür, dass eine Hülle einen anhält.

„Ausführlich" bleibt die Vorgabe — wer eine Liste zum ersten Mal sieht, soll lesen, *warum*
etwas darin steht. Die Top Five behalten ihre Karten in jeder Dichte.


### Added

* **dig:** a crate to flip through ([b22c8fc](https://github.com/misterhonk/fidelity/commit/b22c8fcb91344604f6fe3d823a30fdd80f744ef8))

## [0.82.0](https://github.com/misterhonk/fidelity/compare/v0.81.0...v0.82.0) (2026-09-14)

**Eine Platte sieht jetzt überall gleich aus — und die Wantlist öffnet endlich im Haus statt
bei Discogs.**

Der Kopf jedes Blattes ist dasselbe Kopfstück: die Hülle groß, der Interpret in der
Textschrift, der Titel in der Display-Schrift, die Fakten in Mono. Drei Stimmen, damit das
Auge sortiert, ohne zu lesen. Die Farbe der Hülle liegt verwaschen dahinter, vom oberen Rand
an. Vorher waren es drei Entwürfe für dieselbe Sache: das Blatt eines Fundes hatte eine graue
Box, das Regal eine Wertetabelle, und die Wantlist einen Link nach draußen.

Die Tabelle im Regal behält, wofür eine Tabelle hier gut ist: was von **deinem Exemplar**
gilt — Bewertung, Ordner, Zugang. Interpret und Label führen weiter zurück in dein Regal.

Eine gesuchte Platte hat jetzt ihr eigenes Blatt, mit dem, was nur dort wahr ist: deine
Notiz zur Pressung und wie sehr du sie willst. Trackliste, Credits und Hörproben kommen mit.

Dazu drei Kleinigkeiten, die lange fällig waren: **„Mit Porto"** steht im Angebot (und nur,
wenn es sich vom Preis unterscheidet), der **Puls** steht auf dem Telefon neben dem
Scan-Balken statt nur in den Einstellungen, und lange Listen überspringen, was weit außerhalb
des Bildschirms liegt.

Und wenn ein Fund älter als sechs Stunden ist, lässt sich **genau diese eine Platte** neu
erfragen, ohne das Blatt zu verlassen: eine Anfrage statt einer pro Fund. Die Zeile trägt
danach ihre eigenen sechs Stunden — der Rest der Liste bleibt so alt, wie er ist.


### Added

* **collection:** a record you want opens like a record ([dae76f1](https://github.com/misterhonk/fidelity/commit/dae76f1d25d26fc0b40e76be812e33258f97f31a))
* **dig:** the record gets a masthead, and its price can be asked for again ([7dbd897](https://github.com/misterhonk/fidelity/commit/7dbd897a3d7ae1b3b4c70dc71269edbb56dd93ed))
* **ui:** three gaps the concepts named and the code had not closed ([ed832af](https://github.com/misterhonk/fidelity/commit/ed832af866663255340876039790c3a7064127a0))


### Changed

* **ui:** one head for a record, wherever it is opened ([df6401f](https://github.com/misterhonk/fidelity/commit/df6401f4daca071baeebcc31d6e76614d1fac180))

## [0.81.0](https://github.com/misterhonk/fidelity/compare/v0.80.1...v0.81.0) (2026-09-14)

**Auch im eigenen Regal führen jetzt zwei Pfeile von einer Platte zur nächsten.**

Durch die eigene Sammlung zu gehen ist dieselbe Bewegung wie durch eine Fundliste zu gehen —
und es standen dieselben drei Schritte im Weg: schließen, zurückscrollen, die Zeile
wiederfinden. Die Pfeile neben dem Schließen-Kreuz begehen die Liste so, wie sie auf dem
Bildschirm steht: gefiltert, sortiert, und so weit, wie du sie hast laden lassen. Die
Pfeiltasten tun dasselbe, wo gerade niemand tippt.

Die Wand und die Startseite öffnen eine Platte aus etwas heraus, das keine Liste zum
Herunterlesen ist. Dort gibt es entsprechend keine Pfeile.


### Added

* **collection:** the shelf walks too ([03b10b4](https://github.com/misterhonk/fidelity/commit/03b10b4050da25da9f2d5f9fbf3d3074bd7c96be))

## [0.80.1](https://github.com/misterhonk/fidelity/compare/v0.80.0...v0.80.1) (2026-09-14)

**Zwei Anfragen weniger, ohne dass irgendwo etwas gespeichert wird, das altern könnte.**

Der Cover-Durchgang holt `/releases/{id}` für das, was gerade auf dem Schirm ist. Auf die
Karte zu tippen, deren Bild noch nicht da ist, fragte bisher nach genau der Platte, die schon
in der Schlange stand — zwei Anfragen für einen Body, aus einem Budget von sechzig pro
Minute. Jetzt steigt der zweite Aufrufer beim ersten ein. Das ist ausdrücklich **kein**
Zwischenspeicher: eine fertige Anfrage ist weg, ausgeliefert wird nie aus einer fertigen, und
die Sechs-Stunden-Regel bleibt unberührt, weil es gar kein Alter gibt.

Und wer mit den Pfeilen durch eine Fundliste geht, wartet nach dem ersten Pfeil nicht mehr:
die nächste Platte wird nachgeschlagen, während die aktuelle gelesen wird. Nach dem ersten
Pfeil, nicht davor — eine Platte zu öffnen ist kein Beleg dafür, dass jemand eine zweite
will. Und nie weiter als eine.


### Changed

* **dig:** reading ahead, once somebody is reading along ([639f693](https://github.com/misterhonk/fidelity/commit/639f693604b2c7c56145c33f5c6d9b9e60ce304b))
* **discogs:** one answer per address, however many are asking ([7d75055](https://github.com/misterhonk/fidelity/commit/7d75055da4a48ba1dd8adc5ae6030391a621234c))

## [0.80.0](https://github.com/misterhonk/fidelity/compare/v0.79.0...v0.80.0) (2026-09-14)

**Auf dem Telefon öffnet sich ein Laden jetzt über der Liste, nicht drei Bildschirme
darunter.**

Auf einem breiten Schirm stand das Profil schon neben der Liste. Gestapelt auf einem Telefon
lag es unter einem Dutzend Zeilen — und damit auch „Laden merken", „Nochmal graben" und
„Ausblenden", also genau die drei Dinge, für die man einen Laden aufmacht. Jetzt ist es ein
Blatt: es öffnet über der Liste, es ist der ganze Bildschirm, und Schließen setzt dich genau
dorthin zurück, wo du getippt hast.

Dazu öffnet sich der erste Laden auf dem Telefon nicht mehr von selbst. Das hieß vorher:
ankommen auf einem Bildschirm, dessen erste Handlung ist, sich selbst zuzudecken. Ein Laden,
nach dem du gefragt hast — ein geteilter Link, ein Tipp auf der Startseite — öffnet
unverändert.


### Added

* **dealers:** on a phone the open shop is a sheet ([00d61c5](https://github.com/misterhonk/fidelity/commit/00d61c511ed9eb0df272c30b4d58e55116a0bb5f))

## [0.79.0](https://github.com/misterhonk/fidelity/compare/v0.78.0...v0.79.0) (2026-09-14)

**Ein Fund bedeutet etwas neben seinen Nachbarn — also trägt das Blatt die Liste jetzt mit
sich.**

Zwei Pfeile und „3 von 128" neben dem Schließen-Kreuz, und die Pfeiltasten tun dasselbe, wo
gerade niemand tippt. Es geht durch die Liste genau so, wie sie hinter dem Blatt steht: Top
Five zuerst, dann die lange, gefiltert und sortiert und dort abgeschnitten, wo du sie
abgeschnitten hast. Vergleichen hieß vorher: schließen, zurückscrollen, die Zeile
wiederfinden, öffnen — und auf einer langen Liste ist die Zeile schwer wiederzufinden.

Dazu faltet sich der Kopf der Dig-Seite zusammen, sobald ein Ergebnis darunter steht. Der
Titel mit seinem Versprechen, das Feld, die bekannten Läden, die gelaufenen Digs: das ist
alles die Frage, und sie war auf dem Telefon der größte Teil eines Bildschirms vor der
Liste, für die es die Seite gibt. Jetzt ist sie eine Zeile — „Ein anderer Laden, oder ein
früherer Dig" — und ohne Ergebnis ändert sich nichts, denn dann ist die Frage der
Bildschirm.

Und der Puls neben den Einstellungen sagt nicht mehr nur, was dieses Gerät ausgegeben hat,
sondern was der nächste Schritt brächte: ohne Token die halbe Decke, mit Token und ohne
Katalog genau die Horizont-Anfragen, die ein Katalog übernommen hätte. Eine Zeile, nur wo
die eigenen Zahlen den Fall machen, und nichts, wenn beides steht.

Unter der Haube ist die Testsuite von zehn Minuten auf knapp drei gefallen — acht Runner
statt einem, Browser im Image statt im Download, und eine Wartestelle im Seed, die auf das
Stillwerden des Netzes wartete statt darauf, dass ein Bildschirm steht.


### Added

* **dig:** the question steps aside once the answer is there ([3719598](https://github.com/misterhonk/fidelity/commit/371959888ea0aebd783d66cf5b2e3095d955c9d3))
* **ui:** the list can be walked from inside the sheet ([afffaba](https://github.com/misterhonk/fidelity/commit/afffabacfdea6992678968b92343958147df5d3b))
* **ui:** the next rung, worked out from what actually happened ([a18e7ee](https://github.com/misterhonk/fidelity/commit/a18e7ee6a3fdf610f39e36b6ba241b14386ca22d))


### Fixed

* **ui:** the sheet's foot sits on the edge, in one row, with two symbols ([cc6ce0b](https://github.com/misterhonk/fidelity/commit/cc6ce0baa9d0a5102f2dd59b512ed570aed66054))


### Changed

* eight shards ([1964942](https://github.com/misterhonk/fidelity/commit/1964942dcb8dc789bf2ffc9b8d03195a053ccba6))
* no apt on a cache hit ([1cf4b49](https://github.com/misterhonk/fidelity/commit/1cf4b494852fd96cc519e00d75393d7312bbe230))
* six runners, four workers each ([ca6ab71](https://github.com/misterhonk/fidelity/commit/ca6ab710058c88da1f3e0fb7780fddb7adf2af33))
* the browsers come with the image ([8bec04f](https://github.com/misterhonk/fidelity/commit/8bec04f6dcaaf20f20c9a23e7701f5d7de6ba53f))
* the suite spent three quarters of every seed waiting for nothing ([ce6880a](https://github.com/misterhonk/fidelity/commit/ce6880aaf204179624ebf24990ae5a9f24a6f24a))

## [0.78.0](https://github.com/misterhonk/fidelity/compare/v0.77.0...v0.78.0) (2026-09-14)

**Neben den Einstellungen steht jetzt ein feiner Strich, der zeigt, was Fidelity gerade bei
Discogs anfragt — und was Katalog und Hub ihm abgenommen haben.**

Discogs erlaubt 60 Anfragen pro Minute je Anschluss. Das ist ein Tempo, kein Vorrat: es geht
nichts aus, es gibt kein Tageslimit, und Dinge dauern eben. Der Strich zeigt darum keinen
Tankfüllstand, sondern einen Puls — ein Strich je Sekunde der letzten Minute, gefüllt wo eine
Anfrage rausging. **Hohl dagegen, wo dein Katalog oder dein Hub geantwortet hat.** Die beiden
sind der Grund, warum die Linie ruhig bleibt, und bisher konnte man ihnen nicht beim Arbeiten
zusehen. Aufgeklappt steht da, was diese Sitzung gekostet hat, wonach aufgeteilt, und wie
viele Anfragen dir abgenommen wurden.

In Ruhe ist es ein Haarstrich ohne Zahl. Auf dem Telefon ist es gar nicht da — die Zahlen
dafür stehen ohnehin in den Einstellungen.

**Eine Platte kostet nur noch eine Anfrage statt zwei.** Cover und Details kamen von derselben
Adresse, wurden aber getrennt geholt. Jetzt legt das, was zuerst fragt, beides ab — eine
Liste, die ihre Cover gezeichnet hat, hat damit jede Trackliste und jede Auslaufrille dahinter
schon bezahlt.

**Auf dem Telefon bleibt „In den Korb" am unteren Rand kleben**, statt unter acht Abschnitten
zu verschwinden.

Bei den Läden: der Rundgang steht wieder über der Liste statt an ihrem Fuß, jeder Laden hat
sein Logo, und die Liste lässt sich sortieren — nach Trefferquote, zuletzt gegraben, Größe
oder Name. Dazu zwei Gruppen, wie man tatsächlich über seine Läden denkt: **deine Läden**
(beobachtet, gekauft, selbst eingetragen) und **weitere**. Und beim Öffnen stehen vier graue
Zeilen da, statt dass die Seite springt, sobald die echten ankommen.

**Was zu tun ist:** Nichts.


### Added

* **dealers:** the round back on top, and a shop with a face ([e417bb6](https://github.com/misterhonk/fidelity/commit/e417bb6d36fd3fa459b0b772f0e57f5ee6f7f8d3))
* **dealers:** the shape before the shops ([9c61cc5](https://github.com/misterhonk/fidelity/commit/9c61cc5b360a14a8d5eff1cf7fb43119dbb2b6d9))
* **discogs:** a pulse for what this device asks, and what it was spared ([8472795](https://github.com/misterhonk/fidelity/commit/8472795377f2498bb664623b31380d615968e689))
* **ui:** the action stays in reach, and the shops list has an order ([2ec5d4b](https://github.com/misterhonk/fidelity/commit/2ec5d4b1b425ce39ed8c3671434c49e7bf93de91))


### Changed

* **discogs:** one address, one request ([3bd32d1](https://github.com/misterhonk/fidelity/commit/3bd32d1faa592ccfa0b106c7391c3be329ea29aa))

## [0.77.0](https://github.com/misterhonk/fidelity/compare/v0.76.0...v0.77.0) (2026-09-14)

**Eine Platte sieht jetzt gleich aus, egal von wo du sie öffnest — und sie hat eine
Trackliste zum Anhören.**

Das Regal-Blatt zeigte Trackliste, Mitwirkende, Auslaufrille und Stile; das Fundstück-Blatt
zeigte einen Satz und einen Score. Ab jetzt zeigen beide dasselbe: was auf der Platte ist, wer
sie gemacht hat, welche Pressung das genau ist und was drüber notiert wurde. Das kostet keine
einzige zusätzliche Abfrage — das Fundstück-Blatt hatte diese Daten längst geholt und nur
nicht ausgepackt.

**Die Hörproben hängen an den Tracks.** Jeder Track, zu dem es eine Aufnahme gibt, bekommt
einen Abspielknopf und sagt, woher der Ton kommt. Was zu keinem Track gehört — ein Livemitschnitt,
ein Albumrip — steht darunter als „Weitere Aufnahmen".

**Die Fundkarte liest sich von oben nach unten.** Cover, Künstler, Titel, dann der Satz, der
sagt warum — und erst darunter Label und Katalognummer. Vorher stand die Vergleichszeile
mitten im Satz. Zwei Knöpfe statt vier: „Als gekauft" und der Discogs-Link wohnen jetzt auf
dem Blatt.

**Ein Dig ohne Treffer tut nicht mehr so, als hätte er welche.** Kein leerer Stapel, kein
Hinweis auf Preise, die es nicht gibt. Stattdessen die zwei Handgriffe, die helfen: den ganzen
Laden lesen statt nur das Neue, oder ihn in den Rundgang nehmen.

Bei den Läden: jede Zeile kann jetzt selbst graben, und wo der Beobachter etwas gemessen hat,
steht die Zahl an der Zeile statt in einem Banner am Seitenkopf — „+37" neben einem Laden ist
der Grund, heute dorthin zu gehen. Dazu vier Cover **aus deinem eigenen Regal** auf den Labels,
die dieser Laden führt: was ein Balkendiagramm in zehn Sekunden sagt, sagen vier Hüllen in
einer halben.

Und die Knöpfe haben drei Lautstärken statt zweier. Gefüllt ist, wofür der Bildschirm da ist;
begleitende Handlungen wie „beobachten" oder „merken" sind leiser; selten Gebrauchtes hat nur
noch einen Rahmen.

**Was zu tun ist:** Nichts.


### Added

* **dealers:** what moved, and four sleeves of your own ([b045211](https://github.com/misterhonk/fidelity/commit/b045211208d86c61e1c603626bfb52c84742d491))
* **dig:** the card reads top to bottom, and no result is an answer ([f818914](https://github.com/misterhonk/fidelity/commit/f8189148d82233a84474adf128288e328f12421d))
* **ui:** one sheet for a record, wherever it is opened from ([f325ded](https://github.com/misterhonk/fidelity/commit/f325ded1f40068a185b0cf9e98f5609ab08b00e8))
* **ui:** three volumes, and a shop row that can dig ([10d663d](https://github.com/misterhonk/fidelity/commit/10d663d3812c2f805cb758a3226f8166c7365c7b))

## [0.76.0](https://github.com/misterhonk/fidelity/compare/v0.75.0...v0.76.0) (2026-09-14)

**Der Score sagt jetzt, was er bedeutet — und ein Fundstück verrät seinen Zustand in Worten.**

Neben jeder Zahl steht das Wort, das sie meint: ab 85 „Side One, Track One", ab 70 „Top Five",
ab 50 „Solide", darunter „Randnotiz". Dazu eine kleine Leiter aus vier Sprossen, an der du
ohne Legende siehst, wo die Zahl liegt, und ein Fragezeichen, das in drei Sätzen erklärt, was
überhaupt gezählt wird. Auf dem Blatt steht die Zahl jetzt direkt neben den Signalen, aus
denen sie entstanden ist.

Kurz zur Zahl selbst, weil sie oft kleiner wirkt, als sie ist: gezählt werden die Gründe, die
für eine Platte sprechen — der stärkste voll, jeder weitere zu 30 %. Deshalb wird die 100 fast
nie erreicht; ein perfekter Wantlist-Treffer allein ergibt 87. Eine 48 heißt: genau ein Grund
hat gefeuert.

**Und die Zustandskürzel sprechen Deutsch.** Unter „Near Mint (NM or M-)" steht jetzt, was das
fürs Hören heißt — „Sieht neu aus, kaum gespielt. Kein Rauschen, das auffällt." Acht Stufen,
acht Sätze, direkt unter der Benotung statt beim Überfahren mit der Maus: ein Telefon hat kein
Hover.

Der Kasten am Kopf des Fundstück-Blattes zeigt jetzt das **Angebot** — Preis, Platte, Hülle,
jedes beschriftet. Und wo nach sechs Stunden kein Preis mehr stehen darf, steht der Grund
statt einer Lücke.

Bei den Läden: der geöffnete Laden steht auf breiten Bildschirmen **neben** der Liste statt
darunter. „Beobachten", „Jetzt graben" und „Ausblenden" lagen bei vielen Läden drei
Bildschirme unter der Falte — ausgerechnet beim Laden, den du gerade angetippt hattest.

**Was zu tun ist:** Nichts.


### Added

* **ui:** the score says what it means, and the offer box has a job ([dfb8a17](https://github.com/misterhonk/fidelity/commit/dfb8a17d2b2ffecf8053543b362a4b1bfef6e840))


### Fixed

* **dealers:** the open shop stands beside the list, not below it ([c3a321a](https://github.com/misterhonk/fidelity/commit/c3a321a53a591b73fa44d03e6156dd7dff74acde))

## [0.75.0](https://github.com/misterhonk/fidelity/compare/v0.74.0...v0.75.0) (2026-09-14)

**Die Läden sind eine Liste geworden, und Graben sagt endlich, wofür es da ist.**

Wer viele Läden kennt, sah bisher eine Wand aus Knöpfen. Jetzt ist jeder Laden eine Zeile mit
den vier Dingen, nach denen man auswählt: wie oft er etwas für dich hat (mit Balken, damit du
die Rangfolge siehst statt sie zu erraten), woher er versendet, wie groß sein Sortiment ist
und wann du zuletzt dort gegraben hast. Dazu steht an jeder Zeile, warum der Laden auf der
Liste ist — gegraben, im Korb, beobachtet, gekauft, Discogs-Freund, von Hand eingetragen.
Bei vielen Einträgen gibt es ein Suchfeld, und die Liste endet nach zwölf Zeilen mit
„weitere zeigen".

Und die Seite fängt damit an. Bisher standen vier Werkzeugblöcke zwischen der Überschrift und
der Antwort, und die Liste selbst war unter der Falte.

Auf Graben waren zwei Reihen Knöpfe nicht zu unterscheiden: deine Läden und deine letzten
Digs sahen gleich aus. Beide tragen jetzt eine Überschrift. Ein Ergebnis bietet außerdem
„Laden nochmal graben" an — das prüft erst und startet nicht sofort, weil ein Scan dein
Abfragekontingent kostet.

Kleinigkeit mit großer Wirkung auf Platten mit vielen Clips: In der Hörproben-Liste tauchte
derselbe Clip doppelt auf, weil Discogs ihn einmal als `youtube.com/watch?v=…` und einmal als
`youtu.be/…` gespeichert hat. Gezählt werden jetzt Videos statt Adressen, und höchstens sechs
— genauso wie im Regal.

**Was zu tun ist:** Nichts.


### Added

* **dealers:** the shops are a ranked list, not a wall of buttons ([1852176](https://github.com/misterhonk/fidelity/commit/18521768db4e5d300037357df47dfb82d69ba45d))
* **dig:** the screen says what it is for, and how to dig a shop again ([766fc0e](https://github.com/misterhonk/fidelity/commit/766fc0e86b9f74d3b7f24c500651c2130bd07592))


### Fixed

* **ui:** a clip list counts videos, not addresses ([e6ee01e](https://github.com/misterhonk/fidelity/commit/e6ee01e0cd254c4883c4df9c27989aaa17ef3e59))

## [0.74.0](https://github.com/misterhonk/fidelity/compare/v0.73.0...v0.74.0) (2026-09-13)

**Reinhören, bevor du kaufst — auf dem Blatt, auf dem du über die Platte entscheidest.**

Jedes Fundstück und jede Platte im Regal zeigt jetzt, was Discogs an Tonspuren zu ihr hat,
mit Namen. Ohne Hörprobe sind das Links, die dich zu YouTube bringen. Mit eingeschalteter
Hörprobe spielen dieselben Zeilen an Ort und Stelle, ohne dass du den Bildschirm verlässt.
Der Schalter dafür steht unter Einstellungen › Daten, er ist aus, und solange er aus ist,
wird nichts von Google geladen — auch kein Bild, auch kein Skript.

Lag ein Treffer unter den besten fünfzig, kam er bisher ohne Tonspuren an. Das Blatt schlägt
sie jetzt einmal nach, wenn du die Platte öffnest, und behält sie danach.

Dazu die Suche beim Dienst deiner Wahl: Spotify, Apple Music, TIDAL, Deezer oder YouTube
Music, einmal unter Einstellungen › Suche gewählt, und jede Platte trägt einen Link dorthin.
Der Ton in der App kommt von YouTube, und der Bildschirm sagt das auch dann, wenn dein Link
woanders hinführt — die beiden sind zwei verschiedene Dinge.

Und ein Filter, der nicht tat, was draufstand: `fatplastics` sitzt in Jena und galt trotzdem
als „nicht aus Deutschland", weil im Profil eine Postanschrift steht und im Angebot ein
englischer Ländername. Beides wird jetzt gelesen, und was schon gespeichert war, wird beim
ersten Start repariert.

**Was zu tun ist:** Such dir unter Einstellungen › Suche einen Dienst aus. Wer den Ton in der
App will, schaltet unter Einstellungen › Daten die Hörprobe ein.


### Added

* **dealers:** a shop known only by name says what it can already do ([271d40b](https://github.com/misterhonk/fidelity/commit/271d40bbd8f482c7c1865db8472d931bb5600c6c))
* **ui:** a find below the top fifty has something to hear too ([fa8c91c](https://github.com/misterhonk/fidelity/commit/fa8c91c9b325556b0f3e62a4367f094ba75043d7))
* **ui:** one tap from a record to the music, at the service you choose ([f89d1e9](https://github.com/misterhonk/fidelity/commit/f89d1e9b789131bd206a8f3555c70ce4ff6bc701))
* **ui:** the sound a record already carries, where you decide about it ([3243ad8](https://github.com/misterhonk/fidelity/commit/3243ad858c23c85974c7633dca8bb5dfd746a24b))


### Fixed

* **dealers:** the origin filter compared a postal address against a country ([9c56bbf](https://github.com/misterhonk/fidelity/commit/9c56bbf16ed2a29f04c2f9294731b4ad2a9398ff))
* **ui:** the shops screen stops promising and starts pointing ([a80be19](https://github.com/misterhonk/fidelity/commit/a80be1975a30751ae3d2291940cc5bd7e15b7ae6))
* **ui:** the undo on the shelf raced the screen that reads it ([fa8c91c](https://github.com/misterhonk/fidelity/commit/fa8c91c9b325556b0f3e62a4367f094ba75043d7))

## [0.73.0](https://github.com/misterhonk/fidelity/compare/v0.72.0...v0.73.0) (2026-09-13)

**The shops screen is a list of where to go, not a log of where you have been.**

You can enter a shop by name now, or paste the address of its page, and it stands with the
others straight away — on this screen, in the dig field and on the round, before any dig has
been near it. Every shop also says why it is on the list: dug, in the basket, watched, bought
from, a Discogs friend, entered by hand. A row nobody can place is a row nobody trusts.

And where you keep a hub, it can suggest shops other people have dug, ordered by how much of
each one sits on labels you already collect. What travels up is a shop's name, where it ships
from and what it stocks. Never a price, and never how well a shop suits you — that is a fact
about you, and it is worked out on your own device.

Two things for everybody outside Germany: the app now takes its country from your browser
instead of assuming, and there is a third filter beside "Anywhere" and "From the EU". "From
Europe" is the one you want if you are in Zurich, London or Oslo — the EU is a customs
border, and for you it runs the wrong way round.

Smaller: a record on the start page whose dig has since been replaced now says so instead of
opening an empty sheet.

**What to do:** Nothing. If you know a shop you have never dug, the field for it is at the
top of Shops.


### Added

* **dealers:** a shop entered by hand, and why each one is on the list ([2c91730](https://github.com/misterhonk/fidelity/commit/2c917304afa34c645a15b578b58bef2e40ed13db))
* **dealers:** where you are, and the Europe that is not the EU ([1409dda](https://github.com/misterhonk/fidelity/commit/1409dda360756ee7836c9f19c137b00fa760cb57))
* **hub:** shops other people have dug, ranked against your own shelf ([d81b4b9](https://github.com/misterhonk/fidelity/commit/d81b4b993881a8889b277978ede123fa61e74231))


### Fixed

* **dealers:** the guessed country costs nothing until something asks for it ([f7ff99d](https://github.com/misterhonk/fidelity/commit/f7ff99d99129413b01a3360bb28a552df6fed5c8))
* **ui:** a find whose dig is gone says so, instead of an empty sheet ([1710fe4](https://github.com/misterhonk/fidelity/commit/1710fe41bfbdfb41e057aaa279a334961dcd4f95))
* **ui:** the sixty-word rule catches the prose this session added ([573aace](https://github.com/misterhonk/fidelity/commit/573aaceabc54b65a5404d10058d3b991474c5a4a))

## [0.72.0](https://github.com/misterhonk/fidelity/compare/v0.71.0...v0.72.0) (2026-09-13)

**Five records at one shop, and the same five somewhere else.**

A basket can now be held against the other shops you know: who has all of them, who has four
of them much cheaper, who has them in better condition. It costs no lookup at all — a dig
writes down every listing it reads, not only the finds, so the answer is already on the
device. Four of five elsewhere counts as a saving only once the fifth has been paid for a
second time, postage and all, which is the number each line shows. And it says what it
compared: the shops you know, never "the market" — Discogs cannot be asked who else sells a
record.

Alongside it: bands you own nothing by can go **on your radar** and will be shown when one of
their records turns up. **The round** walks every watched shop in one go and fetches only what
each has put up since the last visit — ten shops in about half a minute. A shop that prices
postage **by the gram** now says so instead of falling silent, and hands you its own wording
to copy. And where a browser cannot write to a file on its own — Safari, every iPhone — the
vault can be carried **by hand**: save a file, put it in iCloud Drive, pick it up on the other
device.

One wrong match is gone. "The Mark & Clark Band" was coming back as Anne Clark, because
"Clark" is one of her registered spellings and a single word out of a band's name was enough
to find it. A surname is not a name.

**What to do:** Nothing. The basket screen has a new question at the bottom, and the radar
sits in the settings beside the horizon.


### Added

* **basket:** a shop that bills by weight says so, and hands over its own words ([003eef4](https://github.com/misterhonk/fidelity/commit/003eef4254df4d62942cc6c7d4fe253c96cb8353))
* **basket:** the same basket at the other shops, and a vault file you carry ([f672ecb](https://github.com/misterhonk/fidelity/commit/f672ecbad0d3d670dc6ca4a494527148f44df9b0))
* **dealers:** the round — every watched shop, asked what is new ([227becc](https://github.com/misterhonk/fidelity/commit/227becc698ec975de6c84d8456697c452dabb101))
* **match:** the radar — bands you own nothing by, S3b at weight 65 ([8b7c05e](https://github.com/misterhonk/fidelity/commit/8b7c05e9fa50b26a7457f49ca45446f115aeadb2))


### Fixed

* **match:** a surname is not a name — one token never matches an alias ([51ce364](https://github.com/misterhonk/fidelity/commit/51ce364f8936c4f79ce8bcbd125208ad301e8a3b))

## [0.71.0](https://github.com/misterhonk/fidelity/compare/v0.70.1...v0.71.0) (2026-09-13)

**The app says what it is doing.**

Building the horizon survives leaving the screen — it always did, but the bar went with the
page and the button came back to life, so a second build could be started beside the first.
The panel now picks up a build that is running, keeps the button down, and says out loud that
leaving is safe. It also says when the horizon was last built all the way through, which
nothing had ever shown.

While a shop is being scanned, the find list no longer shows the dig that is still running:
"0 finds · 0 of 5,551 scanned" used to stand under a bar counting 45. And every result now
names what it was matched against, so a nought can be read as well as a list. If a dig seems
not to start, the screen says what is in front of it — there is one line to Discogs and it is
served in order.

**What to do:** Nothing.


### Added

* **dig:** the screen says what it matched against, and what it is waiting for ([83dc9c8](https://github.com/misterhonk/fidelity/commit/83dc9c865ce8927cccb2d6eac4c3a2921523467d))


### Fixed

* **dig:** the find list is never the dig that is still being scanned ([4566a8c](https://github.com/misterhonk/fidelity/commit/4566a8c814b28e50052088a6c3aa5fe8d7e71fd0))
* **horizon:** the build survives leaving the screen, and shows it ([b212bdd](https://github.com/misterhonk/fidelity/commit/b212bdd50454a1bcb628514860ae0587019138ff))

## [0.70.1](https://github.com/misterhonk/fidelity/compare/v0.70.0...v0.70.1) (2026-09-13)

**The footer waits at the end of the dig.**

On a long find list the footer stood under the list on every screen, taking a fifth of the
window for a licence line. The list scrolls with the page now, like everything else, the
filter bar stays put under the nav, and the footer comes when you have scrolled to the end.

**What to do:** Nothing.


### Fixed

* **dig:** the find list scrolls with the page, the footer waits at the end ([ed85696](https://github.com/misterhonk/fidelity/commit/ed85696fa78754c71eb91f6bb9149592f1d3c839))

## [0.70.0](https://github.com/misterhonk/fidelity/compare/v0.69.0...v0.70.0) (2026-09-13)

**The shelf keeps its quiet.**

"Synced 16 hours ago · Sync now" was a sentence and a button at the top right of the shelf,
competing with the covers. It is one small line now, and "Sync now" is a word in it. Nothing
else changes — tapping it still syncs.

**What to do:** Nothing.


### Added

* **collection:** the shelf's sync line is a plate (M28 [#7](https://github.com/misterhonk/fidelity/issues/7)) ([820144d](https://github.com/misterhonk/fidelity/commit/820144d7c7e10093b4077a078ba81242523908dc))

## [0.69.0](https://github.com/misterhonk/fidelity/compare/v0.68.0...v0.69.0) (2026-09-13)

**"Sort in" can fill from the front.**

Sixty records in a Kallax 4×4 used to be dealt four per cube, with dividers like "A–An"
that mean nothing. Next to the rule there is a second choice now: "Evenly", as before, or
"From the front" — each compartment filled to a comfortable eighty per cent before the next,
so a small collection stands in one or two cubes and the rest of the wall waits empty. The
piece of furniture remembers which way you chose.

**What to do:** Nothing. If your wall looks thin, pick "From the front" and tap "Sort in".


### Added

* **collection:** "sort in" can fill from the front (M28 [#3](https://github.com/misterhonk/fidelity/issues/3)) ([cf6f266](https://github.com/misterhonk/fidelity/commit/cf6f266878b755c51c85dd270848454ac8de4342))

## [0.68.0](https://github.com/misterhonk/fidelity/compare/v0.67.0...v0.68.0) (2026-09-13)

**The wantlist is a wall of sleeves now — one per album.**

The wantlist was the last screen made of boxes. Now it looks like the shelf: the cover
large, the title under it, one small line with the year, how long you have waited, how much
you want it and how many pressings Fidelity knows — and the stars beneath. Your note stands
as text; where there is none, one word, "Note", opens the field. "Not any more" is quiet
now, a small word under each sleeve.

And a want at Discogs is a pressing, so four wants for four pressings of one record used to
be four cards. They are one sleeve now, "wanted in 4 pressings", with the pressings a tap
away.

**What to do:** Nothing.


### Added

* **collection:** the wantlist as sleeves, one per album (M28 [#1](https://github.com/misterhonk/fidelity/issues/1) [#2](https://github.com/misterhonk/fidelity/issues/2)) ([8c3a030](https://github.com/misterhonk/fidelity/commit/8c3a0307359f46c25609425046bf2a3c43a7a304))

## [0.67.0](https://github.com/misterhonk/fidelity/compare/v0.66.0...v0.67.0) (2026-09-13)

**Three small things a first quarter of an hour asked for.**

In a compartment's "Fill", "All" now means all: every record the list holds, not just the
rows on screen, and the button says the true number. A record's sheet says why the rule
proposes a compartment — "A2 · C–D, by artist" — not just the coordinate. And if you have
not built the horizon yet, the wantlist tells you what that would do for you and where to do
it, instead of a sentence about it in the app's own words.

**What to do:** Nothing.


### Added

* **collection:** "All" means all, the divider on the sheet, the horizon explained once (M28 [#4](https://github.com/misterhonk/fidelity/issues/4) [#5](https://github.com/misterhonk/fidelity/issues/5) [#6](https://github.com/misterhonk/fidelity/issues/6)) ([6ac368b](https://github.com/misterhonk/fidelity/commit/6ac368b53fcaa3e242bc2f39c1979c84bf3abcdf))

## [0.66.0](https://github.com/misterhonk/fidelity/compare/v0.65.1...v0.66.0) (2026-09-13)

**From the shelf straight into a compartment, and keys on the wall.**

On the shelf, tap "Select": the sleeves become things to tick. "Put n in …" opens the wall
small — every piece of furniture as a little grid, a button per compartment — and one tap
puts the ticked records there. The line at the bottom has "Undo", and it puts each record
back exactly where it was, in a compartment or in no place at all.

On the wall, the keyboard does more: `M` opens the focused compartment on "move all", a
letter jumps to the compartment whose divider covers it — press W and you are in W — and
Home and End go to the corners.

And there is a demo account now: a second Discogs collection that testers can look at without
showing their own, synced every night against the live app.

**What to do:** Nothing. On the shelf, try "Select".


### Added

* **collection:** keys on the wall, and "put n in …" from the shelf (M27.5) ([76d2d8d](https://github.com/misterhonk/fidelity/commit/76d2d8df178e65f1a77dfd1cd54d8c892c18bdaa))
* **demo:** the demo account — a script that fills it, and the smoke run that syncs it ([297f9ec](https://github.com/misterhonk/fidelity/commit/297f9ec1f92f1530ede2a48effbefbf8c079b2c5))

## [0.65.1](https://github.com/misterhonk/fidelity/compare/v0.65.0...v0.65.1) (2026-09-13)

**A shop's profile opens at once, even when Discogs is slow.**

Opening a shop for the first time fetched its logo from Discogs — and the whole profile
waited for that one request. When Discogs was rate-limiting, that wait could be a minute
on a screen that has everything else on your device already. The logo is still fetched, but
in the background: the profile opens immediately, and the shop's picture appears in the list
a moment later.

Under the hood, the browser tests no longer talk to Discogs at all; that was the cause of
most of the red runs on CI.

**What to do:** Nothing.


### Fixed

* **dealers:** a shop's profile no longer waits for its logo ([2b103a1](https://github.com/misterhonk/fidelity/commit/2b103a1a0a9fc896b50d62b02e742209bcbdf590))

## [0.65.0](https://github.com/misterhonk/fidelity/compare/v0.64.0...v0.65.0) (2026-09-12)

**Drag on the wall: a sleeve onto a compartment, a compartment onto another, furniture into a room.**

With a mouse, a sleeve lifts after a few pixels. With a finger, hold it for a moment — the
phone buzzes once — and then drag; until then a finger is scrolling, and scrolling wins. A
sleeve from the open compartment lands on any cube of the wall behind it, and if you had
ticked several, they all go together. Drag a whole compartment onto another and everything in
it moves. Drag a piece of furniture by its name onto a room, or onto "Furniture without a
room". Every drop leaves a line at the bottom of the window with "Undo".

**What to do:** Nothing. Open Collection › Places and try it.


### Added

* **collection:** drag on the wall — sleeves, compartments, furniture (M27.4) ([9a64ebf](https://github.com/misterhonk/fidelity/commit/9a64ebff6a620027d83e8d3c19bfa2472cb85d3f))

## [0.64.0](https://github.com/misterhonk/fidelity/compare/v0.63.0...v0.64.0) (2026-09-12)

**Re-sort a compartment: tick, move, take out — and undo.**

Open a compartment and tap "Select": the sleeves become things to tick. "Move n to …"
opens the wall small — every piece of furniture as a little grid, a button per
compartment with its coordinate and its divider, the rooms underneath — and one tap moves
the ticked records there. "Take n out" empties them onto the pile of the unplaced. Every
move leaves a line with "Undo" that puts the records back where they were.

**What to do:** Nothing. Open Collection › Places, tap a compartment, then "Select".


### Added

* **collection:** select in a compartment, move to the wall, take out, undo (M27.3) ([a4980c1](https://github.com/misterhonk/fidelity/commit/a4980c1e6fed7cbf06c18b1b992521dc184b2106))

## [0.63.0](https://github.com/misterhonk/fidelity/compare/v0.62.0...v0.63.0) (2026-09-12)

**A shelf sorts itself — when you say so — and a compartment opens beside the wall.**

Every piece of furniture has an order now: by artist, by label, by year, by arrival, or by
hand. Tap "Sort in" and Fidelity shows what it would do — how many records would move, how
many would come in from the pile of the unplaced — and nothing happens until you tap
"Apply". Then the records are dealt evenly across the compartments in reading order, and the
dividers appear on the wall the way you would pencil them: A–B, M–O, and where two
neighbours would read the same, a letter more. A record's own sheet reads the dividers and
suggests the compartment it belongs in, one tap away.

And a compartment no longer opens under the wall: it slides in from the right, like a
record's sheet, with its address, "Fill", "Move all" and its sleeves. Escape closes it even
when a button inside has just disabled itself.

**What to do:** Nothing. To try the rule, open Collection › Places, pick an order under a
piece of furniture and tap "Sort in".


### Added

* **collection:** a compartment opens off the canvas (M27.1d) ([4f1f674](https://github.com/misterhonk/fidelity/commit/4f1f6743dc82a1bb05585b1d39a0626f24274b8c))
* **collection:** the rule — sort a shelf by artist, label or year (M27.2) ([ba6ec8d](https://github.com/misterhonk/fidelity/commit/ba6ec8d9b28cd46f467bdb3fcf2018afdd89acf9))


### Fixed

* **ui:** Escape closes a sheet even when the focus has fallen out of it ([403b41d](https://github.com/misterhonk/fidelity/commit/403b41d65794ec7fc3d7774d928dfd5612d6e8d4))

## [0.62.0](https://github.com/misterhonk/fidelity/compare/v0.61.0...v0.62.0) (2026-09-12)

**Sorting records in, from the wall.**

Open a compartment and tap "Fill": your collection appears as a list, filtered to what has
no place yet — the pile still to sort in — with a search field and a tick per record. One
button puts the armful into the compartment, and the list shows what is left, so the next
armful follows without leaving the wall. Above the rooms, a line says how many records have
a place and how many are still waiting.

**What to do:** Nothing. To sort in, open Collection › Places, tap a compartment, then
"Fill".


### Added

* **collection:** filling a compartment from the wall (M27.1c) ([d6f1076](https://github.com/misterhonk/fidelity/commit/d6f107691fb3a68e8bf48f02b086eb52e55612e4))

## [0.61.0](https://github.com/misterhonk/fidelity/compare/v0.60.0...v0.61.0) (2026-09-12)

**Your furniture, in its own finish.**

A piece of furniture on the places screen now looks like what it is: walls of white,
black, birch, oak, walnut, steel or cardboard, thin or thick, and a colour where the
furniture has one. The presets bring their own — a Kallax comes white and thick, a Billy in
birch, a USM Haller in steel with ruby red panels, a Tylko, a stocubo, the HHV record box in
cardboard — and every one can be changed, before saving and after. Nothing is loaded for
it; the walls are drawn. And the compartments list as A1, A2, A3, B1 now, the way a list
reads.

**What to do:** Nothing. Tap "Finish" on a piece of furniture if you want it to look like
yours.


### Added

* **collection:** the look of the furniture — material, thickness, colour (M27.1b) ([47a8191](https://github.com/misterhonk/fidelity/commit/47a81918bc0bba87c5427c3197eed797334dfeae))

## [0.60.0](https://github.com/misterhonk/fidelity/compare/v0.59.0...v0.60.0) (2026-09-12)

**The wall: where a record stands, in three words.**

A place used to be a name in a list. Now a room holds furniture, furniture holds
compartments, and the places screen draws it as the wall it is. Add a Kallax 2×2 to 5×5, a
crate, a 7" box, a pile or a grid of your own, and its compartments appear at once, named
by their coordinate read from the front — A1 top left, like a spreadsheet. Each shows how
full it is, and the first sleeves in it; tap one and its records appear as covers. A record's
own sheet lists the compartments and reads the address back: living room · Kallax · B2.
Everything you had stays: your places are rooms now, and a record with a place keeps it.
Nothing leaves the device.

And a bug that only Safari could see: every request to the app's worker ran twice there,
which idempotent work had hidden for months. It runs once now.

**What to do:** Nothing. If you want the wall, open Collection › Places and add furniture
to a room.


### Added

* **collection:** the wall — places with furniture and compartments (M27.1) ([a80312e](https://github.com/misterhonk/fidelity/commit/a80312e52a6a7542f376a41a8e6d634bca48e392))


### Fixed

* **pwa:** the worker listens once, even where WebKit runs its entry twice ([9e9270b](https://github.com/misterhonk/fidelity/commit/9e9270b772dd7ef27af72530e6bd6092af331d51))

## [0.59.0](https://github.com/misterhonk/fidelity/compare/v0.58.0...v0.59.0) (2026-09-12)

**Sixty words, one door, and a find that keeps its name.**

Every screen now says what it has to say in sixty words above the fold, and a browser
test holds it there: leads got shorter, explanations moved behind "Why?", and the wantlist's
plan is a line instead of a box. The hub screen has one field for the way in — an access
key or the shared secret of your own hub — and the app reads which one you typed: a key
starts with "fk1." and opens a hosted hub and catalogue, anything else is a secret. The
Access screen is folded in; its old address leads to the hub.

And a bug from the first month: seven hours after a dig, a find on the start screen read
"Release 3189681" and its sheet had no title. The six-hour rule stripped the record's
name with the price. The name is a catalogue fact, not marketplace data, and it stays now —
condition, price, seller comments and the market statistics still go on time.

**What to do:** Nothing. If you had an access key under Settings › Access, it is on the hub
screen now, unchanged.


### Added

* **ui:** sixty words above the fold, and one door — M26.3 ([6176d97](https://github.com/misterhonk/fidelity/commit/6176d97583bf9cb1fc6acdd3888a71e8a07b13cc))


### Fixed

* **dig:** a find keeps its name past the six hours ([06bd87e](https://github.com/misterhonk/fidelity/commit/06bd87ed0f75472728d30028ed16d0c0f8c97ff4))

## [0.58.0](https://github.com/misterhonk/fidelity/compare/v0.57.0...v0.58.0) (2026-09-12)

**The sleeve carries the card.**

A find used to be a thumbnail on a form: seventy-two pixels of cover beside eight lines
of text. Now the cover takes forty per cent of the card on a tablet or a desk and the full
width on a phone, the signals are one small line above the title, the title stands in the
display face with the artist over it, the facts are set like a type plate, and the sentence
— the reason, which is the product — keeps its width. The score and the price close the
card; the actions sit under it. No frame around any of it: sleeves in a crate separate
themselves.

The shelf shows six across by default, with "Larger" and "More" to choose between the
sleeve size and the crate, remembered per device. The rails on the start screen grew, the
wantlist card carries a proper sleeve, and the record sheet takes its colour from the cover
behind it. Nothing is fetched that was not fetched before, and no score moves.

**What to do:** Nothing. If you liked eight across, tap "More" on the shelf once.


### Added

* **ui:** the sleeve carries the card — M26.2 ([beadf69](https://github.com/misterhonk/fidelity/commit/beadf69676099676a37627c24e6889e53fc28395))

## [0.57.0](https://github.com/misterhonk/fidelity/compare/v0.56.1...v0.57.0) (2026-09-12)

**One voice, plates instead of boxes, and two new faces.**

The head of every screen now speaks once, and loudly: the area's name in the display face
at forty to seventy-two pixels, the one size that exists nowhere else. Under it, what a
field is — the tabs, the terms, the line of facts — is set like the type plate on the back
of an amplifier: mono, small, spaced capitals. The tabs lost their box and became a line
with the current one underlined, like the main bar; a field sits on a baseline instead of
in a frame, so a button and a field no longer look the same. The distance from the bar to
the head is one number, and the rhythm below it is 8, 16, 32, 64.

Two faces changed with it, both from Fontshare and self-hosted as before: Cabinet Grotesk
carries the head, JetBrains Mono the plates and figures; Switzer stays for everything you
read. Four sets were tried on the shelf before this one was picked.

**What to do:** Nothing. The fonts arrive with the update.


### Added

* **ui:** one voice, plates instead of boxes — M26.1 ([1480ac4](https://github.com/misterhonk/fidelity/commit/1480ac436d923764526bd23038994acd1cc5dd86))
* **ui:** the Plate set — Cabinet Grotesk and JetBrains Mono, from Fontshare ([f0fe57d](https://github.com/misterhonk/fidelity/commit/f0fe57d9a5022e12a4e2f941aa819018a642c05a))

## [0.56.1](https://github.com/misterhonk/fidelity/compare/v0.56.0...v0.56.1) (2026-09-12)

**Every screen starts in the same place, and the Support screen waits for a way to pay.**

Tap through the collection — shelf, map, wantlist, on watch, places, year — and the
heading used to jump: four different distances from the bar, two widths, and on two of the
views the tabs above the title instead of under it. Every screen now stands in one frame,
at one distance from the top, with its title at the same left edge, and every head reads
the same way down: the area, its tabs, the view's own name, the lead.

Settings › Support listed plans and tips with nothing behind them. A price list nobody can
pay is a promise the app cannot keep, so the screen is out until there is a way to pay; the
access key and the beta are unchanged.

**What to do:** Nothing.


### Fixed

* **ui:** one frame and one head for every screen ([9055d58](https://github.com/misterhonk/fidelity/commit/9055d58dd489dbb36a4282f1df1aa3fffeee670e))
* **ui:** the Support screen goes until there is a way to pay ([de865b3](https://github.com/misterhonk/fidelity/commit/de865b3350ac9fd5cd9359d691f02a462631ec8f))

## [0.56.0](https://github.com/misterhonk/fidelity/compare/v0.55.0...v0.56.0) (2026-09-12)

**A page that says what this is beside the others, and a privacy notice that names every door.**

Every app in this niche publishes a "best vinyl apps" post and lists the others, and this
one appeared in none — there was no page to link to. Now there is: "Compared", in the
footer, in both languages, open to somebody who does not have the app yet. Seller Matches,
discdogs, WaxTracker, Groovv, Enhancer, the cover scanners, Vizcogs — what each does, and
what Fidelity does instead, one app at a time so it reads on a phone.

The privacy notice has two more headings it should have had for a while: a catalogue you
enter sees the ids and the barcode or run-out it is asked about, and an access key travels
with every hub and catalogue call — standing for a plan, never for a Discogs account. The
test that holds the notice against the code now watches the catalogue client as well, so the
next door gets its heading before anybody reads through it. And the README says the one
thing the licence does not give away: the name.

**What to do:** Nothing. If you run a catalogue or use an access key, the notice now says
what that means.


### Added

* **ui:** the page beside the others, and two more places the notice names ([faad359](https://github.com/misterhonk/fidelity/commit/faad35915df9424dc424fe19337958af14db7dc5))

## [0.55.0](https://github.com/misterhonk/fidelity/compare/v0.54.1...v0.55.0) (2026-09-12)

**A backup can be read back in, the update is quiet, and a stranger's afternoon is tested.**

"Read a backup back in" on the data screen brings the shelf, the wantlist, the shops, the
basket, the ratings and the places back from the file "Export everything" wrote — merged
into what is there, not over it. The digs stay out: the file never had their prices, and a
dig without them is a heading over nothing. The file now says which database version wrote
it, and a very old one asks for a sync instead of guessing at its rows.

A new version no longer waits behind a banner: it loads by itself the next time the app
moves between two screens, unless a dig is running — then it waits, and only after a quarter
of an hour asks. What's-new may carry one "What to do:" line, drawn so it is not lost. And
the promise this app makes to a stranger — token, collection, first dig, no document read —
is now a browser test that starts from an empty device.

**What to do:** Nothing. The next update after this one arrives on its own.


### Added

* **pwa:** the way back, the quiet update, the stranger's afternoon ([97b2e7f](https://github.com/misterhonk/fidelity/commit/97b2e7f9b0a3f769a890c38ee6882b643e46d5da))

## [0.54.1](https://github.com/misterhonk/fidelity/compare/v0.54.0...v0.54.1) (2026-09-12)

**The hub's backup works behind a read-only mount — by not using one.**

The first nightly copy on the home lab failed: SQLite in WAL mode needs to write its
shared-memory file even to read, and the hub's volume was mounted read-only for the copy.
Both compose files mount it writable now, a failed copy no longer leaves an empty file for
the drill to trip on, and the drill says when a copy is not a hub.


### Fixed

* **hub:** the backup mounts the hub writable — WAL needs the shm file even to read ([0bed122](https://github.com/misterhonk/fidelity/commit/0bed1224292b67a2cba103279baa659bc09c1625))

## [0.54.0](https://github.com/misterhonk/fidelity/compare/v0.53.0...v0.54.0) (2026-09-12)

**The staging ring: a nightly smoke run, a load test, backups, release channels.**

Nothing in the app changes with this release. Around it: a smoke suite asks the home lab's
public name every night what a person would every morning — the app loads, the hub names
its doors, the catalogue answers with a build that is not stale and knows a family, the
shop identifies a barcode. A load test measured the catalogue on the real build at about
1,750 requests a second past the proxy, eight times the target. The hub's file is copied
once a day and a drill proves the copies are worth something. The catalogue's health says
`stale` after forty days without a build, for a monitor to read. A `Promote` workflow points
a `stable` channel at a release, and a compose file with Caddy runs the whole stack on one
cloud box, walked through in ten steps in the deployment doc. The Support screen's prices
stand in their own column.


### Added

* **deploy:** the staging ring — smoke run, load test, backups, channels, the cloud compose ([524920d](https://github.com/misterhonk/fidelity/commit/524920ddf60984bbc66cffdd0ebc43e6d90bc044))


### Fixed

* **deploy:** the smoke suite stays out of the ordinary browser run ([d579d39](https://github.com/misterhonk/fidelity/commit/d579d398e1677f6404f8a6f9931973495087cae0))
* **ui:** the Support screen's price stands in its own column ([c6d64ea](https://github.com/misterhonk/fidelity/commit/c6d64ea2725868005b3046bde78a62f6e2bb6389))

## [0.53.0](https://github.com/misterhonk/fidelity/compare/v0.52.0...v0.53.0) (2026-09-12)

**The hub's second door — and three things a phone showed.**

A hosted hub needs to tell its members apart without knowing who anybody is on Discogs.
From this release it takes access keys: signed statements with a tier and an end date,
verified with a public key and nothing else, one per payer, expiring on their own and
revocable by a short list. A key opens the member routes and owns its own rows — the vault
and the push registration answer only for it. A self-hoster's hub keeps its shared secret
and never sees a key; both doors may be open at once. In the app, Settings › Access takes
the key and reads its tier and end date, Settings › Support shows the plans and tips —
nothing is charged while Fidelity is in beta, and every key handed out now is a free beta
key. A script issues them by hand.

On the phone: the stack's six buttons no longer push the page sideways — two rows below
640 px; the bottom bar is taller; and the "Start the dig" box goes when a dig is through,
so a finished list no longer reads as "it did not run". "One at a time" and "Share this
list" carry an icon and the weight of what they are.


### Added

* **hub:** the second door — access keys, personal rows, the Access and Support screens ([00d495f](https://github.com/misterhonk/fidelity/commit/00d495f3d9a8b9f0df0e2932a23ab3dd3bf74be9))

## [0.52.0](https://github.com/misterhonk/fidelity/compare/v0.51.0...v0.52.0) (2026-09-12)

**The shop and the map through the catalogue — and the first full build.**

A barcode or a run-out is now answered from the catalogue's index over every identifier in
the dump, with no search request; what the build does not carry falls through to the
search that always was, because a record newer than the dump is not a miss to stop at. The
map shows, behind every decade, style and genre bar the catalogue has a denominator for,
your share divided by the catalogue's — the lift its bars carried a slot for since the
first milestone — and one sentence under the bars names the build. Without a catalogue
nothing changes.

And the catalogue exists now: the first full build ran on the home lab in ninety minutes —
19.4 million releases, 250 million rows, 17.5 GB — and the service picked it up within a
minute of the swap, without a restart. A pressing family answers in a quarter of a second.


### Added

* **collection:** the shop and the map through the catalogue — identify, release, stats ([2573e61](https://github.com/misterhonk/fidelity/commit/2573e611f1c78d3a45c31bc8e8235dfc5adcee78))

## [0.51.0](https://github.com/misterhonk/fidelity/compare/v0.50.0...v0.51.0) (2026-09-12)

**Hand the basket over to Discogs, one listing at a time.**

The Discogs cart is not in the API — neither to read nor to fill, measured — and the
website's form is not ours to post to. What can be made short is the way there: "Put these
in at Discogs" on a shop's basket card opens a panel with the next listing as a link; the
tap opens its page with the "Add to Cart" button and the next one moves up. Which lines are
done is remembered on the item itself, so a closed tab or a reload loses nothing, and at the
end stands the link to the cart. "Still there?" is recommended before it, not forced.


### Added

* **basket:** hand the basket over to Discogs, one listing at a time ([c100b6d](https://github.com/misterhonk/fidelity/commit/c100b6d08db9284b0506be69b71ce16a4bb46125))

## [0.50.0](https://github.com/misterhonk/fidelity/compare/v0.49.0...v0.50.0) (2026-09-12)

**The signals through the catalogue: a label of any size, a person's whole credits.**

The horizon build now asks the catalogue before the hub and the API, per candidate. A label
comes whole instead of cut off at 1,500 releases — Blue Note's 4000s, Impulse!, Verve — a
person's whole credit list comes with the names they go by, and a master's versions come
with their years, all for zero requests and dated by the monthly build. The catalogue hands
over rows and the app packs them with its own packer, so a run computed from the dump and
one computed from the API are the same bytes for the same rows. A second golden test runs
the golden dig with every chunk arriving through the catalogue and pins the ranking
identical to the API-built one, score for score: the catalogue may add hits, never move a
score. With the address empty, which it is on every device, nothing changes.


### Added

* **horizon:** the signals through the catalogue — a label of any size, a person's whole credits ([a52b9cf](https://github.com/misterhonk/fidelity/commit/a52b9cf733bf5eec218115f07d7e8465560ead93))

## [0.49.0](https://github.com/misterhonk/fidelity/compare/v0.48.0...v0.49.0) (2026-09-12)

**The catalogue answers: a master's family and a person's names.**

The service is the hub's shape without the door — read-only on the current build, no
secret, the build date on every answer as its ETag — and it follows the monthly swap
without a restart. Two routes to begin with, the two the app already asked the API for:
every pressing of an album, oldest first, and every other name a person goes by. The shop
screen's pressing family and the horizon's lexicon ask the catalogue first and spend the
request only when it does not know; with the address empty, which it is on every device,
nothing changes. The worker's size ceiling goes from 35 to 40 kB, and docs/12 says why.


### Added

* **hub:** the catalogue's first two routes — a master's family, a person's names ([5e4b5b0](https://github.com/misterhonk/fidelity/commit/5e4b5b002f0bee3c142b5acd2954edafcd1320da))

## [0.48.0](https://github.com/misterhonk/fidelity/compare/v0.47.0...v0.48.0) (2026-09-12)

**Renew the token without losing the shelf — and the dig page says which shop is scanning.**

Two things a phone taught on the same day. Discogs stopped accepting a token, and the only
way to enter a new one was to sign out, which deletes the database: thirteen minutes of
horizon, every dig and every rating for a key that takes ten seconds to make. Now the
account screen has "Renew the token": it checks the new key the way sign-in does, and if it
belongs to the same account it replaces the old one and nothing else moves. A key for
another account is refused and the old one stays.

And "A scan is already running" was the whole message, most often after leaving the dig
page mid-scan and coming back — the scan had carried on in the background, and the page
knew nothing of it. It attaches now: the shop's name stands over the bar, the numbers keep
moving, the buttons wait, and the result appears when it is through. The refusal, where it
is still one, names the shop.

The catalogue build's first full run on the home lab died 90 seconds in on a label without
an id; it skips those now and survives a single entity the database refuses.


### Added

* **auth:** renew the token without losing the shelf ([bc5cbde](https://github.com/misterhonk/fidelity/commit/bc5cbde6ec92904dad3c481ac145e3fc4b44d2a4))
* **dig:** the page says which shop is scanning, and attaches to a scan it did not start ([6af2dd8](https://github.com/misterhonk/fidelity/commit/6af2dd841dde02c01ade2a8b585c9e2ead9e5e6e))


### Fixed

* **hub:** the catalogue build survives a label without an id ([19a3649](https://github.com/misterhonk/fidelity/commit/19a3649e7d84617a4627497e9edc2b17fc1476b8))

## [0.47.0](https://github.com/misterhonk/fidelity/compare/v0.46.0...v0.47.0) (2026-09-12)

**The catalogue's monthly job, in one image.**

Again nothing in the app changes. `fidelity-catalogue` is a new image beside the app's and
the hub's: once a day it looks at data.discogs.com, and a new month is fetched with every
file hashed against the checksum file, built beside the old one, checked against its row
counts, and made current by an atomic symlink swap — a reader opens the old build or the
new, never half of either. Two builds stay; each dump file is deleted the moment its rows
are in, because the home lab's disk is the tight resource. `status.json` says what the last
run did. Self-hosters find the service in `deploy/compose.homelab.yml`; it needs the open
internet and real disk, and leaving it out changes nothing else.


### Added

* **hub:** the catalogue's monthly job — fetch, build, check, swap, in one image ([125c8a2](https://github.com/misterhonk/fidelity/commit/125c8a2d922720ebb1ad7293962b491bc4b8d941))

## [0.46.0](https://github.com/misterhonk/fidelity/compare/v0.45.0...v0.46.0) (2026-09-12)

**The catalogue's build, proven on a cut of the real dump.**

Nothing in the app changes with this release — the work is beside it. `catalogue/` is the
second service next to the hub: a reader that streams a Discogs dump one entity at a time
whatever its size, a shaping from entity to the tables of docs/16, and a build that puts the
four monthly files into one SQLite file, checking the row counts against last month's. The
fixture is four hundred real releases and exactly the masters, labels and artists they name,
cut from the dump of 2026-09-01; nineteen tests build it in a third of a second, and golden
files freeze every catalogue number, identifier, credit string and name in it. A twin test
holds the copied `parseCatno` and `norm` to the app's own, so a label run computed on the
server can never disagree with one computed in the browser. The hub's and the catalogue's
test suites now run in CI — the hub's never had.


### Added

* **hub:** the mini-dump — the catalogue's ETL, proven on a cut of the real dump ([b42ccb5](https://github.com/misterhonk/fidelity/commit/b42ccb56d58a6d0bda69bedd4b4055652b6e6c42))

## [0.45.0](https://github.com/misterhonk/fidelity/compare/v0.44.1...v0.45.0) (2026-09-12)

**The seam for the catalogue — nothing runs behind it yet.**

Discogs publishes its whole database once a month under CC0. A catalogue service that has
read it can answer what the API answers slowly or not at all: every pressing of an album at
once, every record a producer touched, a barcode without a single request. This release
is the first phase of ADR-013: the port the app talks to, a catalogue address under the hub
settings with "Test the connection" and "Look here", and one consumer wired — the pressing
family in the shop asks the catalogue before the hub. With the address empty, which it is on
every device, nothing changes: every shape of absence — never set up, dead, slow, lying,
not knowing — falls through to today's path, and eleven tests hold it there.


### Added

* **hub:** the seam for the catalogue — port, preference, discovery, settings ([c6954f3](https://github.com/misterhonk/fidelity/commit/c6954f3d4d32e55833d25de62ee4a9e3a9b00a63))

## [0.44.1](https://github.com/misterhonk/fidelity/compare/v0.44.0...v0.44.1) (2026-09-12)

**Country names in your language.**

"Aus Germany" on the new origin chip and "aus Germany" on a shop: Discogs writes English,
and the German screens showed it. The same table the country picker uses now translates the
name on the way out — "Aus Deutschland", "aus Großbritannien" — and a name it does not know
stays as written. And the deploy workflow for the retired webspace hub refuses to revive it
by accident.


### Fixed

* **i18n:** country names in the language of the app ([f7f55ed](https://github.com/misterhonk/fidelity/commit/f7f55eda53f33902896506533f89287d6653e2ae))

## [0.44.0](https://github.com/misterhonk/fidelity/compare/v0.43.0...v0.44.0) (2026-09-12)

**The hub check tries the secret — and the secret can be shown.**

"Test the connection" only ever asked the hub's health, which is open on purpose, so it
said "reachable · secured with a secret" to a wrong word just the same; a phone with the
wrong secret read fine while every real request came back 401. The check knocks at a locked
door now and says whether the word opens it. An eye beside the field shows the secret on
request. And the web manifest goes out with its proper type from both nginx and Apache.


### Added

* **hub:** the connection test tries the secret, and the secret can be shown ([8f451cf](https://github.com/misterhonk/fidelity/commit/8f451cf20b139a631d2987e9e7b11d7840284df5))


### Fixed

* **deploy:** serve the web manifest as application/manifest+json ([097a726](https://github.com/misterhonk/fidelity/commit/097a726776581fd8ca11445cd990d9021774d420))

## [0.43.0](https://github.com/misterhonk/fidelity/compare/v0.42.0...v0.43.0) (2026-09-11)

**Rare per the catalogue, and the pressing family through the hub.**

A find now says "Only 3 pressings of this album exist" from five down — the horizon knows
how many pressings a wanted album has, and the scan writes it onto the match. Catalogue, so
it does not expire; a hint under the sentence, never in the score. And the pressing
family the shop screen reads — how many pressings, which came first, on what — is cached on
the hub now, one master at a time: whoever fetched it first saves everybody else the
request, for thirty days. Without a hub everything stays as it was.


### Added

* **dig:** rare per the catalogue — how many pressings an album has, on the find ([7318b46](https://github.com/misterhonk/fidelity/commit/7318b4661ade4e420551dd0e663d4850523dbbac))
* **hub:** pressing families through the hub ([3f5374d](https://github.com/misterhonk/fidelity/commit/3f5374d9dee6c91573478f403cc5907340db23b8))

## [0.42.0](https://github.com/misterhonk/fidelity/compare/v0.41.0...v0.42.0) (2026-09-11)

**The plan box says how it fills.**

Before the first dig the wantlist showed no box at all — and a feature nobody has seen is a
feature nobody uses. Now it is there once there is a wantlist, and without a shop scanned
in the last six hours it says what would fill it, with the way to the dig screen.


### Added

* **collection:** the plan box says how it fills before the first dig ([105f044](https://github.com/misterhonk/fidelity/commit/105f0443408493953e290d15533579ce0bfa9f7f))

## [0.41.0](https://github.com/misterhonk/fidelity/compare/v0.40.0...v0.41.0) (2026-09-11)

**In the shop, the album counts — not only the pressing.**

Type a barcode or a run-out and the answer used to know two things: you have this pressing,
or it is on your wantlist. Measured with a real wantlist, it said "not on your wantlist"
about a record whose album stood on it three lines below, in a different pressing. Every
search row carries the album's master, so the answer has four steps now: you have this
pressing, you have the album in another pressing, this pressing is on your wantlist,
another pressing of the album is. No request — both stores already knew their masters.


### Added

* **dig:** in the shop, the album in another pressing counts ([fa82688](https://github.com/misterhonk/fidelity/commit/fa8268839c292da685e76e6d3671b89d6b401175))

## [0.40.0](https://github.com/misterhonk/fidelity/compare/v0.39.0...v0.40.0) (2026-09-11)

**Only from Germany, or from the EU.**

A ships-from filter has been asked for since 2014, and Discogs has none. Fidelity has three
chips now, on the wantlist's plan and on the shops screen: anywhere, from your country, from
the EU — the customs union of twenty-seven, because customs and postage are what the
question is about. A shop with no origin on record is left out under both and counted, never
hidden. It is a view, in the address; the block list in the preferences stays the rule. Not
on the find list: a dig is one shop, and there is nothing to filter inside it.


### Added

* **dealers:** "only from Germany / the EU" on the plan and the shops screen ([887b1ed](https://github.com/misterhonk/fidelity/commit/887b1edf02fed588d25391a517c99b3581bf9f91))

## [0.39.0](https://github.com/misterhonk/fidelity/compare/v0.38.0...v0.39.0) (2026-09-11)

**How much you want it.**

Discogs keeps a 0–5 per want, and the sync has carried it all along without showing it.
Five stars on every wantlist row now, tapped like the shelf's rating and written back with
the note. "Wanted most" from four up: on the row, on the plan's items — which list the
important ones first — and in the sentence of a find: "Exactly this is on your wantlist —
one of the ones you want most." And "Wanted most" as the second order of the wantlist. The
score did not move: how much you want a record is a fact about you, not about the match.


### Added

* **collection:** how much you want it — the wantlist's priority, shown at last ([13dde62](https://github.com/misterhonk/fidelity/commit/13dde62bbfab4903e1065e099f547c0286e2804d))

## [0.38.0](https://github.com/misterhonk/fidelity/compare/v0.37.0...v0.38.0) (2026-09-11)

**Your wants, across the shops you scanned — with the postage.**

A box at the top of the wantlist: which of your wants the shops scanned in the last six
hours have, the cheapest set of shops that covers them once postage is counted, and the
plan it beats — each where it is cheapest, with its extra parcels. "2 of your 3 wants are at
these shops. Cheapest: 1 shop, €55.50 for the records plus €4.50 postage — €60.00. Each
where it is cheapest would be 2 shops and €10.50 postage — €4.50 more." Labelled as the
subset it is: nobody outside Discogs can search all sellers by record, so this is over the
shops you scanned and nothing else. Exact pressings first, one currency, shops without a
postage table named and left out. With it the nine candidates from the September research
are all in.


### Added

* **collection:** your wants across the shops you scanned, with the postage ([cf14afb](https://github.com/misterhonk/fidelity/commit/cf14afb9461eb2f3cb01cd4834a072afcbf476f4))

## [0.37.0](https://github.com/misterhonk/fidelity/compare/v0.36.0...v0.37.0) (2026-09-11)

**A year on the shelf.**

A sixth collection tab, one year at a time, with the year in the address. What arrived,
by month and against the year before; the artists new to the shelf — their first record
ever; the map's bars over that year's additions: artists, labels, styles, the pressing
decades, the media; the oldest and the newest pressing to arrive; the stars; the digs,
shops, finds and purchases of that year; and who shaped the additions, from the horizon's
credits. All of it read off the device — no request, and nothing from the marketplace.


### Added

* **collection:** a year on the shelf — what arrived, and what it says ([4263d8e](https://github.com/misterhonk/fidelity/commit/4263d8edbcc555c97fb53876b00f4bb66d58c6fd))


### Fixed

* **collection:** say how many new artists the review leaves unnamed ([e08a53e](https://github.com/misterhonk/fidelity/commit/e08a53edb9eec2230fd86061389cfd6a33c2cc65))


### Changed

* **dig:** one medium reader for the pressing family ([51226e8](https://github.com/misterhonk/fidelity/commit/51226e8872ffe9265a228f5fc52083ebc33c29e3))

## [0.36.0](https://github.com/misterhonk/fidelity/compare/v0.35.0...v0.36.0) (2026-09-11)

**Which pressing is this? The record in your hand, among all of them.**

The in-store screen now lists the pressings that share a barcode or run-out — year,
country, label and catalogue number, which one is yours — instead of only saying how many
there are. Pick the one you are holding and it is read against the album's whole family:
"Europe reissue from 2017, not the 1994 original. One of 160 pressings. The first are from
1994:" with the first pressings on the same medium, the marks in the run-out, and the
number etched there for you to compare. A run-out that returns one candidate needs no tap.
Two requests, for one record, nothing stored, no marketplace data — and no hub: the
album's own versions list, sorted by release date, is what pressing advice lacked beyond
the horizon.


### Added

* **dig:** which pressing is this — the record in your hand, among all of them ([50a527e](https://github.com/misterhonk/fidelity/commit/50a527e329d0c3fab2ae54239dcbf58cb92860a8))

## [0.35.0](https://github.com/misterhonk/fidelity/compare/v0.34.0...v0.35.0) (2026-09-11)

**The lexicon: "Miss Dinky" is Dinky.**

The inventory hands over one string per listing and no id, and the string is often not
the name on the shelf. The horizon now fetches, with each artist's discography, every
other name they go by — name variations, aliases, members and groups, one request per
artist — and the matching cascade reads the listing against all of them. An alias counts
as the artist; a member or a group is a related act and never more certain than a
containment match. The sentence says under which name a record was found: "Holger Czukay
is part of Can — you have 5 records by Can, not this one." Artists expanded before today
pick up their names through the daily revalidation slice, a few a day.


### Added

* **match:** the lexicon — aliases, members and groups in the artist cascade ([4623d69](https://github.com/misterhonk/fidelity/commit/4623d699421afbf8851359d5c7cd3bec0c870f76))

## [0.34.0](https://github.com/misterhonk/fidelity/compare/v0.33.0...v0.34.0) (2026-09-11)

**The collection and the wantlist as CSV.**

Discogs' own export leaves out genres, styles, release ids and the master — the four
columns people write scripts to put back. Two files under Settings › Your data now carry
them, plus what is yours alone and what Discogs has no export for: rating, folder, the
three condition fields, and the place a record sits in. No prices and no estimate: read
against the terms they are marketplace data, and a file is passing them on — the same
reason the JSON backup strips them. Every cell quoted, a byte-order mark in front, so a
spreadsheet reads the umlauts.


### Added

* **collection:** the collection and the wantlist as CSV ([70c7ae3](https://github.com/misterhonk/fidelity/commit/70c7ae3f9d2990a3e9bda0adb4c0262ede2abb25))

## [0.33.0](https://github.com/misterhonk/fidelity/compare/v0.32.0...v0.33.0) (2026-09-11)

**A record fair: every stand you scanned today, on the shop screen.**

The scans happen at home in the morning; the fair is several stands in one afternoon. The
in-store screen now offers every shop scanned in the last day — a chip per stand and one
for all of them. All at once is one list by score with the stand named on each row; a
stand whose scan stopped halfway is named too. The stand you picked is in the address, so a
reload in a basement with no signal lands where you were.

A morning's scan is usually past its six hours by the afternoon. It still counts as a
stand: the finds and their reasons stay while the prices go, which the screen already
said. Every basket was its own parcel before and stays so — that is what makes "all at
once" safe. No request anywhere; with one shop scanned nothing on the screen changes.

Phase 4 of the original concept, and the fourth of the M19 candidates.

### Added

* **dig:** a record fair — every stand scanned today, in the shop screen ([f7b04f6](https://github.com/misterhonk/fidelity/commit/f7b04f6c3849949290928237399b456bf1ee0881))

## [0.32.0](https://github.com/misterhonk/fidelity/compare/v0.31.0...v0.32.0) (2026-09-11)

**What the shelf is worth, day by day.**

Discogs shows an estimate of your collection and keeps no history of it. Fidelity now
keeps one: a row per day, written by the same fetch that fills the number on the map, and
from the second day on the map draws it — the middle estimate as a line, the lowest and
highest as a band around it, because a single figure reads as an appraisal and the spread
reads as what it is. Days sit where they fall on the calendar, so a fortnight without a
sync shows as a fortnight, not as one step.

The sync used to ask for the estimate only when the shelf had changed. It now also asks
once a day when nothing changed, one request more per day, because a line that only moves
when you add a record is not a line about the market. The attempt is what is rationed,
not the answer: an endpoint that refuses is not asked again every half hour.

It is Discogs' estimate, labelled as such, kept on this device and in your JSON backup —
never per record, never anybody else's. The third of the M19 candidates.

### Added

* **collection:** what the shelf is worth, day by day ([b40505e](https://github.com/misterhonk/fidelity/commit/b40505edf9323e99eff9d182e7ec060968daefce))

## [0.31.0](https://github.com/misterhonk/fidelity/compare/v0.30.0...v0.31.0) (2026-09-11)

**A shop can be hidden — and shown again.**

"Never show this one again" has been asked for on Discogs since 2015, and it is the one
thing the Enhancer extension puts behind its paywall. Here it is a button on the shop's
profile and a small "never suggest" on every suggestion. A hidden shop is gone from the
shops screen, the start page, the chips under the dig field, the ⌘K palette and the
suggestions, and it is no longer watched — a notification about a shop you asked never to
see would be the app contradicting itself.

It is not gone from a dig you start by name: typing a shop is asking for it, and a finished
scan brings the shop back onto the lists. The hidden ones are listed at the foot of the
shops screen with "Show again", outside the part that empties with the last shop — so
hiding the last one cannot take the way back with it.

The second of the M19 candidates.

### Added

* **dealers:** hide a shop, and show it again ([050ec3a](https://github.com/misterhonk/fidelity/commit/050ec3a5e9b2629ec684d8c36ae62422cf70fe95))

## [0.30.0](https://github.com/misterhonk/fidelity/compare/v0.29.1...v0.30.0) (2026-09-11)

**Every find now says what it costs once it is in the parcel.**

Discogs shows postage only in its cart. So a €4 record from a shop that charges €9 to
ship sorted ahead of a €7 one that would have ridden in a parcel already paid for, and
nothing on the list said so. Beside the price there is now a second number: the price plus
the postage this record *adds* — the whole first tier for the first record, often nothing
for the third — from the same table the basket uses, whether you typed it in, a hub shared
it, the repository carries it, or the shop's own text gave it away. A record already in the
basket is taken out of the count first, or it would pay twice.

The list sorts by it ("With postage ↑") and takes a ceiling ("Up to", postage included);
both live in the address like every other view setting, so a reload and a pasted link keep
them. It is in the shop's currency, not yours — nothing in this app converts one, and the
basket refuses for the same reason. A shop whose postage nobody knows gets neither, and one
line saying why.

This is the first of the candidates under M19 in the roadmap: the wishes Discogs users
have voiced for years, checked against what a browser app may and can do.

### Added

* **dig:** what a record costs with its postage, on the find list ([b55b4c0](https://github.com/misterhonk/fidelity/commit/b55b4c0642cea8cafa437174c9f347599b9a7ebc))

## [0.29.1](https://github.com/misterhonk/fidelity/compare/v0.29.0...v0.29.1) (2026-09-11)

**The whole front end was read against its own design document, and photographed.** Ten
findings, ranked by what a person sees, all fixed in this release.

The in-store screen — the one built for a basement with no signal — read "7 7 finds", and
under seven finished finds it said "No dig yet". Two German fragments were still rendered
inside the English interface: "4 Platten" in the basket, "– hast du" to a screen reader. The
two detail sheets carried the same drawer twice, line for line, and had drifted: neither kept
the keyboard focus inside or gave it back on close, though the design document promised
both, and the shelf sheet's slide was dead because it named a style that lived in the other
file. Nine design tokens were emitted and read by nothing. The start page was blank for the
seconds it took the stores to answer; four pages showed nothing when the worker failed;
five empty states were a sentence with no way out. And the words: shop, dealer and seller
mixed within six lines, "Shops" in the bar, "Dealers" in the palette.

One word now — *shop* in English, *Laden* in German. One drawer for both sheets, with the
focus trap. Every token read or removed. A loading line, an error note, a link out of every
empty state. And a new guard in the test suite that reads string literals, which is where
the German had been hiding: it found fourteen more lines in the worker, now English.

The map says "37 different releases" where the shelf says "40 records", because it counts
taste and the shelf counts copies — before, the two numbers stood under one heading with
nothing to explain them.

### Fixed

* **i18n:** one word for a shop, and no German left outside the packs ([e0b3cd3](https://github.com/misterhonk/fidelity/commit/e0b3cd3badfcc063277192188a2b127ffccee099))
* **ui:** an expired dig is not an interrupted one ([b0e3ba1](https://github.com/misterhonk/fidelity/commit/b0e3ba134f7f9900dd3e7f89e5f60a0b8d6a95e5))
* **ui:** in-store counted twice, four pages without an error state, empty states without a way out ([0611a0f](https://github.com/misterhonk/fidelity/commit/0611a0f211002e5ae550b0aef8a52c2a03bb3430))
* **ui:** one frame for both sheets, tokens that are read, a measure that holds ([7727420](https://github.com/misterhonk/fidelity/commit/7727420832ac770668c50d953d9945b64dcdc8c4))

## [0.29.0](https://github.com/misterhonk/fidelity/compare/v0.28.0...v0.29.0) (2026-09-11)

**When something goes wrong, the app now says what to do about it — in your language.**

Until this release, a failure that came out of the part of Fidelity that does the actual
work arrived on screen as whatever sentence happened to be written in the code. Ten of them
were German, in an English interface. And they were not small print: the red headline at the
top of an error *is* that sentence, so "Der Sechs-Stunden-Rahmen ist abgelaufen – bitte neu
scannen." is what an English reader got, and an English one is what a German reader got
after the last attempt to fix it.

Now each of those eighteen failures has a name rather than a sentence, and the words are
written where the app knows which language you read. So "a scan is already running" comes
with *only one at a time — that is the rate limit, not a preference*; an expired dig comes
with *prices may not be shown once they are that old, a new scan takes a minute*; a backup
from a newer version comes with *update the app first, an older one would read it wrong
rather than not at all*. The original technical line is still one tap away, because somebody
chasing a genuinely new failure needs the words the machine used.

**Why it could not simply be translated.** The half of the app that scans, matches and
scores runs in a separate thread that deliberately knows nothing about language — that is
what keeps it fast and what keeps the rate limit honest. A sentence written there can never
follow the language switch, whichever language it is written in. Naming the failure and
leaving the wording to the side that *does* know is the only arrangement where both readers
get a sentence meant for them.

### Added

* **i18n:** der Worker wirft Codes statt Sätze ([d50b45c](https://github.com/misterhonk/fidelity/commit/d50b45c3ee14901cff33cdb4549069f625715c72))

## [0.28.0](https://github.com/misterhonk/fidelity/compare/v0.27.1...v0.28.0) (2026-09-11)

**The privacy notice was out of date, and it was the kind of out of date that matters.** It
opened with "Fidelity has no server. There is nowhere your data could be processed" — three
releases after sharing a find list had begun sending a sealed dig to a hub. The sentence had
been true when it was written, and nothing made anybody go back to it.

The hub now has a section of its own, beside the one the audio preview already had, and it
separates what the hub can read from what it cannot: your backup and a shared find list go
there sealed; the dealers you are watching, the push address your browser hands out, and the
release ids it is asked for covers of do not. Your Discogs token is in neither half. The web
host has a section too — like every web server it logs the requests it answers, and that
belongs said rather than assumed. None of this is new behaviour; it is behaviour that was
not written down.

**And the app now says when it is newer than last time.** These notes have been reachable
since 0.27.0, but only through the version number in the footer — which is to say, only to
somebody who already knew that number was a link. Now a line on the start page says so once,
after an update, and never again for that release. On a first visit it says nothing: you
have not updated from anything, and the first sentence an app tells you should not be a
false one.

**A note on the last one in the list.** This project has a test that fails if a German
comment appears anywhere in the source. It reported none while 130 sat in 74 files — a
regex literal containing a quote derailed its scan, two comment lines counted as two
comments instead of one paragraph, `.mjs` was outside its search, and eight of its German
words are also English words, which had forced its threshold so high that most short
comments slipped under it. All four are fixed and all 130 are translated. Nothing you can
see changed; a guarantee that was being reported as kept now is.

### Added

* **ui:** sagen, dass die App neuer ist als beim letzten Mal ([6c7a256](https://github.com/misterhonk/fidelity/commit/6c7a256ee6d7d52d0677326ffc8893d55ecfeef7))


### Fixed

* **i18n:** die Wache war grün und hat 130 deutsche Kommentare übersehen ([8a12784](https://github.com/misterhonk/fidelity/commit/8a12784fba41e1617799f79ee8c859a26c39cab7))
* **ui:** [@container](https://github.com/container) gehört auf den Kasten, dessen Breite der Inhalt hat ([c7ebfcc](https://github.com/misterhonk/fidelity/commit/c7ebfcca21f7207e669f3a337b40720d086cd8e8))
* **ui:** den Hub im Datenschutzhinweis benennen ([2e4f3a5](https://github.com/misterhonk/fidelity/commit/2e4f3a5e7e2706411e7b47440e3047d6132fbe7b))

## [0.27.1](https://github.com/misterhonk/fidelity/compare/v0.27.0...v0.27.1) (2026-09-11)

The narrow screens — basket, places, the legal pages, this one — sit in the middle again.

0.27.0 anchored them to the left, which held the edge still and stuck a 48rem column to the
left third of a wide monitor. Centring them brings back the objection they were moved for:
when a block is centred, its **width is its left edge**. So they are centred *and* all the
same width now, which the previous release had not fixed — among the narrow screens alone
there were four: 48rem for the basket and the legal pages, 42rem for the setup, 36rem for
these notes and for in-store. Four widths are four edges, only noticed more slowly.

Two edges left in the whole app, then: the wide container that the navigation bar shares,
and the one narrow column. Neither moves.

### Fixed

* **ui:** schmale Seiten wieder zentriert — aber alle gleich breit ([276b036](https://github.com/misterhonk/fidelity/commit/276b0360c6ffde924802f0aa3e55d15783a0619f))

## [0.27.0](https://github.com/misterhonk/fidelity/compare/v0.26.0...v0.27.0) (2026-09-11)

The release where the app stops moving under you — and where these notes start being
readable from inside it.

**One measure, everywhere.** Clicking through the five collection tabs used to shift the
whole page sideways every time: five tabs, four widths (110, 90, 80 and 48rem), all of them
centred. The navigation bar sat at 48rem and so lined up with the content on no screen at
all — six different left edges across thirteen screens. A width belongs to an *area*, not to
a page; two views of the same collection should not be a house move. Measured at 1800 px
afterwards: thirteen screens, one left edge.

What has to stay narrow — a basket, a privacy page — now keeps its measure **inside** the
shared container and sits against the left edge instead of floating in the middle. That is
the visible trade: a receipt no longer centres itself, so the edge holds still.

**And the version number in the footer is a link now.** It leads to what changed in the
build you are running — this paragraph, in fact. The commit lists below stay in the
repository, where they were written for.

> From this release the notes are written in English. Up to 0.26.0 they came from this
> project's own commits and are German; they are shown as they were written rather than
> rewritten after the fact.

### Added

* **ui:** was in dieser Ausgabe neu ist, in der App nachlesbar ([760a11e](https://github.com/misterhonk/fidelity/commit/760a11e290493ff315cf3cf946df1e10bccf25d4))


### Fixed

* **ui:** ein Maß für die ganze App, statt eines je Seite ([28a4ef8](https://github.com/misterhonk/fidelity/commit/28a4ef8e2fbe28054772974a09ea1f748ec79411))

## [0.26.0](https://github.com/misterhonk/fidelity/compare/v0.25.1...v0.26.0) (2026-09-11)

Die Ausgabe, in der die App **sagt, was sie tut** — und zugibt, was sie nicht tun kann.

Der Keeper frischt Sammlung, Wantlist, beobachtete Läden und den Horizont seit je beim
Öffnen auf, beim Zurückkehren in den Tab und alle zwanzig Minuten. Nur stand davon nichts
auf dem Schirm. Jetzt nennt die Zeile den Schritt beim Namen, und daneben steht, was sich
**nicht** von selbst auffrischt: ein Dig, weil er zwei bis vier Minuten und hundert
Abfragen kostet, und Bestellungen, weil Discogs sie nicht herausgibt.

**Drei Korrekturen, die alle an echten Daten aufgefallen sind:**

- **Was bei Discogs verschwindet, verschwindet auch hier.** 26 Wantlist-Einträge lokal,
  24 bei Discogs — der Abgleich schrieb jede gelesene Zeile und nahm nie eine weg. In der
  Sammlung war das mehr als kosmetisch: „besitze ich schon" ist ein harter Filter, eine
  verkaufte Platte hätte sich in jedem künftigen Dig selbst ausgeblendet.
- **Drei Läufe desselben Ladens sahen identisch aus.** Jetzt stehen Uhrzeit und Art dabei
  — eine Null bei „nur das Neue" heißt etwas anderes als eine Null nach einem
  vollständigen Durchgang.
- **Die Händler-Erkennung behauptete etwas Unmögliches.** `GET /marketplace/orders` ist
  die Verkäuferseite; für jemanden, der nur kauft, findet diese Quelle nie etwas.

**Und eine Bestellung lässt sich jetzt einlesen.** Eine Nummer von
`discogs.com/sell/purchases`, eine Anfrage, und alle Platten der Bestellung stehen auf
der Kaufliste — mit der Ankunftsfrage aus 0.25.0. Gespeichert wird dabei weder der Preis
noch die versprochene Note noch die Adresse des Verkäufers; das Schema an der Grenze
nennt diese Felder gar nicht erst.

### Added

* **dealers:** eine Bestellung einlesen — eine Nummer statt drei Haken ([b85dc39](https://github.com/misterhonk/fidelity/commit/b85dc3965590b2b263a73957577d7fcc1ff3a2e1))
* **ui:** sagen, dass gerade aktualisiert wird — und was nicht ([0b4b73d](https://github.com/misterhonk/fidelity/commit/0b4b73d44313814227a1f2fea71429c50c7a175c))


### Fixed

* **dealers:** die Händler-Erkennung behauptete etwas, das nicht eintreten kann ([cc0c9e5](https://github.com/misterhonk/fidelity/commit/cc0c9e54fc7273beace12cbda086c69a267f72a1))
* **dig:** drei Läufe desselben Ladens sahen identisch aus ([69716dd](https://github.com/misterhonk/fidelity/commit/69716dda756306686b75023d9b4e25b115fb59d7))
* **sync:** was bei Discogs verschwindet, verschwindet auch hier ([2b9fae5](https://github.com/misterhonk/fidelity/commit/2b9fae553ebb133550da98587189552bcfb89d28))

## [0.25.1](https://github.com/misterhonk/fidelity/compare/v0.25.0...v0.25.1) (2026-09-11)

**`docs/` ist englisch.** Vierzehn nummerierte Dokumente und dreizehn ADRs, rund 6.500
Zeilen — die letzte offene Zeile aus [ADR-010](docs/adr/010-english-base-language.md),
und damit gilt die Sprachregel überall. Die deutschen Dateinamen sind mitgegangen:
`00-KONZEPT.md` heißt `00-CONCEPT.md`, `012-hoerprobe.md` heißt `012-audio-preview.md`.
Ein englischer Text unter einer deutschen Adresse ist genau die halbe Sache, gegen die
jene ADR argumentiert.

**Die Nummern sind geblieben.** Rund zweihundert Stellen im Code zitieren ein Dokument
über seine Nummer — `docs/02`, `docs/09 §1.1` —, und die ist der stabile Teil. Wer
Lesezeichen auf die alten Dateinamen hat, findet sie über die Nummer wieder.

Am Code hat sich nichts geändert; der einzige Eintrag unten betrifft einen Ablauf, der
grün meldete, ohne etwas geprüft zu haben.

### Fixed

* **deploy:** die Hub-Prüfung hat nichts geprüft und grün gemeldet ([9ecb222](https://github.com/misterhonk/fidelity/commit/9ecb222abca9875e4aa78746a9c888448d6c625c))

## [0.25.0](https://github.com/misterhonk/fidelity/compare/v0.24.0...v0.25.0) (2026-09-11)

Die Ausgabe, in der die App drei Fragen beantwortet, die Discogs nicht beantwortet:
**wo steht die Platte**, **ist meine gerade mehr wert** und **gradet dieser Laden
ehrlich**. Alles davon bleibt auf dem Gerät, und das teuerste Feature der Liste — die
Lagerorte — kostet null Anfragen.

Zwei Dinge, die man beim Aktualisieren wissen sollte:

- **Das IndexedDB-Schema geht von 8 auf 10** (`watched`, `places`, `placements`). Rein
  additiv, die Migration läuft beim ersten Start von selbst, und nichts Vorhandenes wird
  angefasst. Kein MAJOR, weil nichts von Hand nachzuziehen ist.
- **Lagerorte kennen kein Löschen mehr.** Ein aufgelöstes Regal bleibt als Markierung
  liegen, eine heruntergenommene Platte wird als „liegt nirgendwo" geschrieben. Sichtbar
  ist das nirgends — es ist die Bedingung dafür, dass zwei Geräte über den Tresor nicht
  gegenseitig Gelöschtes wiederbeleben.

Verworfen wurde ebenfalls etwas, und das steht in `docs/06`: den Runout vorzulesen statt
abzutippen. `SpeechRecognition` ist verfügbar und sogar geräteintern möglich, aber auf
Wörter trainiert — und `BN-LP-4001-A [ear] M9 RVG` ist keines.

### Added

* **collection:** beobachtete Platten — wenn die eigene im Wert springt ([6e329af](https://github.com/misterhonk/fidelity/commit/6e329affcbb70159ce3ef60bcc5a8e1ee45d4a12))
* **collection:** die Auslaufrille lesen — weil das Cover nicht geht ([ec0d8d0](https://github.com/misterhonk/fidelity/commit/ec0d8d0af0759fac92b1a9393a52c5ffa266b25d))
* **collection:** einen Barcode lesen — und sagen, dass er nicht eindeutig ist ([666f9e1](https://github.com/misterhonk/fidelity/commit/666f9e1b370dcdeaf0f10c4db12b6c344dc59945))
* **collection:** Lagerorte reisen mit — und Löschungen reisen mit ihnen ([0f8d63f](https://github.com/misterhonk/fidelity/commit/0f8d63fcce2d83490338141c114b34579bdcc00e))
* **collection:** wo die Platte steht — Orte, Regale, Kisten ([199c099](https://github.com/misterhonk/fidelity/commit/199c099529f4840d21e7c636f181148a596807df))
* **dealers:** gradet dieser Laden ehrlich — aus den eigenen Käufen ([fc917ce](https://github.com/misterhonk/fidelity/commit/fc917ce65345560d088a1eb9fc3184e096374a54))
* **watch:** nicht nur "ein Angebot weniger", sondern welches ([4e71608](https://github.com/misterhonk/fidelity/commit/4e716080907dbd3db34f977d1afd97070fc435cc))

## [0.24.0](https://github.com/misterhonk/fidelity/compare/v0.23.0...v0.24.0) (2026-09-11)


### Added

* **ui:** der Stapel — dieselben Funde, einer nach dem anderen ([c0ec07e](https://github.com/misterhonk/fidelity/commit/c0ec07e1843e20647e19be13459e95218e1b817b))
* **ui:** die Hörprobe im Stapel — nach ADR-012 ([912ad40](https://github.com/misterhonk/fidelity/commit/912ad4049034ff42b96a44b5b8b8281e3717540f))


### Fixed

* **ui:** einen Weg in den Stapel, den man nicht kennen muss ([55109db](https://github.com/misterhonk/fidelity/commit/55109db258e9df919378ab980a31c68515e46d1b))
* **ui:** Symbole auf die Knöpfe des Stapels — und zwei Fehler, die dabei auffielen ([e45eb48](https://github.com/misterhonk/fidelity/commit/e45eb48fcf0e9ac2a7223f2e3bf192372f4327b3))

## [0.23.0](https://github.com/misterhonk/fidelity/compare/v0.22.0...v0.23.0) (2026-09-10)


### Added

* **hub:** eine Fundliste teilen, die der Hub nicht lesen kann ([7dc489d](https://github.com/misterhonk/fidelity/commit/7dc489d894a15ee04a674eff6dc4efc367518039))
* **hub:** eine Fundliste verschicken, und einen Link öffnen, ohne die App zu haben ([f88657e](https://github.com/misterhonk/fidelity/commit/f88657e0585b3abd223e6763249d569129d8c776))


### Fixed

* **i18n:** fünfzehn deutsche Fehlermeldungen aus dem Tresor holen ([920c9bf](https://github.com/misterhonk/fidelity/commit/920c9bf3dda907d67d40b374f4d12b9e08ad5224))
* **i18n:** zwölf deutsche Sätze, die aus dem Skript auf den Schirm kamen ([e5232b4](https://github.com/misterhonk/fidelity/commit/e5232b4049d39dfd68dd5cfc684f935acdeac5c0))

## [0.22.0](https://github.com/misterhonk/fidelity/compare/v0.21.0...v0.22.0) (2026-08-14)


### Added

* **ui:** das Cover so groß zeigen, wie es überhaupt zu haben ist ([3a841b2](https://github.com/misterhonk/fidelity/commit/3a841b24570a4d84d9b633a6e27df7be8eac0c03))
* **ui:** einen Weg nach oben, und die Wantlist zeichnet nicht mehr alles ([b5c580f](https://github.com/misterhonk/fidelity/commit/b5c580f740e0ab38c07d0cd57b82ef9d8e5ebc6c))


### Fixed

* **auth:** ohne Token führt jeder Weg zur Einrichtung, nicht ins Leere ([5a08e27](https://github.com/misterhonk/fidelity/commit/5a08e2727c272f4bf476ae2a2d2caee6794652e3))

## [0.21.0](https://github.com/misterhonk/fidelity/compare/v0.20.0...v0.21.0) (2026-08-14)


### Added

* **dealers:** einen Balken anklickbar machen und zeigen, was dahintersteckt ([0063481](https://github.com/misterhonk/fidelity/commit/0063481694475793677601de7f0703bbf974c33c))


### Fixed

* **dig:** keinen Freispruch aussprechen, für den die Grundlage fehlt ([d9c3a98](https://github.com/misterhonk/fidelity/commit/d9c3a98de31ef325dd4face49e7793e1bb418551))
* **ui:** dem Release-Sheet auf breiten Schirmen Platz geben ([58506ed](https://github.com/misterhonk/fidelity/commit/58506ed0301c3908222ce4f51a4fb063466a60ce))


### Changed

* **hub:** einen Knopf mit vier Stellungen statt zweier Haken ([9662261](https://github.com/misterhonk/fidelity/commit/9662261765c689ff9a81cdce0bf4b41b0eb455ee))

## [0.20.0](https://github.com/misterhonk/fidelity/compare/v0.19.1...v0.20.0) (2026-08-13)


### Added

* **watch:** dem Service Worker eine Stimme geben ([80382a5](https://github.com/misterhonk/fidelity/commit/80382a52089b95f2e40cf8334d32c9abac760b88))
* **watch:** sagen, wer angemeldet ist, bevor es klingelt ([1e58ab7](https://github.com/misterhonk/fidelity/commit/1e58ab799eaa78df31d0536480f547d64c5cca2f))


### Fixed

* **watch:** eine gescheiterte Zustellung zählen und benennen ([b23316d](https://github.com/misterhonk/fidelity/commit/b23316df7190664d6e796379b04db8c274db6a57))

## [0.19.1](https://github.com/misterhonk/fidelity/compare/v0.19.0...v0.19.1) (2026-08-13)


### Fixed

* **horizon:** was schon lokal liegt, dem Hub nachreichen ([5333793](https://github.com/misterhonk/fidelity/commit/5333793e44c8e42a285030a9723f5bd3d0b40e28))

## [0.19.0](https://github.com/misterhonk/fidelity/compare/v0.18.1...v0.19.0) (2026-08-13)


### Added

* **hub:** einmal klingeln lassen, statt auf einen Händler zu warten ([5c55f15](https://github.com/misterhonk/fidelity/commit/5c55f1515a0340114d0deac7dfec43b050855338))
* **sync:** den Ablageort des Vaults aus der Passphrase ableiten ([9bf11eb](https://github.com/misterhonk/fidelity/commit/9bf11eb0387791f74cd5857c9843fd7e2f22d844))

## [0.18.1](https://github.com/misterhonk/fidelity/compare/v0.18.0...v0.18.1) (2026-08-13)


### Fixed

* **hub:** POST durch den Vorabflug lassen, sonst meldet sich kein Gerät je an ([2060278](https://github.com/misterhonk/fidelity/commit/2060278583c9034bd4aec98854b874cdeeb96dbf))
* **i18n:** der Fundmeldung das "hier" nehmen, das in der Hälfte der Fälle falsch ist ([d1f0ec0](https://github.com/misterhonk/fidelity/commit/d1f0ec07fe1d1166dd6772c48b28934602f5e18c))

## [0.18.0](https://github.com/misterhonk/fidelity/compare/v0.17.0...v0.18.0) (2026-08-13)


### Added

* **hub:** den Hub neben die App stellen, statt neben den Schreibtisch ([6cd5357](https://github.com/misterhonk/fidelity/commit/6cd53574b7d41b3968e4fd275938121acfea5174))


### Fixed

* **hub:** auf node 22 umstellen, statt an node 18 zu scheitern ([6a853e4](https://github.com/misterhonk/fidelity/commit/6a853e413167cf4d0ba569c64628cdf7751f7c18))

## [0.17.0](https://github.com/misterhonk/fidelity/compare/v0.16.0...v0.17.0) (2026-08-13)


### Added

* **dealers:** the friends question, where the shop list is empty ([7637fa6](https://github.com/misterhonk/fidelity/commit/7637fa62080628c9a9806aae644dd6d3d3b5e3b2))
* **ui:** a link that leaves says so before it is clicked ([14d9173](https://github.com/misterhonk/fidelity/commit/14d9173793c71d9477f17f53cc496feb0a98bd3d))


### Fixed

* **deploy:** ship a release because it exists, not because an action said so ([8a1c138](https://github.com/misterhonk/fidelity/commit/8a1c138cba3d29c0cb74c222b2655839dc79a9fb))
* **ui:** a cover you want leads to your own row, not to Discogs ([0fc4e5c](https://github.com/misterhonk/fidelity/commit/0fc4e5c68726e796e82012d68775d2d90027f8f9))

## [0.16.0](https://github.com/misterhonk/fidelity/compare/v0.15.0...v0.16.0) (2026-08-12)


### Added

* **collection:** fetch what a record actually is, once per record ([c28d561](https://github.com/misterhonk/fidelity/commit/c28d56160a45a0685fa9c5afd8fe6a0c617a67d4))
* **collection:** open your own record from the start screen, and follow a name ([97c68dc](https://github.com/misterhonk/fidelity/commit/97c68dcd45009571e411652f89afb3268cf21425))
* **collection:** show the pressing detail the sync already paid for ([5157a2a](https://github.com/misterhonk/fidelity/commit/5157a2a781d972a09f808dd27e188a30c230abc1))
* **collection:** what it goes for, and what the cataloguers wrote down ([ef2dd6e](https://github.com/misterhonk/fidelity/commit/ef2dd6ef6f426f81277f99df2251f9e8fd8dc5e3))

## [0.15.0](https://github.com/misterhonk/fidelity/compare/v0.14.0...v0.15.0) (2026-08-12)


### Added

* **watch:** let a hub say when a shop got records, with the app closed ([f2a5a33](https://github.com/misterhonk/fidelity/commit/f2a5a3348510351dfa7601b1d40a8c3ee0f6d46b))

## [0.14.0](https://github.com/misterhonk/fidelity/compare/v0.13.0...v0.14.0) (2026-08-12)


### Added

* **pwa:** write the service worker, instead of having it written ([10492f9](https://github.com/misterhonk/fidelity/commit/10492f931a4c0899d9b96b9c5b9bae131920c0cd))
* **ui:** pick the countries a dig should skip, instead of spelling them ([b244329](https://github.com/misterhonk/fidelity/commit/b244329bcb6a5886ed8d5b461eef28182c681bb1))


### Fixed

* **deps:** serve the fonts from this repository, not from Google ([438d735](https://github.com/misterhonk/fidelity/commit/438d735c674da95ddd3cbf77ccc9a4f2206744b1))
* **i18n:** the home screen counted records in German on the English build ([c73237e](https://github.com/misterhonk/fidelity/commit/c73237e73b70f8df90d7fcc84065debd3019ff10))
* **pwa:** register the cover cache, which the worker never reached ([d55d6a1](https://github.com/misterhonk/fidelity/commit/d55d6a19bbcf56f95a45f14ffeab38338c6a4a40))

## [0.13.0](https://github.com/misterhonk/fidelity/compare/v0.12.0...v0.13.0) (2026-08-12)


### Added

* **collection:** carry the wantlist note, all the way into the shop ([9de2a0b](https://github.com/misterhonk/fidelity/commit/9de2a0be94da952117f946ec1865d0feac7e77c8))
* **collection:** give the wantlist its sleeves, and its language back ([f2f1d7d](https://github.com/misterhonk/fidelity/commit/f2f1d7d2ff2b6c42587b3c231e3c64032ea060c3))
* **collection:** show which shelf a record sits on, and let it move ([908206c](https://github.com/misterhonk/fidelity/commit/908206ceebd01c79c1e84f748f09d1d69ebe136f))
* **sync:** look again the moment somebody comes back to the app ([7799809](https://github.com/misterhonk/fidelity/commit/779980999551e90ce3b6b7a3e862c47308dbb96c))
* **sync:** read the whole collection, so a changed rating can arrive at all ([242e02f](https://github.com/misterhonk/fidelity/commit/242e02f67190961848b5153762d061bee63f379a))
* **ui:** put the shelf's own state on one line and its controls on another ([260ce58](https://github.com/misterhonk/fidelity/commit/260ce58a5aab9049365b645c26e96f3a9e0f2925))
* **ui:** send a change at once, say what became of it, and warn before deleting ([3d2d41a](https://github.com/misterhonk/fidelity/commit/3d2d41a2c17bf2cc02b30ca8e942509e134dc27e))


### Fixed

* **collection:** a record owned twice was quietly one record ([88d1f24](https://github.com/misterhonk/fidelity/commit/88d1f24787a97c1634e5ae875bc0ee0e2f3be6e0))
* **ui:** a comma could not be typed into the blocked-countries field ([42c0f39](https://github.com/misterhonk/fidelity/commit/42c0f39a8535c5063c7fa656573837d0c2172fd8))

## [0.12.0](https://github.com/misterhonk/fidelity/compare/v0.11.0...v0.12.0) (2026-08-12)


### Added

* **collection:** note the condition of your own copy, in Discogs' own words ([70e99fc](https://github.com/misterhonk/fidelity/commit/70e99fc9f1b9b9c29283a03b5bf4756d1b18c413))
* **collection:** put a bought record on the shelf, and take one off it ([f178bdb](https://github.com/misterhonk/fidelity/commit/f178bdb88d76e881fa56481b18061f3da1a51d49))
* **collection:** rate a record you own, and get it to Discogs afterwards ([3914f68](https://github.com/misterhonk/fidelity/commit/3914f688c4432f5283903399639a520f86ed0c9c))
* **collection:** show what the shelf is worth, and write down why any of this writes ([f248b4d](https://github.com/misterhonk/fidelity/commit/f248b4de846645244b89e8cad19d807d23239ead))
* **collection:** want a record without leaving, and stop wanting it ([1481a49](https://github.com/misterhonk/fidelity/commit/1481a498becfba366f0cdebb1e19e23d9c577c7c))
* **discogs:** let the client write, and refuse to repeat what it must not ([b01029a](https://github.com/misterhonk/fidelity/commit/b01029af06c6d83eb3bc996df4758050e9231e1d))
* **ui:** give a record of your own a page, instead of sending it to Discogs ([4ea81fc](https://github.com/misterhonk/fidelity/commit/4ea81fc833958945b280ae05857a6f98bef2adee))
* **ui:** one typeface set, and three families instead of seven ([6c6139b](https://github.com/misterhonk/fidelity/commit/6c6139b083559b6f9c254d6f9ea31b8e5ad479ae))
* **ui:** say what the sheet's buttons do, and give the cover the room it earns ([227a59b](https://github.com/misterhonk/fidelity/commit/227a59b4c7c091d918ab098bce8f5e05d3c88618))


### Fixed

* **ui:** the app set its numbers in two different monospace faces ([626eaa6](https://github.com/misterhonk/fidelity/commit/626eaa66310889269e4aae2a12920f4d308adf92))

## [0.11.0](https://github.com/misterhonk/fidelity/compare/v0.10.0...v0.11.0) (2026-08-11)


### Added

* **deploy:** a dry run that writes nothing, and a base path that is not the root ([e125ae2](https://github.com/misterhonk/fidelity/commit/e125ae2a48a386d9b398b8ae8a466ae0c204ce35))
* **ui:** sort the shelf in both directions ([f691833](https://github.com/misterhonk/fidelity/commit/f6918331740691fc48524f9e1b0454c751dc0cba))


### Fixed

* **deploy:** keep the last three releases, not three arbitrary ones ([1d83d5d](https://github.com/misterhonk/fidelity/commit/1d83d5d45c5fc8fcfe3323b8d1383812d222548c))
* **deploy:** name the environment, or the secrets stay invisible ([fd5f152](https://github.com/misterhonk/fidelity/commit/fd5f1521253a19afd85f2e5dfb9f5474b253a2d7))
* **deploy:** RewriteBase, or Apache puts the filesystem in the address bar ([d07e7fb](https://github.com/misterhonk/fidelity/commit/d07e7fbd8b2324f39ab4cfbed17ef8f0a5019d90))
* **deploy:** say 'delivered but unreachable' instead of just failing ([4dea143](https://github.com/misterhonk/fidelity/commit/4dea1439eac9a89ca4a7b8ca0d66e31c917d99ca))
* **deploy:** take the base path from a variable or a secret ([0c584ce](https://github.com/misterhonk/fidelity/commit/0c584ce837fe171d57230a50960589db2addf801))
* **pwa:** the built page had no title element at all ([498a0e8](https://github.com/misterhonk/fidelity/commit/498a0e801cdc6315eb1ec8fc7c191fe17d307576))
* **pwa:** the install sheet never saw the manifest, so it drew a W ([54f50e3](https://github.com/misterhonk/fidelity/commit/54f50e39c1405adc4d481c199ffc5b402d611aaa))

## [0.10.0](https://github.com/misterhonk/fidelity/compare/v0.9.0...v0.10.0) (2026-08-11)


### Added

* **i18n:** account, collection and search speak English ([5081b71](https://github.com/misterhonk/fidelity/commit/5081b714fef47bfe9f457ea099012eaf10fd8a06))
* **i18n:** all five sections speak English — dig, basket, collection, shops, start ([fda311f](https://github.com/misterhonk/fidelity/commit/fda311fd862bc931d0c3ee8ba503bd6ec02019b2))
* **i18n:** English addresses, and the old ones keep working ([63aec42](https://github.com/misterhonk/fidelity/commit/63aec4264209d8d31c27c4ee23a7f49564b02e3b))
* **i18n:** the app speaks English, and picks German when the device asks ([00c6175](https://github.com/misterhonk/fidelity/commit/00c6175ef5cd4888219c5ce340be4ea848f5cae5))
* **i18n:** the Barry sentence is written where it is read, in both languages ([a5a33ca](https://github.com/misterhonk/fidelity/commit/a5a33cad176fde681bfcb367cf65ba24614e98d1))
* **i18n:** the last screens — onboarding, demo, in-store, privacy, legal ([46ceb8d](https://github.com/misterhonk/fidelity/commit/46ceb8d1a3451f59c95f4e287dfb5c2a472c7e68))
* **i18n:** the pressing warnings, the hub failures, and the last German comment ([109bd0e](https://github.com/misterhonk/fidelity/commit/109bd0ee1223a89ff76f9d166e5605a8ff60e058))
* **i18n:** the rest of the settings, the shared notices and the manual ([186aa37](https://github.com/misterhonk/fidelity/commit/186aa37f3783374d0eba36f02b8aa31cfb30eb59))
* **i18n:** the settings speak English, index and chrome first ([af329af](https://github.com/misterhonk/fidelity/commit/af329af7111526d1fa74be895e121408db3daac6))
* **ui:** make the dark side legible, and give the app a surface ([d025877](https://github.com/misterhonk/fidelity/commit/d025877a0b03869d559f9468f02dcb7babe7760f))


### Fixed

* **deploy:** a release-please tag triggers nothing, so call the workflows ([d497d2f](https://github.com/misterhonk/fidelity/commit/d497d2fd4ccffcaab0e89111f476ad5677589028))
* **i18n:** finish the translation, and stop trusting word lists ([63fee5f](https://github.com/misterhonk/fidelity/commit/63fee5fb623272ee6601c0e3b5e8c212ae4984b2))
* **i18n:** the record's own page was never translated ([f31f2c8](https://github.com/misterhonk/fidelity/commit/f31f2c80780ba8a5aec92ce4fc7d17ac2e2de185))
* **i18n:** translate what only a screen reader could hear ([7f415af](https://github.com/misterhonk/fidelity/commit/7f415afd3b0eae66fcc2cc82552cc28e09c73df6))
* **pwa:** one key in the config silently disabled the service worker plugin ([7d668ca](https://github.com/misterhonk/fidelity/commit/7d668ca77ca0e59aa06386cbe55192a67566f529))
* **ui:** the setup had two roots in one transition, so it would not load in dev ([e819941](https://github.com/misterhonk/fidelity/commit/e819941d884df8333e54c2d31b0343b58d91aea6))


### Changed

* drop two settings nothing ever read, and correct the record ([bace338](https://github.com/misterhonk/fidelity/commit/bace338bd2f230af68159c3dbdaeb1e971fae1e5))
* **i18n:** split the words by area, so a screen's text rides in its own chunk ([c157b75](https://github.com/misterhonk/fidelity/commit/c157b75d59a5cf44ef3f061ca107312c442e7f7e))

## [0.9.0](https://github.com/misterhonk/fidelity/compare/v0.8.0...v0.9.0) (2026-08-11)


### Added

* **deploy:** a release anybody can use without a toolchain ([6e731c3](https://github.com/misterhonk/fidelity/commit/6e731c30cb49837865ed4f0727258b2aa2976e22))
* **deploy:** switch releases with a symlink, so nobody sees half a build ([40a2bd4](https://github.com/misterhonk/fidelity/commit/40a2bd43f17d3a4307df3c1dfc9f96123f1a462a))
* **deploy:** three ways in, one for each kind of person ([b2c6ecb](https://github.com/misterhonk/fidelity/commit/b2c6ecb760cdb24453ecd99830f4cbb50256544d))
* **watch:** the one job that justifies running a hub at all ([bf82b12](https://github.com/misterhonk/fidelity/commit/bf82b12cc150058043ae71c394fff6b2dd5def3e))


### Fixed

* **demo:** the paste field is visible, and above the records ([db42141](https://github.com/misterhonk/fidelity/commit/db4214162997a7f4bec2a383a61274b6ebf05e2f))
* **deploy:** build the site once, not once per architecture ([2552268](https://github.com/misterhonk/fidelity/commit/2552268f7c270c7982cbbe5a84cee8539b3d1e2a))
* **deploy:** the manual image run could never have pushed anything ([918de50](https://github.com/misterhonk/fidelity/commit/918de508f6ef9e828ef4d450d676a95109ecc843))

## [0.8.0](https://github.com/misterhonk/fidelity/compare/v0.7.0...v0.8.0) (2026-08-11)


### Added

* **dig:** take a Discogs link where the field asked for a username ([f9f732b](https://github.com/misterhonk/fidelity/commit/f9f732b05c836c3919241600f81f52fc8a5761a8))
* **hub:** look for one on this machine, and say when the browser forbids it ([afa4ad9](https://github.com/misterhonk/fidelity/commit/afa4ad9085466ddf31f74cd13f9996c49202487f))
* **hub:** share the covers, since the marketplace will not hand them over ([10ae0f7](https://github.com/misterhonk/fidelity/commit/10ae0f73ebb206ad8589cfbe5dca273fb67d8014))
* **sync:** keep the data current instead of hiding the buttons that do it ([b9b5e60](https://github.com/misterhonk/fidelity/commit/b9b5e60eee0754926e7264bdfce3739e39bb4b6c))
* **ui:** the horizon and the credits belong in the setup, in plain words ([970e286](https://github.com/misterhonk/fidelity/commit/970e286d2e4391b8a1ba937223bdd3ce14ebf527))


### Fixed

* **hub:** say what a hub gives you, not what it does not ([eb5df94](https://github.com/misterhonk/fidelity/commit/eb5df94fb2a060dc7210564ab59b402682cf2107))

## [0.7.0](https://github.com/misterhonk/fidelity/compare/v0.6.0...v0.7.0) (2026-08-10)


### Added

* **auth:** show what the app produces before asking for the key ([b32fe59](https://github.com/misterhonk/fidelity/commit/b32fe59ed652803c678440b970745f7edc2fcafc))
* **dealers:** fetch a shop's logo once for shops scanned before it existed ([7c6f3fb](https://github.com/misterhonk/fidelity/commit/7c6f3fbe29c83fd62037d8af5b5897ba344088bc))
* **demo:** a landing page that shows before it asks ([e8f692b](https://github.com/misterhonk/fidelity/commit/e8f692be589f921ca4be8353d1f640b38a4b5511))
* **demo:** Fidelity without a token, from one or two records ([fc26955](https://github.com/misterhonk/fidelity/commit/fc2695595349c904a94d4d3855ee922704d09454))
* **ui:** put the sleeve first, and fetch the ones the marketplace withholds ([623eb7e](https://github.com/misterhonk/fidelity/commit/623eb7e07930be9a68e56579000d36003dbbf77f))
* **ui:** say what a record physically is ([63deffb](https://github.com/misterhonk/fidelity/commit/63deffbbf76535b9e482f0f609ceba6d16eb2e6d))


### Fixed

* **auth:** answer the first question somebody has about a token ([895d065](https://github.com/misterhonk/fidelity/commit/895d065a36bf5fea997b69204c23302ed6ba1555))
* **ui:** the two screens the cover sweep missed ([8c44437](https://github.com/misterhonk/fidelity/commit/8c444373dd8eea0c451206c3710d1d723c8c676d))
* **ui:** white on the accent in light mode, which is what is readable ([964a7bb](https://github.com/misterhonk/fidelity/commit/964a7bb0680b4438d5da475d641515f5e0c6fdc1))


### Changed

* **ui:** one place to write a price, and a country you can set ([260efd1](https://github.com/misterhonk/fidelity/commit/260efd1814a172386a921ebfecece08abd112850))

## [0.6.0](https://github.com/misterhonk/fidelity/compare/v0.5.0...v0.6.0) (2026-08-10)


### Added

* **basket:** make the dealer's minimum order a number you can act on ([8ee2d16](https://github.com/misterhonk/fidelity/commit/8ee2d16622fb632a04c222a9cc70f454fd82bdb8))
* **basket:** say why there is nothing to suggest, and offer the way out ([4c8c765](https://github.com/misterhonk/fidelity/commit/4c8c7655ff73574a98d64359670c23f6aa2019d3))


### Fixed

* **basket:** read the shipping table for the destination country ([7e72e3d](https://github.com/misterhonk/fidelity/commit/7e72e3d7ceea5110a2b8967777330bf855398ab5))
* **dig:** stop an incremental visit from passing judgement on a whole shop ([ae0fd2a](https://github.com/misterhonk/fidelity/commit/ae0fd2a5e65307433004e73d444372baa0590348))
* **discogs:** pace the whole browser, and stop mistaking a 429 for a cable ([7895acf](https://github.com/misterhonk/fidelity/commit/7895acf3460c57c06eaee00500ad36da469145fb))
* **ui:** hang the basket count on the basket, not beside it ([a1d710b](https://github.com/misterhonk/fidelity/commit/a1d710bd9b01ee9c575e1c6c4f921b027843faab))
* **ui:** put the settings gear on the line the other icons stand on ([b4c0571](https://github.com/misterhonk/fidelity/commit/b4c0571846684dffb421e249abcf571ba2c54006))
* **ui:** the twelve things a walk through the app turned up ([291dea0](https://github.com/misterhonk/fidelity/commit/291dea063ca52f8bc69964b378709e1ca3c8637e))

## [0.5.0](https://github.com/misterhonk/fidelity/compare/v0.4.2...v0.5.0) (2026-08-10)


### Added

* **basket:** take the records already picked out on Discogs ([9f453cf](https://github.com/misterhonk/fidelity/commit/9f453cfbe6a2505934838b3935974ffe391bc9af))

## [0.4.2](https://github.com/misterhonk/fidelity/compare/v0.4.1...v0.4.2) (2026-08-10)


### Fixed

* **ui:** stop three rows running off the right edge of a phone ([30b522a](https://github.com/misterhonk/fidelity/commit/30b522a0873529f028f15be5be622c0de4c8d21f))

## [0.4.1](https://github.com/misterhonk/fidelity/compare/v0.4.0...v0.4.1) (2026-08-10)


### Fixed

* **basket:** keep a basket per shop instead of deleting the last one ([dc55fb0](https://github.com/misterhonk/fidelity/commit/dc55fb0c46be1d172dce3b18dcbb49f80dbdec48))

## [0.4.0](https://github.com/misterhonk/fidelity/compare/v0.3.1...v0.4.0) (2026-08-10)


### Added

* **dig:** fetch only what a shop has listed since the last visit ([fd94338](https://github.com/misterhonk/fidelity/commit/fd9433800e93ec97dfea4b002b01ec3bae648a19))

## [0.3.1](https://github.com/misterhonk/fidelity/compare/v0.3.0...v0.3.1) (2026-08-10)


### Fixed

* **ui:** stop the setup saying the same thing twice ([7dbf2c2](https://github.com/misterhonk/fidelity/commit/7dbf2c2e063b4a4a060fbf8654aa10828da2b7e5))

## [0.3.0](https://github.com/misterhonk/fidelity/compare/v0.2.1...v0.3.0) (2026-08-10)


### Added

* **ui:** a setup that runs from the token to the first dig ([6872b24](https://github.com/misterhonk/fidelity/commit/6872b24292dfeeff07fa58f7fe5f39a62db3b7d6))

## [0.2.1](https://github.com/misterhonk/fidelity/compare/v0.2.0...v0.2.1) (2026-08-10)


### Changed

* **ui:** four type sizes, one accent, one grid ([163b0e0](https://github.com/misterhonk/fidelity/commit/163b0e0304fb8f27eeef1beec5b211e29be98059))

## [0.2.0](https://github.com/misterhonk/fidelity/compare/v0.1.0...v0.2.0) (2026-08-10)


### Added

* **auth:** add token entry, identity check and sign-out ([694ea04](https://github.com/misterhonk/fidelity/commit/694ea04fc31275e81b53e3e52601da2b38a29aff))
* **basket:** add the basket, shipping tiers and the optimiser ([5db12ae](https://github.com/misterhonk/fidelity/commit/5db12aeedcbe791cf8a9b1d5e33aa2b6dee9364d))
* **basket:** ask whether the basket is still there ([29d20b2](https://github.com/misterhonk/fidelity/commit/29d20b2988cec333d337dc517acf6f109090da8f))
* **basket:** fill the basket from the shortlist ([b59eef8](https://github.com/misterhonk/fidelity/commit/b59eef8a68d574a6ee72de3a85bb3d1a60361d4e))
* **db:** Dropbox and Drive, with your registration rather than mine ([00cfa81](https://github.com/misterhonk/fidelity/commit/00cfa8160c6f62f78a6adff110fa6a94db42e4a0))
* **db:** the vault — what travels between devices, and what never does ([6b3e9d5](https://github.com/misterhonk/fidelity/commit/6b3e9d5c71d21f29561b566dc79749a4d70afc47))
* **db:** the vault in a file somebody else's client syncs ([d06a8bf](https://github.com/misterhonk/fidelity/commit/d06a8bf58a93967807cd41b053301f8ed88570ad))
* **dealers:** find the shops Discogs already knows you deal with ([1e727c0](https://github.com/misterhonk/fidelity/commit/1e727c01194fc419caf70735c9d3d25ab33190e6))
* **deploy:** app and hub as two Docker services that ignore each other ([874c1a8](https://github.com/misterhonk/fidelity/commit/874c1a8273928cdf8bf605e6325dd704b28cfcdd))
* **dig:** add the credit-graph explorer ([50efe9e](https://github.com/misterhonk/fidelity/commit/50efe9e0b99873f605e065203644334e7c4fe733))
* **dig:** add the style pass and the dealer fingerprint ([94f8533](https://github.com/misterhonk/fidelity/commit/94f8533b3a2680e4fd4ec4cc35534f00bef804aa))
* **dig:** add the Top Five and fold duplicate copies ([d9e5b9c](https://github.com/misterhonk/fidelity/commit/d9e5b9c037b332706c2764b757cc6684f41cddc7))
* **dig:** refresh an expired dig for one request per match ([8e6dc85](https://github.com/misterhonk/fidelity/commit/8e6dc858fed924f8aa39554e84f3a9f1b83ef021))
* **dig:** resume an interrupted scan instead of restarting it ([4a3cfc8](https://github.com/misterhonk/fidelity/commit/4a3cfc86c150b8186a475d9b46ecdb97d5607dba))
* **dig:** scan a dealer and score what comes back ([9871ee0](https://github.com/misterhonk/fidelity/commit/9871ee0e49de91dff35a010540bdce1745c5c8f8))
* **dig:** walk a big shop in thirteen orderings instead of one ([8686481](https://github.com/misterhonk/fidelity/commit/86864817811e0c4134468912cf5b276beb0babff))
* **discogs:** add the paced api client ([3ee88c7](https://github.com/misterhonk/fidelity/commit/3ee88c72dfe173ac6bda18361c7db6fbb1671d90))
* **discogs:** sync collection and wantlist as a delta ([d92c6af](https://github.com/misterhonk/fidelity/commit/d92c6afeb2c92ca10694c1f6170b1125d193850d))
* **horizon:** add staggered revalidation and on-demand master expansion ([0aaf412](https://github.com/misterhonk/fidelity/commit/0aaf412c1fb7582ea53a3243a7ff1db23eb0cd56))
* **horizon:** expand the collection into release-id sets ([8b4b4da](https://github.com/misterhonk/fidelity/commit/8b4b4da510094b0ba5928497dea8f60cd21a790c))
* **horizon:** harvest credits off the favourite records ([5914d6d](https://github.com/misterhonk/fidelity/commit/5914d6d9ef4dd602e56c029b02e4fea4a1897717))
* **hub:** add the optional hub — horizon cache and shipping ladders ([9ecee9f](https://github.com/misterhonk/fidelity/commit/9ecee9f10118496fa3e2ca2a82a837c05e177a8e))
* **hub:** the vault — one block per person, unreadable to the hub ([f51b31e](https://github.com/misterhonk/fidelity/commit/f51b31ef272101ac8e65a84d77a63ddcd129bd3c))
* **match:** add the Barry score and the trigram stage ([5921193](https://github.com/misterhonk/fidelity/commit/5921193cd40da63716ff31826ff7ae96f0b39b1d))
* **match:** add the five signals the horizon unlocks ([defe2d9](https://github.com/misterhonk/fidelity/commit/defe2d9893cd2c6dea2b4b29b1b7a37a7b3c757b))
* **match:** add the pressing advice ([619d664](https://github.com/misterhonk/fidelity/commit/619d6646c8bff89a12a09a2f46662668e2a00789))
* **match:** add the price and scarcity signals ([203a502](https://github.com/misterhonk/fidelity/commit/203a502feea617cf81bf4aabbdcb36c57539293f))
* **match:** compute the taste profile and add Deine Landkarte ([9893b8e](https://github.com/misterhonk/fidelity/commit/9893b8e6d220794861d7d20d136133f1765a4f50))
* **match:** make "prefer originals" do something ([4e77a98](https://github.com/misterhonk/fidelity/commit/4e77a98b5ada41d5413e7cc684495b2c3d4a91cb))
* **pwa:** add the offline mode, the coach mark and the in-store screen ([c264d35](https://github.com/misterhonk/fidelity/commit/c264d35fcb8856dc529f87a6bf5333fab63c7649))
* **pwa:** cache covers, and measure the worker honestly ([307ba9b](https://github.com/misterhonk/fidelity/commit/307ba9b567501a1b4e8d1ae70e7c4e197b85ec76))
* **ui:** add a theme switch and stop iOS zooming on focus ([bae08fa](https://github.com/misterhonk/fidelity/commit/bae08fa4a51eed15d2a6ff4a8854729921188f8e))
* **ui:** add an icon set and lift the nav bar off the edges ([acdd7cf](https://github.com/misterhonk/fidelity/commit/acdd7cfc4732c1037d97f6dd0af0fa976bc35857))
* **ui:** add attribution, legal pages, export and real error messages ([ca8636c](https://github.com/misterhonk/fidelity/commit/ca8636cd04034bdb040f2f4d916f4d924a9f8b31))
* **ui:** add the clerk's take, the dealer profile screen ([6020a82](https://github.com/misterhonk/fidelity/commit/6020a823d4fe709f3c6718e095977822d6e9a80e))
* **ui:** add the feedback buttons that calibrate barry ([361238b](https://github.com/misterhonk/fidelity/commit/361238b608e19d64445754b187c0809a10531956))
* **ui:** add the filter bar, sorting and the density switch ([3b584a1](https://github.com/misterhonk/fidelity/commit/3b584a1c36934dd94f9d01c22feae8c921252da1))
* **ui:** add the next step, the a11y audit and honest Lighthouse numbers ([d49cb80](https://github.com/misterhonk/fidelity/commit/d49cb806fd23be9c93f8a9051287d098db7bb2e4))
* **ui:** add the release detail sheet ([75944d4](https://github.com/misterhonk/fidelity/commit/75944d481324971c966235f1566258e0d55d58f4))
* **ui:** add the virtualised list and the command palette ([44d9ba9](https://github.com/misterhonk/fidelity/commit/44d9ba9bec8b15dd415d16a53b5356e26a5211de))
* **ui:** answer "habe ich die schon?" with the record in your hand ([e0ab5eb](https://github.com/misterhonk/fidelity/commit/e0ab5eb5f312a7692ab49ebda69ed87afad88e09))
* **ui:** give the app a navigation and a settings area ([b867450](https://github.com/misterhonk/fidelity/commit/b8674509417107722b74b491cebeac21af03d0c8))
* **ui:** keep a shortlist that outlives the dig ([010b1e9](https://github.com/misterhonk/fidelity/commit/010b1e9d1c3e5a314334072bbf950e0ba56f4760))
* **ui:** let somebody actually set what a dig looks for ([4e77a98](https://github.com/misterhonk/fidelity/commit/4e77a98b5ada41d5413e7cc684495b2c3d4a91cb))
* **ui:** let the data screens use the screen ([2f90594](https://github.com/misterhonk/fidelity/commit/2f9059448ad0a974976f295e8c571fb2e0bfe53a))
* **ui:** let the shortlist change its mind ([0be76ba](https://github.com/misterhonk/fidelity/commit/0be76ba3ba246f1355da7babc84b6e7f6b6934eb))
* **ui:** make the dashboard numbers lead somewhere ([099af2b](https://github.com/misterhonk/fidelity/commit/099af2bc46f9a56fed4c4b4c33021aa09530f4d3))
* **ui:** make the start screen the collection rather than a report ([a61e4b3](https://github.com/misterhonk/fidelity/commit/a61e4b3056fcfa079e7c1780dd5248a2e0bf9195))
* **ui:** Presswerk as the default, and the switch stays ([7ce8940](https://github.com/misterhonk/fidelity/commit/7ce89403c683ab880e0c60e0cbfd8259ed81bf9a))
* **ui:** set the vault up once, then stop thinking about it ([1ca0ac8](https://github.com/misterhonk/fidelity/commit/1ca0ac8dad07c959dd84899b481688a62f40a41f))
* **ui:** show the wantlist ([996a6a5](https://github.com/misterhonk/fidelity/commit/996a6a54d9c2739f155d7bdf5b3f3bb9c37d3acc))
* **ui:** tell the map how much of a label and an artist you actually have ([268b504](https://github.com/misterhonk/fidelity/commit/268b5044e72869998a97cf3b569421c30607b81b))
* **ui:** the match list goes multi-column, and shops are one click ([b4e3cb3](https://github.com/misterhonk/fidelity/commit/b4e3cb3591460df4eecbbf0d9bd779697b13457e))
* **ui:** three type sets, switchable in front of real data ([18cd035](https://github.com/misterhonk/fidelity/commit/18cd035f298cf8eea67084b2bb064a33b86f1e8c))
* **ui:** your records, as a shelf ([a8cb54f](https://github.com/misterhonk/fidelity/commit/a8cb54f563c9e660fa527f9fbbbaacc32a3c0718))
* **watch:** add the watchlist and its cheap change detector ([7b32064](https://github.com/misterhonk/fidelity/commit/7b320646e561d5519f816979ca2ce25986fe01de))


### Fixed

* **basket:** stop silently discarding a shipping table ([5db12ae](https://github.com/misterhonk/fidelity/commit/5db12aeedcbe791cf8a9b1d5e33aa2b6dee9364d))
* **build:** stop the size budget measuring the wrong file ([d49cb80](https://github.com/misterhonk/fidelity/commit/d49cb806fd23be9c93f8a9051287d098db7bb2e4))
* **deploy:** the shell went out with no cache directive at all ([d6f2270](https://github.com/misterhonk/fidelity/commit/d6f22701118261f45a5ceb4588320922c7c8f722))
* **dig:** stop offering a running scan as resumable ([3326723](https://github.com/misterhonk/fidelity/commit/33267239c0450a53552d28d66695052e4dbb5f19))
* **match:** correct the artist cascade and drop an invented weighting ([9c31270](https://github.com/misterhonk/fidelity/commit/9c3127036e062315b96687abc9a9028f0e2de393))
* **match:** stop offering a CD as an upgrade for a CD ([5abef63](https://github.com/misterhonk/fidelity/commit/5abef63df8f91bf7ed45655b0b5eb0b05023b327))
* tag releases as v0.1.0, not fidelity-v0.1.0 ([7d36b1b](https://github.com/misterhonk/fidelity/commit/7d36b1b7349ac5d2e4be8416efc907724f75ffcc))
* **ui:** give every text-link action its 24 pixels ([a713817](https://github.com/misterhonk/fidelity/commit/a713817c9186bb332a31251b8b6609cf6d142526))
* **ui:** give the nav bar the room the home indicator takes ([6892e06](https://github.com/misterhonk/fidelity/commit/6892e0609ab28c7f94768d0bc2bb5713c8c6d355))
* **ui:** make the digs that are kept actually reachable ([4e66aa6](https://github.com/misterhonk/fidelity/commit/4e66aa63ebc010ebfe7750a02eded338756db273))
* **ui:** raise the light-mode accent to step 700 for AA contrast ([fe5dc9d](https://github.com/misterhonk/fidelity/commit/fe5dc9d3d0b28477967cf62f78f665f2e6f06c24))
* **ui:** roll back an optimistic click that did not survive ([86f54e3](https://github.com/misterhonk/fidelity/commit/86f54e3b80b80674ecfeed2bea168e92bdf36c52))
* **ui:** show the navigation on pages that do not ask who is signed in ([c06d716](https://github.com/misterhonk/fidelity/commit/c06d7167b2ba3bec8296eb044c79afd3d6872f4c))
* **ui:** stop hiding dealers that were never scanned ([7b32064](https://github.com/misterhonk/fidelity/commit/7b320646e561d5519f816979ca2ce25986fe01de))
* **ui:** stop reporting real storage as "0 MB" ([b867450](https://github.com/misterhonk/fidelity/commit/b8674509417107722b74b491cebeac21af03d0c8))
* **ui:** stop the footer hiding behind the mobile tab bar ([b867450](https://github.com/misterhonk/fidelity/commit/b8674509417107722b74b491cebeac21af03d0c8))
* **ui:** stop the segmented controls stretching across a monitor ([3a7a144](https://github.com/misterhonk/fidelity/commit/3a7a14456ab0b490f1f354297ab72b3781ffda10))
* **ui:** write the numbers out where they are read as words ([c46a525](https://github.com/misterhonk/fidelity/commit/c46a5258ad30e5137b38175621ef517fce124477))
* **watch:** scanning a shop no longer stops watching it ([0dc657f](https://github.com/misterhonk/fidelity/commit/0dc657ff5ed84d5dea298df6ec098898b88414a3))
* **watch:** stop the first check reporting a whole shop as new ([7b32064](https://github.com/misterhonk/fidelity/commit/7b320646e561d5519f816979ca2ce25986fe01de))
* **worker:** stop throwing away the reason a request failed ([ca8636c](https://github.com/misterhonk/fidelity/commit/ca8636cd04034bdb040f2f4d916f4d924a9f8b31))


### Changed

* **ui:** extract CatalogRunGrid from the detail sheet ([50efe9e](https://github.com/misterhonk/fidelity/commit/50efe9e0b99873f605e065203644334e7c4fe733))
* **ui:** make settings an index with pages behind it ([7863683](https://github.com/misterhonk/fidelity/commit/7863683c4bd5e9bc9f6541191486e5b09fe623c5))
* **ui:** put the reasoning one click behind the number ([db903b5](https://github.com/misterhonk/fidelity/commit/db903b5df0f6fd7f9d85e528154574d6161dae43))
* **ui:** say the same word in the tab and on the page ([92650dd](https://github.com/misterhonk/fidelity/commit/92650dddbafb1ae90756677b1da03fc46c1a3b8e))
* **ui:** stop shipping a component library this app never renders ([c06d716](https://github.com/misterhonk/fidelity/commit/c06d7167b2ba3bec8296eb044c79afd3d6872f4c))
* **worker:** defer the enrichment pass ([619d664](https://github.com/misterhonk/fidelity/commit/619d6646c8bff89a12a09a2f46662668e2a00789))
* **worker:** defer the horizon build, and stop the budget lying ([307ba9b](https://github.com/misterhonk/fidelity/commit/307ba9b567501a1b4e8d1ae70e7c4e197b85ec76))
* **worker:** split the basket and detail sheet out of the worker ([5db12ae](https://github.com/misterhonk/fidelity/commit/5db12aeedcbe791cf8a9b1d5e33aa2b6dee9364d))

## [Unreleased]

## [0.1.0] - 2026-08-09

**M0 · Fundament.** Eine leere, aber vollständig verdrahtete PWA: `pnpm dev`
startet sie, `pnpm build` erzeugt statische Dateien, und alle Prüfungen laufen
durch. Ein Dig ist noch nicht drin – der kommt mit M2.

### Added

- **Nuxt 4.5 als statisch generierte SPA** (`ssr: false`), Vue 3.5, TypeScript
  im `strict`-Modus. Kein Node zur Laufzeit, das Deployment ist ein Docroot.
- **IndexedDB-Datenmodell** über `idb` (~2 KB): neun Stores samt Indizes,
  Präferenzen mit Default-Merge, und der Verfallsjob, der die 6-Stunden-Regel
  der Discogs-ToS durchsetzt – Marktplatzfelder werden genullt, Score, Signale
  und Begründung bleiben.
- **Web Worker mit typisiertem `postMessage`-Protokoll.** Request/Response mit
  offenem Fortschrittskanal und Abbruch über `AbortSignal`. Der Main-Thread
  rendert, sonst nichts.
- **Design Tokens im DTCG-Format** (`tokens/*.json`) → Style Dictionary →
  Tailwind-4-`@theme`. OKLCH durchgehend, Farbschema-Rollen als eine einzige
  `light-dark()`-Deklaration, fluide Typo-Skala mit erzwungenem `rem`-Term
  (WCAG 1.4.4). Dazu Nuxt UI 4.
- **PWA**: Manifest, Maskable-Icons aus den Tokens gerendert, und
  `registerType: 'prompt'` samt Update-Banner – ein stilles `skipWaiting`
  würde den Code mitten in einem laufenden Dig austauschen.
- **Die drei Hub-Ports** (`HorizonSource`, `ShippingProfileSource`,
  `WatchService`) mit lokalen Implementierungen und der Fallback-Kette:
  2 s Timeout, kein Retry, lautloser Rückfall. Ein kaputter oder gar nicht
  vorhandener Hub ist ununterscheidbar (ADR-008).
- **Toolchain**: ESLint 10 mit `@nuxt/eslint`, Prettier, lefthook,
  commitlint, Vitest 4 mit `fake-indexeddb`, Playwright inklusive WebKit und
  `@axe-core/playwright`.
- **CI** mit Bundle-Budget: 120 KB gzip für den ersten sinnvollen Paint,
  Überschreitung bricht den Build. Alle Actions auf Commit-SHA gepinnt.
- **release-please** mit Keep-a-Changelog-Mapping.
- Projektkonzept und vollständige Architekturdokumentation unter `docs/`,
  ADR-001 bis ADR-008, HTML-Onepager und UI-Wireframes (9 Screens).

### Changed

Entscheidungen, die während M0 revidiert wurden – vor dem ersten Release, also
ohne Migrationspfad:

- **Architektur auf reine Client-PWA umgestellt (ADR-007).** Kein Backend,
  keine Datenbank, kein Serverprozess. Grundlage: Discogs erlaubt CORS aus dem
  Browser (`allow-origin: *`, `authorization` erlaubt), am 2026-08-09
  verifiziert. Der eigentliche Gewinn ist das Rate-Limit – es gilt pro IP, im
  Browser also pro Nutzer statt einmal für alle.
- Speicher von PostgreSQL auf IndexedDB umgestellt.
- Auth von OAuth 1.0a auf Personal Access Token
  (`POST /oauth/access_token` ist per CORS gesperrt).
- Katalogdaten: Volldump (10,4 GB) durch bedarfsgesteuerten Horizont ersetzt
  (ADR-005).
- Deployment auf statisches Hosting reduziert.

### Known Issues

- Der erste sinnvolle Paint liegt bei 114 von 120 KB gzip – und das mit einer
  leeren App. Nuxt UI und sein CSS machen den Löwenanteil aus.
- `--fid-accent` erreicht im Light Mode nur 3,09:1 gegen `--fid-bg` und
  verfehlt damit WCAG 2.2 AA für Fließtext. Betroffene Stellen weichen
  vorerst auf `--fid-text` aus.

[Unreleased]: https://github.com/misterhonk/fidelity/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/misterhonk/fidelity/releases/tag/v0.1.0
