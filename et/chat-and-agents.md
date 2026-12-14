# Agendid ja vestlus

Agent on kindla rolliga AI-abiline, näiteks tekstikirjutaja, uurija või raamatupidaja. Igal agendil on oma vestlus, AI-mootor, mudel ja õigused. Anna eri ülesanded eri agentidele. Nii saab igaüks keskenduda oma tööle.

## Agentide leht

Ava külgribal **Agendid**. Vasakul näed agente koos nende oleku (**"Töötamine"**, **"Ootavad su kinnitust"**, **"Valmis"**, **"Jõude"**) ja kasutatava mudeliga. Valitud agendi vestlus kuvatakse paremal. Agendi juures olev tõstetud käsi näitab, et agent ootab sinu kinnitust või vastust. Seda näed nii siin loendis, agendi ülariba vahekaardil kui ka [kiirjuurdepääsus](quick-access.md).

![Agentide leht juhtagendi ja tema abilistega](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-agents.png)

**Kuidas luua uus agent?** Vajuta **+** (**"Uus agent või tiim"**) ja vali:

- **"Agent"**: iseseisev agent ühe kindla rolliga.
- **"Agentide tiim"**: juhtagent, kes jagab tööd abilistele.

Anna agendile tema rolli järgi nimi. Valikute **"AI teenusepakkuja"** ja **"Mudel"** all võtab **"Automaatne: Taibu valib"** arvesse agendi nime ja otstarvet ning valib sobiva mootori nende seast, kuhu oled selles arvutis sisse loginud. Võid ka lihtsalt paluda agendil vestluses sulle abiline luua.

Agendi loendis oleva menüü **"Muud toimingud"** (…) kaudu saad teha ka järgmist: **"Nimeta ümber"**, **"Agendi seaded"**, **"Jaga seda agenti"** oma tiimiga ja **"Eemalda"**. Eemaldamisel küsitakse **"Kas arhiivida või kustutada?"**. **"Arhiivi"** säilitab vestluse ja seaded, et saaksid agendi hiljem taastada. **"Kustuta"** eemaldab agendi jäädavalt.

Kui avad teise agendi või lehe, jätkab agent tööd. Tema vastus jääb sind ootama. Täpp vahekaardil annab märku, kui agent on lõpetanud.

## Agentide tiimid ja juhtagendid

Juhtagent saab anda ülesanded tervikuna abilistele, oodata nende vastused ära ja tulemused kokku võtta. Iga abiline kuvatakse eraldi agendina ning saad tema vestluse igal ajal avada.

- **Lohista agent loendis teise agendi peale**, et teha temast selle agendi abiline. Lohista ta tühjale alale, et muuta ta uuesti iseseisvaks agendiks.
- Tiimiskeem, mille avad loendi ülaosas oleva harude ikooniga, näitab, kes keda juhib. Agendi muutmiseks klõpsa teda, juhtagendi vahetamiseks lohista teda ja abilise lisamiseks vajuta **+**.
- Juhtagendi ülariba vahekaardil kuvatakse tema abiliste asemel väike arv.

## Sõnumikast

Kirjuta sõnum ja vajuta Enter. Shift+Enter lisab uue rea.

![Sõnumikast koos manuse ja režiimivalikuga](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-composer.png)

| Juhtelement | Mida see teeb |
|---|---|
| **Kirjaklamber** | **"Lisa faile või ühenda tööriist"**. Faile saab ka vestlusse lohistada. |
| **Režiimivalik** | Agendi õigused: **"Kõigepealt plaan"**, **"Ainult failide muutmine"** või **"Täisautomaatne"**. |
| **Mudel** | Mudel, mida agent kasutab. |
| **Mikrofon** | Dikteerimine. Kõne muudetakse selles arvutis tekstiks ega saadeta sealt välja. Vaata [Hääl- ja ekraanijuhtimine](voice-assistant.md). |
| **Saada / Peata** | Saada sõnum või peata pooleliolev töö. |

Kui kirjutad agendi töötamise ajal, jääb sõnum **"Järjekorda"**. See saadetakse pärast agendi töö lõppu. Enne saatmist saad sõnumit muuta, selle järjekorras teise kohta tõsta või eemaldada.

