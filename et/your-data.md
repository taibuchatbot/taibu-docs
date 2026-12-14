# Sinu andmed: mida Taibu sinu kohta salvestab

Taibu hoiab oma teadmisi tavalistes failides sinu projektikaustas. Taibu serveris ei ole neist loetavat koopiat. Meeskonnaga jagatavad andmed krüpteeritakse sinu arvutis ja salvestatakse sinu ettevõtte enda Supabase'i keskkonda või vanemate Team Classicu meeskondade puhul nende valitud edastuslahendusse. Võti on ainult meeskonna seadmetes. Sellelt lehelt saad ülevaate, mida iga fail sisaldab, kuidas sinna andmed jõuavad ja milliseid faile saab kolleegidega jagada.

Faili avamiseks vali see vasakul asuvast failipuust.

## Sina isiklikult

| Fail | Kuidas sinna andmed jõuavad | Mida see sisaldab |
|---|---|---|
| `intake.md` | Seadistusviisardi kaudu ja hiljem lehel **Seaded → "Minu ettevõtte DNA"** ning kirjutamisnäidiste puhul jaotises **"Minu persona"** | Sinu seitse vastust: kes sa oled ja mida müüd, üks või kaks näidet sinu kirjutistest, kvartali prioriteedid, kuhu tulu laekub, kus inimestega suhtled, kus asuvad sinu dokumendid ja millele kulub su töönädal |
| `context/persona.md` | **Seaded → "Minu persona"**: muudad ise või kasutad funktsiooni **"Õpi mu hiljutisest tööst"** ehk oskust `/learn-me`, kinnitades iga muudatuse | Sinu digitaalne kaksik: sinu hääle ja stiili reeglid, mida püüad saavutada ja miks, kuidas otsuseid teed, mis sulle meeldib ja mis sind häirib ning kes on inimesed sinu ümber |

**Kumbagi neist ei jagata kunagi meeskonnaga.** Nende jagamine on sünkroonimiskihis blokeeritud, seega jäävad failid sinu arvutisse ka siis, kui keegi jagab kausta, kus need asuvad. Tänu neile kõlab Taibu nagu sina, mitte nagu üldine assistent. Seepärast tasub neid ajakohasena hoida.

Faili `persona.md` ei kirjutata kunagi sinu teadmata ümber. Taibu pakub muudatusi tegelike näidete, sinu tekstide ja paranduste põhjal. Sina kinnitad muudatused ükshaaval.

![Seaded, Minu persona](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-persona.png)

## Sinu ettevõte

| Fail | Mida see sisaldab |
|---|---|
| `company/offer.md` | Mida müüd, millised on hinnad ja mis sind teistest eristab |
| `company/icp.md` | Kellele müüd, milline probleem neil on ja kust neid leida |
| `company/strategy.md` | Kuhu ettevõte liigub ja mis on praegu oluline |
| `company/sops/<process>.md` | Üks fail iga korduva protsessi kohta: kuidas me midagi teeme |

Need on kaardid lehel **Seaded → "Minu ettevõtte DNA"** ja jaotised lehel **Ettevõte → "Tööjuhend"**. Need täienevad töö käigus.

![Seaded, Minu ettevõtte DNA](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-business-dna.png)

 Kirjelda, kuidas midagi tehakse, määra hind, määratle klient või sea suund. Taibu kirjutab teabe õigesse faili ja annab ühe reaga teada, mida salvestas.

See jaotus on oluline: **`company/` sisaldab ettevõtte teadmisi, mida saab meeskonnaga jagada. `context/persona.md` ja `intake.md` kirjeldavad sind ning neid ei saa jagada.** Just sellepärast asuvad need eraldi kaustades.

## Otsused, viitematerjalid ja ühendused

| Fail või kaust | Mis see on |
|---|---|
| `decisions/log.md` | Kuupäevaga otsused koos nende põhjendustega. Kui teed otsuse, pakub Taibu võimalust see logisse lisada |
| `references/` | Raamistikud, stiilinäidised ja juhend iga ühendatud tööriista kohta. `references/voice.md` määrab registri, milles Taibu kirjutab |
| `connections.md` | Kõigi Taibule teadaolevate süsteemide loend olenemata sellest, kas need on ühendatud. **Tegeliku oleku vaatamiseks käivita `/audit`** |
| `.env` | Sinu API-võtmed. Neid ei jagata ega näidata vestluses. Võtmed lisatakse lehel **Seaded → "Võtmed"**, mitte käsitsi |

## Sinu juhised

Projekti juurkaustas olev `CLAUDE.md` on püsijuhiste fail. Seal on kirjas, kuidas Taibu peaks sinuga töötama, kus miski asub ja milliseid reegleid järgima. Fail laaditakse iga vestluse alguses. OpenAI Codexi mootori jaoks täidab sama ülesannet `AGENTS.md`.

