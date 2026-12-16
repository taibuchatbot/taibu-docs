# Rutiinid ja ülevaated

Rutiin on ajastatud töö, mis käivitub ka siis, kui tegeled millegi muuga. Näiteks hommikune ülevaade kell 08:00, iganädalane audit või reedene kokkuvõte õpitust.

Ava külgribal jaotise **"Veel"** alt leht **Rutiinid**. Soovi korral saad selle külgribal paremklõpsuga kinnitada. Rutiinid ja uusimad ülevaated kuvatakse ka avalehel.

![Rutiinide leht](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-routines.png)

## Kuidas rutiini lisada?

Klõpsa **"Lisa rutiin"** või **"Lisa"**. Seejärel vali valmis mall või kirjuta oma juhised:

| Mall | Käivitusaeg |
|---|---|
| Hommikune ülevaade | Iga päev 08:00 |
| Iganädalane audit | Esmaspäeviti 09:00 |
| Vastamata müügivihjed | Iga päev 09:00 |
| Konkurentide jälgimine | Esmaspäeviti 08:00 |
| Kuuaruanne | Iga kuu 1. kuupäeval 08:30 |
| Aastaülevaade | 5. jaanuaril 09:00 |
| Õhtune päevik | Iga päev 18:00 |
| Mälu korrastamine | Pühapäeviti 20:00 |
| Õpi minu kirjutamisstiili | Reedeti 16:00 |

Anna rutiinile nimi ning määra, mida ja millal see tegema peab. Hoia järelejõudmine sisse lülitatud. Nii käivitub äpi sulgemise ajal vahele jäänud rutiin ühe korra, kui äpi uuesti avad.

## Käivitusaja valimine

Vali jaotises **"Ajakava"**, kui tihti rutiin käivitub:

- **"Iga päev"**, **"Esmaspäevast reedeni"**, **"Nädalavahetustel"** või **"Vali päevad"**, et valida sobivad nädalapäevad.
- **"Iga kuu"**: vali kuupäev 1 kuni 31 või **"Kuu viimane päev"**.
- **"Iga aasta"**: vali kuu ja kuupäev, näiteks 5. jaanuar.

Seejärel määra kellaaeg. Rutiinid järgivad sinu arvuti kellaaega. Kui valitud kuupäeva mõnes kuus pole, näiteks 31. aprillil või 30. veebruaril, käivitub rutiin selle kuu viimasel päeval. Iga-aastane rutiin, mille kuupäev on 29. veebruar, käivitub lihtaastal 28. veebruaril. Rutiini lehel näed ka järgmist käivitusaega.

Võid paluda rutiini lisada ka agendil või häälassistendil, näiteks: „Koosta mulle igal tööpäeval kell 08:30 ülevaade uutest müügivihjetest” või „Koosta iga kuu 1. kuupäeval minu kuuaruanne”. Assistent lisab rutiini ja ütleb, millal see käivitub.

## Kuidas ajastamine toimib?

**Rutiinid käivituvad ainult siis, kui Taibu on sinu arvutis avatud**, ning järgivad arvuti kohalikku kellaaega. Pilves ei käivitata midagi.

- Järelejõudmisel käivitatakse ainult kõige hiljutisem vahele jäänud kord. Varasemaid kordi tagantjärele ei käivitata. Kui igakuine rutiin jäi kolm kuud käivitamata, käivitub see Taibu avamisel ühe korra, mitte kolm korda.
- Kõigi projektide peale saab korraga töötada ainult üks rutiin.
- Rutiinid käivituvad kõigi loendis olevate projektide jaoks, mitte ainult avatud projekti jaoks.

## Mida rutiin võib teha?

Rutiinid ei saada kunagi midagi iseseisvalt välja. Käivituse ajal saavad nad välistest süsteemidest ainult andmeid lugeda. Nad ei saa saata e-kirju, avaldada postitusi ega teha oste. Kõik saatmist vajav salvestatakse mustandina lehele [Kinnitused](outbox.md) ja seda mainitakse ka ülevaates.

Rutiin teenib usalduse välja aja jooksul. Uue rutiini iga käivitust võrreldakse tegelikult tehtuga ning see jääb kinnitustes jaotisse **"Kontrollimist ootavad rutiinikäivitused"**.

## Ülevaated

Ülevaade on rutiini töö tulemus. Lugemata ülevaated on märgitud avalehel ja rutiinide lehel. Lugemiseks klõpsa ülevaatel.

![Avatud ülevaade](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-brief.png)

Iga rutiini juures on valikud **"Varasemad käivitused"**, **"Käivita kohe"** ja **"Ava aknas"**. Valik **"Kustuta see käivitus"** või **"Kustuta kõik"** eemaldab vanad käivitused loendist.

## Rutiinide jagamine tiimiga

Tiimis saab administraator rutiini jagada. Kolleegid näevad jaotises **"Saatja"** sinu tiimi nime ning saavad rutiini oma arvutis käivitamiseks valida **"Lülita sisse"**. Vaata [Ettevõte ja sinu tiim](team.md).
