# Mida Taibu mäletab

Taibu mäletab sinu tööd ka kuude pärast. Kõik talletatakse sinu projektis tavaliste failidena, mida saad lugeda, muuta või kustutada.

Ava **Seaded → "Mälu"**. Võid ka küsida mis tahes agendilt „mida sa mäletad … kohta“.

![Mälupaneel](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-memory.png)

## Kolm kihti ja nende failid

| Kiht | Kus see asub | Mis see on |
|---|---|---|
| **Koondteave** | `memory.md` | Lühike ja hoolikalt koostatud kokkuvõte kõige olulisemast sinu ja su töö kohta. Seda hoitakse teadlikult lühikesena, sest fail laaditakse igasse vestlusse |
| **Struktureeritud mälukirjed** | `memory/facts/<name>.md`, iga fakti kohta üks fail | Igas failis on üks püsiv fakt: otsus, parandus, eelistus, hind, klient või kasutatav tööriist. Asendatud faktid teisaldatakse kausta `memory/facts/archived/` |
| **Ajajoon** | `memory/journal/<year-month>.md`, lisaks `memory/today.md` | Kuude kaupa logi, kuhu saab ainult kirjeid lisada, ning lühike kokkuvõte tänasest tööst. Midagi ei kustutata |

Lisaks on veel fail `memory/recall.mjs`. See on väike otsinguprogramm, millega Taibu otsib struktureeritud mälukirjetest varasemat teavet.

## Kuidas mälukirjed tekivad

Selleks on kolm viisi. Kõigil juhtudel jõuab teave samadesse failidesse:

1. **Automaatselt pärast iga vestlusvooru.** Rakendus vaatab äsja toimunu üle ja salvestab kõik, mis näib püsiva faktina.
2. **Taibu abil töö käigus.** Kui teed otsuse, parandad varasemat teavet, ütled välja eelistuse või mainid midagi oma seadistuse kohta, salvestab Taibu fakti kohe ega oota automaatset ülevaatust.
3. **Sinu enda lisatuna.** Kõike mälupaneelil saab muuta. „Muuda tekstina“ avab faili `memory.md` algkujul, et saaksid selle ümber kirjutada.

Struktureeritud mälukirje ei ole lihtsalt lause. Igas kirjes on kirjas **millal teave saadi, milline agent selle talletas, millisest vestlusest see pärineb, kes seda ütles, sinu täpne sõnastus, kontrollimist väärivad failid, teabe olulisus ja see, kas teave endiselt kehtib**. Nii saad ka mitu kuud hiljem kontrollitava vastuse, mitte oletuse.

## Mida Taibu loeb ja millal

Seda tasub teada. Nii saad aru, miks Taibu teab mõnikord midagi kohe, kuid peab teinekord vastust otsima.

**Laaditakse alati iga sõnumi juurde:**

- `memory.md`, mis sisaldab koondteavet
- kokkuvõte sinu kõige uuematest ja olulisematest struktureeritud mälukirjetest
- `memory/today.md`

**Avatakse ainult vajaduse korral:** täielikud faktifailid, kuude kaupa peetav päevik ja kõik muu sinu projektis. Vanem või täpsem teave otsitakse vajaduse korral mälust, mitte ei laadita iga kord kaasa.

Seetõttu hoitakse koondteave lühikesena. Taibu ei pea seda kunagi eraldi otsima. See peaks sisaldama sinu kohta üldiselt kehtivat teavet, mitte iga üksikasja, mida oled kunagi maininud.

## Mälust otsimine

Küsi millegi kohta, mis toimus mitu kuud tagasi. Sõnasta küsimus nii, nagu parajasti meelde tuleb. Taibu otsib struktureeritud mälukirjetest ja vastab **koos viidetega**: milline fail, mis kuupäev, kes seda ütles ja millist täpset sõnastust kasutasid.

Kui Taibu midagi ei leia, ütleb ta seda ega hakka oletama. Samamoodi saad ise otsida mälupaneeli ülaosas olevast otsingukastist.

Mälust otsimisel vaadatakse läbi faktifailid. Kui teave on talletatud ainult failis `memory.md`, pole otsingul midagi läbi vaadata ja Taibu ütleb seda.

## Impordi oma ajalugu

Esimesel korral vajuta **"Impordi varasemad vestlused"**. Taibu muudab sinu olemasoleva vestlusajaloo otsitavaks mäluks. Nii saad alustada kogu teabega, mille oled talle juba andnud.

## Mälu korrashoid

Lisa rutiin **"Mälu korrastamine"** ja Taibu korrastab mälu kord nädalas: liidab duplikaadid, arhiivib aegunud faktid ning koondab korduvad teemad koondteabesse. Olulisi ja kinnitatud fakte ei eemaldata kunagi automaatselt.

## Privaatsus

Mälu on kohalik. See koosneb sinu projektikaustas olevatest tavalistest failidest. Taibu serverisse ei saadeta midagi.

Mälukirje, millel **puudub ulatus, on privaatne** ega lahku kunagi sinu arvutist. See on vaikeseade. Üksikule faktile meeskonna ulatuse määramine kehtib ainult meeskondadele, mis kasutavad endiselt Team Classicut. Team 2.0 puhul asuvad sinu jagatud ettevõtteteadmised jaotistes Company ja Playbook ning mälukausta ennast jagada ei saa. Vaata [Ettevõte ja sinu meeskond](team.md).

Kaht faili ei jagata meeskonnaga kunagi, olenemata jagamise seadistusest: sinu liitumisel antud vastuseid (`intake.md`) ja sinu isiklikku profiili (`context/persona.md`). Ülejäänud teabe kohta, mida Taibu sinu kohta salvestab, vaata lehte [Sinu andmed](your-data.md).