Kirjuta **/**, et avada käsud: /clear, /compact, /help, /model, /status. Ka oskusi saab käivitada kaldkriipsuga käskudena, näiteks /roast.

## Õigused

| Režiim | Mida agent võib teha |
|---|---|
| **"Kõigepealt plaan"** | Koostab plaani, kuid ei muuda midagi ega käivita käske. |
| **"Ainult failide muutmine"** | Muudab projekti faile, kuid ei käivita käske. Uued agendid alustavad selles režiimis. |
| **"Täisautomaatne"** | Muudab faile ja käivitab käske ilma kinnitust küsimata. |

Kõigis režiimides kehtivad turvapiirangud. Taibu keeldub näiteks käskudest, mis kustutavad sinu ketta, kasutavad `sudo` või kirjutavad git-ajalugu sundkorras üle. Vaata [Turvalisus](security.md).

## Plaanid ja valikud

Kui töö muudab faile, käivitab koodi või saadab midagi, kuvab agent esmalt kaardi **"Pakutud plaan"**. **"Kinnita plaan"** lubab agendil jätkata, **"Muuda"** võimaldab sul öelda, mida muuta. Ilma sinu kinnituseta ei käivitata midagi. Kui agent koostab plaani režiimis "Kõigepealt plaan", viib **"Täida plaan"** selle ellu.

Kui agent vajab otsust, kuvab ta valikunupud. Kirjutamise asemel vajuta sobivat nuppu.

![Plaanikaart ja valikunupud](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-chat-plan.png)

Agendi koostatud mustandid kuvatakse sõnumikasti kohal olekuga **"Vajab sinu kinnitust"** ning nuppudega **"Kinnita"** ja **"Mitte praegu"**. Need jäävad lehel [Kinnitused](outbox.md) sinu kinnitust ootama.

## Vastuste lugemine

- **Sammukaardid** näitavad, mida agent tegi, näiteks muutis faili või käivitas käsu. Failinimed on klõpsatavad.
- **"{n} taustasammu"** koondab tavatoimingud ühe rea alla. Sammude avamiseks klõpsa seda. Kõigi sammude nägemiseks lülita tehnilised üksikasjad sisse jaotises **Seaded → Kohanda**.
- **Diagrammid ja tabelid** kasutavad kogu vestluse laiust. Koodiplokkidel on kopeerimisnupp.
- **Pildid**, mille agent teeb või avab, näiteks veebisaidi ekraanipildid ja pildifailid, kuvatakse sammu all. Täissuuruses pildi avamiseks klõpsa seda.

## Agendi seaded

Agendi nime, otstarbe, AI teenusepakkuja ja mudeli muutmiseks ava agentide loendis **"Muud toimingud"** → **"Agendi seaded"**.

![Agendi seaded](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-agent-settings.png)

## Soovitused vestluse kõrval

Kui Taibu märkab võimalust sinu aega säästa, ilmub vestluse kõrvale jaotisse **"Taibu soovitab"** kaart. Taibu võib soovitada muuta tegevuse rutiiniks, luua äpi, kirjutada selle asemel skripti, teha sellest oskuse, ühendada tööriista või jätta eelistuse meelde. Kaarti vajutades lisab Taibu vastava palve sõnumikasti, kust saad selle ise saata. Midagi ei käivitata automaatselt. **"Mitte praegu"** peidab sama tüüpi soovitused nädalaks. Soovitused saad välja lülitada jaotises **Seaded → Kohanda → "Soovitused"**.

## Kõrvuti vaade

Vana poolitatud vaade, kus kaks vestlust olid kõrvuti, ei ole enam saadaval. Kui tahad ühe agendiga vestelda ja samal ajal teist lehte vaadata, kasuta [kiirjuurdepääsu](quick-access.md).

## Peatamine ja uuesti alustamine

**Peata** katkestab poolelioleva töö, kuid säilitab juba kirjutatud sisu. **/clear** alustab vestlust puhtalt lehelt. Sinu failid jäävad muutmata.