Saad seda faili ise muuta. Kui pead mõnda juhist vestluses korduvalt andma, lisa see hoopis sinna. Edaspidi kehtib see automaatselt.

Kui kuulud meeskonda, kuvatakse administraatori jagatud reeglid selles failis märgistatud ploki sees. Kõik plokist väljapoole jääv on endiselt sinu oma.

## Mälu

Kolmel mälukihil, `memory.md`, `memory/facts/` ja `memory/journal/`, on oma leht. Vaata **Mida Taibu mäletab**.

## Tegevuslogi

Taibu peab arvestust rakenduses toimuva üle: mida palusid teha, milliseid tööriistu iga agent käivitas ja milliste parameetritega ning milliseid faile rakendus kirjutas, ümber nimetas või kustutas. Nii saab toimunu kohta alati anda täpse vastuse ega pea mälule lootma.

Tegevuslogi on kasulik kolmel põhjusel:

- **See on alati sisse lülitatud.** Sina ei saa seda välja lülitada ja Taibu samuti mitte. Logi, mille saab enne millegi tegemist välja lülitada, ei ole usaldusväärne logi.
- **Seda ei saa muuta.** Iga kirje on seotud eelmisega, seega rikub ühe kirje muutmine või eemaldamine kõik sellele järgnevad kirjed. Leht **Seaded → Tegevuslogi** näitab, kas logi on terviklik. Kui midagi on muudetud, näitab see esimest rikutud kirjet.
- **Seda kinnitab sõltumatu osapool.** Taibu saadab aeg-ajalt logi kontrollsumma ja mitte midagi muud sõltumatule ajatempliteenusele. See tõendab, et logi oli sel ajahetkel täpselt sellisel kujul olemas. Sinu päringud, failid ja teed ei lahku arvutist. Saadetakse ainult 32 märgist koosnev kontrollsumma.

Paroolid ja API-võtmed eemaldatakse enne andmete logisse kirjutamist.

**Kus see asub:** Taibu enda kaustas sinu arvutis, mitte sinu projektis. Seetõttu ei mõjuta meeskonnaga jagamine seda kunagi ja AI ei saa sinna kirjutada.

**Kes saab seda lugeda:** sina. Seda ei laadita kunagi üles ja MGR Tech Solutions ei saa seda kunagi. Kui pead tõendama, mis juhtus, esitad logi. Igaüks saab selle ehtsust kontrollida Taibuga kaasas oleva kontrollitööriista abil.

**Mida see ei tee:** see salvestab, mida paluti ja mida tehti, mitte kõike, mida AI vastas. Samuti ei saa miski sinu arvutis takistada administraatoriõigustega kasutajal kogu kausta kustutamast. Logi tagab, et alles olevat logi ei ole märkamatult muudetud.

## Rakenduse hallatavad tööandmed

Kaust `.taibu/` sisaldab rakenduse enda tööandmeid: sinu vestlusi, kinnitamist ootavaid mustandeid, rutiinide loodud aruandeid ning meeskonna võtmeid ja sünkroonimisolekut. Sul ei ole vaja seda avada. Kõige parem on see muutmata jätta.

## Mis võib sinu arvutist lahkuda

| Andmed | Kas lahkuvad? |
|---|---|
| `intake.md`, `context/persona.md`, `.env` | **Mitte kunagi** |
| Ulatuseta mälu | **Mitte kunagi**, ulatuse puudumine on vaikeseade |
| `company/`, `references/`, `decisions/`, oskused, määratud ulatusega mälu | Ainult juhul, kui administraator on seda kausta jaganud ulatusega, kuhu kuulud, ja ainult krüpteeritult |
| Taibu Cloudi meeskonna edastuslahendus | Krüpteeritud teed ja objektid ning juhuslik meeskonna ID, seadme sõrmejälg, mahud ja ajatemplid. Ei mingeid loetavaid nimesid, ulatusi, õigusi, aruandeid ega jagatud failide sisu |
| Loetavad tööandmed MGR Tech Solutionsile | **Mitte kunagi.** Taibu Cloud ei saa salvestatud objekte dekrüpteerida |
| Sinu litsentsivõti, anonüümne seadme ID ja e-posti aadress | Saadetakse aktiveerimisel ja iga kord, kui rakendus käivitub, et kontrollida litsentsi kehtivust |
| Tegevuslogi kontrollsumma | Saadetakse sõltumatule ajatempliteenusele. 32 märki, sisu ei saadeta |
| Päringud sinu AI-mootorile | Saadetakse sinu valitud teenusepakkujale, Anthropicule või OpenAI-le, sinu enda konto ja nende tingimuste alusel |

Kõik eespool nimetatu on lihttekstifailides. Saad neid avada mis tahes redaktoris, varundada, giti lisada või kustutada. Kui lõpetad Taibu kasutamise, jäävad sinu teadmised täpselt sinna, kus need on.
