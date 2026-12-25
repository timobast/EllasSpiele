# Ellas Spiele

Zwei Browser-Spiele, zusammen mit Claude programmiert:

- **Wettrennen**: Lauf gegen Fuchs, Hase und Bär, sammle Münzen und Blitze, spring über Hürden und weich Pfützen aus.
- **Heuballen-Turm**: Lass schwebende Heuballen im richtigen Moment fallen und bau einen Turm, so hoch du kannst.
- **Geschenke-Lauf**: Hol links die Geschenke unterm Weihnachtsbaum und trag sie rechts zum Haus. Spring über Schneebälle und weich Eiszapfen aus. Wer nach 3 Minuten mehr Geschenke hat, gewinnt (allein gegen Wichtel Willi).
- **Schlittenrennen**: Saus gegen Willi und Fuchs den Berg hinunter, lenk um die Tannen, flieg über Schanzen und hol dir mit Zuckerstangen Turbo.
- **Pinguin-Rutschpartie**: Auf einer schmelzenden Eisscholle schubst man die anderen Pinguine ins Wasser. Der letzte Pinguin auf der Scholle gewinnt. Steuerung mit Pfeiltasten oder Finger-Joystick, Schubsen mit Leertaste oder Knopf.
- **Winter-Hüpfabenteuer** (Querformat): Jump & Run durch eine Winterlandschaft mit Abgründen, Plattformen, Sternen und Schneemännern bis zum Weihnachtsbaum. Allein Level für Level schwieriger, zusammen ein Wettrennen durch dasselbe Level. Auf dem Handy liegen die Knöpfe auf dem Spielfeld.
- **Schneeballschlacht 3D** (Querformat): Dorfplatz in 3D mit Schneemauern, Tannen und Häusern. Schneebälle werfen, springen, nach 3 Treffern kurz eingeschneit. 2 Minuten, die meisten Treffer gewinnen. Allein gegen Willi, Frosti und Flocke oder zusammen.
- **Mal-Wettbewerb**: Alle bekommen dasselbe Wort und malen es in 1, 2 oder 3 Minuten. Danach werden die Bilder ohne Namen mit 1 bis 5 Sternen bewertet, die meisten Sterne gewinnen. Allein bewertet eine Jury aus Willi, Frosti und Flocke.
- **Zusammen spielen (bis zu 6)**: Alle denken sich ein gemeinsames Geheimwort aus (z. B. `EINHORN7`), tippen es ein und drücken „Verbinden“. Wer zuerst da ist, wird Gastgeberin, und alle anderen werden automatisch mit ihr verbunden. Mit „Neues Spiel erstellen“ denkt sich das Spiel ein Geheimwort aus, und über „Per WhatsApp einladen“ oder „Link kopieren“ verschickt man einen Link (`…/?raum=WORT`), der direkt ins Spiel führt. Bevor ein Spiel startet, drücken alle auf „Ich bin bereit!“. Erst dann beginnt bei allen gleichzeitig der Countdown. Das klappt übers Internet, auch an verschiedenen Orten.

## Spielen

Auf der Startseite wählt man „Allein spielen“ oder „Zusammen spielen“.

Die Seite läuft über GitHub Pages: `index.html` öffnen, fertig. Es gibt keinen Build-Schritt.

## Technik

- Alles steckt in `index.html` (Canvas + JavaScript).
- Für „Zusammen spielen" verbinden sich die Browser direkt per WebRTC über [PeerJS](https://peerjs.com/) (`peerjs.min.js`, Version 1.5.4, MIT-Lizenz). Zum ersten Finden nutzen sie den öffentlichen PeerJS-Vermittlungsserver. Es gibt keinen Chat, und es wird nichts gespeichert.
- Die 3D-Schneeballschlacht nutzt [Three.js](https://threejs.org/) (`three.min.js`, r128, MIT-Lizenz). Es wird erst geladen, wenn das 3D-Spiel gestartet wird.
- Zum lokalen Testen mit einem eigenen PeerJS-Server: `index.html?peer=127.0.0.1:9000`

## Version

Die Versionsnummer mit Datum und Uhrzeit steht unten auf der Startseite (`<p class="ver">` in `index.html`). Bei jedem Update dort hochzählen und `APPVER` im Code auf dieselbe Nummer setzen: Beim Zusammenspielen müssen alle dieselbe Version haben, sonst zeigt das Spiel einen Hinweis. Außerdem prüft die Seite beim Öffnen, ob es eine neuere Version gibt, und bietet „🔄 Aktualisieren“ an.
