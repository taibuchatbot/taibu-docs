# Seaded

Ava **Seaded** külgriba allosas oleva hammasratta kaudu. Vasakul olevad vahekaardid on loetletud allpool. Kõigi vahekaartide jaoks peale Üldise ja Kohanda peab projekt olema avatud.

![Seaded, Üldine](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-settings.png)

## Üldine

Põhiseaded, mille määrad tavaliselt ühe korra:

- **"Keel"**: **"Äpi keel"**, mida kasutatakse ka uute projektide keelena.
- **"Käivitamine"**: leht, mida näed Taibu avamisel esimesena.
- **"Abitase"**: kui põhjalikult Taibu töö käigus selgitusi annab.
- **"Mootor"**: **"AI-mootor"**, selle **"Sisselogimine"** ja **"GitHub"**.
- **"Uued agendid"**: mootor, mudel ja õigused, millega uus agent alustab.
- **"Projektid"**: **"Projektide kaust"**.
- **"Litsents"**, **"Uuendused"** ja **"Versioon"**.
- **"Lähtesta"**: **"Lähtesta äpp"** kustutab äpi seaded ja projektide loendi. Kettal olevaid faile ei kustutata.

## Kohanda

Siin saad muuta Taibu välimust ja käitumist. Neid seadeid võid muuta igal ajal.

![Seaded, Kohanda](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-customise.png)

- **"Välimus"**: **"Tume teema"** ja **"Eelvaade"**, kus näed valitud kujundust vestluses.
- **"Käitumine"**: näiteks tehniliste üksikasjade kuvamine vestluses.
- **"Soovitused"**: vestluse kõrval kuvatavad soovitused, kolm asja, mida tasub täna teha, ja mootorisoovitused.
- **"Tähistamine"**: väikeste võitude tähistamine, kui midagi valmis saab.
- **"Kodu"**: **"Kodu paigutus"** → **"Kohanda Kodu"**. Vaata [Kodu](home.md).
- **"Häälassistent"**: AssemblyAI võti, hääl ja dikteerimise töötlemise koht. Loe lähemalt altpoolt.

## Häälassistent

**Seaded → Kohanda → "Häälassistent"** lülitab sisse häälvestluse Taibuga.

![Seaded, Kohanda, Häälassistent](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-voice-settings.png)

- **"AssemblyAI API võti"**: kleebi oma võti ja vajuta **"Salvesta"**. **"Ava AssemblyAI"** viib sind aadressile assemblyai.com, kust saad võtme hankida. **"Testi"** kontrollib, kas AssemblyAI aktsepteerib võtit, ja **"Eemalda"** kustutab selle.
- **"Häälassistent"**: sisse- ja väljalülitamise lüliti, millega juhid oma privaatsust. Kui häälassistent on sisse lülitatud, töötleb AssemblyAI oma EL-i serverites sinu kõnet ja assistendi häälvastuseid. Kui lülitad selle välja, ei saadeta sinna midagi.
- Kui võtit pole salvestatud, jäävad ümmargune häälnupp ja helilaine nupp peidetuks. See on tavapärane ega viita veale.
- **"Hääl"**: millise häälega Taibu sulle valjusti vastab.
- **"Dikteerimine"**: kus sõnumikasti mikrofoninupu abil kõne tekstiks muudetakse, kas **"See arvuti"** või **"AssemblyAI"**. Selles arvutis dikteerimiseks pole võtit vaja ja sinu hääl ei lahku arvutist.

Vaata [Hääl- ja ekraanijuhtimine](voice-assistant.md).

## Minu ettevõtte DNA

Kõik, mida Taibu sinu ettevõtte kohta teab, on koondatud viiele kaardile: **"Kes sa oled ja mida müüd"**, **"Sinu kliendid"**, **"Selle kvartali prioriteedid"**, **"Bränd ja suhtlusstiil"** ning **"Tööriistad, mida kasutad"**. Neid loevad kõik agendid. Võid kaarti ise muuta või vajutada **"Uuenda Taibu abil"**, et agent aitaks sul selle ümber kirjutada. Kaart, mida sinu tiim jagab sinuga õigusega **"Saab kasutada"**, on kirjutuskaitstud ja näitab, kes seda jagas.

![Minu ettevõtte DNA](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-business-dna.png)

## Minu isikupära

See kirjeldab, kuidas sa kirjutad, otsuseid teed ja töötad. Taibu õpib seda sinu enda mustanditest ning muudab kirjeldust ainult sinu nõusolekul. **"Õpi mu hiljutisest tööst"** loeb su hiljutisi mustandeid ja pakub uuendusi. Midagi ei salvestata enne, kui oled nõus. Siin asuvad ka sinu kirjutamisnäidised. Vaata [Sinu andmed](your-data.md).

## Mälu

Kõik, mida Taibu mäletab, koos otsingu-, muutmis- ja importimisvõimalusega. Vaata [Mida Taibu mäletab](memory.md).

## Ühendused

Tööriistad ja teenused, millele sinu agendid ligi pääsevad. Vaata [Ühendused ja võtmed](connections.md).

## Võtmed

Selle projekti API võtmed. Ära kunagi kleebi võtit vestlusse, vaid lisa see siia. Vaata [Ühendused ja võtmed](connections.md).

## Turvalisus

Siin määrad, mida agent ei tohi kunagi teha, milleks peab ta luba küsima, mis jääb sinu kinnitust ootama, milliseid kontrolle taustal tehakse ja mida logitakse. **"Kontrolli kohe"** testib praegu installitud mootori turvalisuse miinimumtaset. Projekti turvarežiimi saad sisse lülitada siin või tiitliribal oleva kilbi kaudu. Vaata [Turvalisus](security.md).

![Seaded, Turvalisus](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-safety.png)

## Tegevuslogi

Ülevaade sinu ja su agentide tegevusest: mida küsiti, milliseid tööriistu käitati ja milliseid faile muudeti. Logi jääb sellesse arvutisse ning seda ei saa äpist välja lülitada. Tervikluse kontroll tuvastab salvestatud kirjete muutmise. **"Ekspordi kuvatav"** salvestab parajasti kuvatava vaate.

## Litsents

Sinu litsents ja arvutid, milles seda kasutatakse. Administraatorid näevad siin ka litsentside loendit, arveldust ja sõbra kutsumise võimalust. Vaata [Litsents ja arveldus](licence.md) ning [Kutsu sõber](refer-a-friend.md).

## Oskused

Oskused, mida see projekt saab kasutada. Iga oskuse jaoks on eraldi lüliti. Vaata [Oskused](skills.md).

## Orbiit

Üks pidevalt uuenev kaart kõigest, millest see Taibu koosneb: agendid, tööriistad, oskused, mälu ja failid ning nendevahelised seosed. Suumimiseks keri, kaardi liigutamiseks lohista ja üksikasjade vaatamiseks klõpsa punktil. **"Otsi kaardilt"** leiab kaardilt kõik ning legendi abil saad eri tüüpi elemente näidata või peita.

![Orbiidi kaart](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-orbit.png)

## Telefon

**"Taibu sinu telefonis"**: saada oma agentidele ülesandeid, loe nende vastuseid ja kinnita mustandeid iPhone'is. Kogu töö jääb endiselt ainult sinu arvutisse. Telefon toimib kaugjuhtimispuldina ja kogu nendevaheline side on otsast otsani krüpteeritud. Vajuta **"Seo telefon"** ja skanni kümne minuti jooksul kood oma iPhone'i Taibu äpiga.
