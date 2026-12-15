# Tiimiäpid

Tiimiäpp on äpp, mida kogu tiim koos kasutab. Selles on reaalajas andmetega ühised tabelid, kommentaarid, failid ja ülesanded ning soovi korral ka kohandatud kuva. Andmeid hoitakse krüpteeritult sinu ettevõtte enda Supabase'i andmebaasis ja kõik näevad samu ridu.

Tiimiäppide kasutamiseks peab ettevõttel olema enda Supabase'is loodud tiim ja Business pakett. Ainult enda kasutatavad äpid leiad lehelt [Äpid](apps.md).

![Tiimiäpi tabel](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-team-app.png)

## Kuidas tiimiäppi luua?

1. Ava **Äpid** (külgriba jaotises **"Veel"**) ja leia **"Tiimiäpid"**.
2. Vajuta **"Uus tiimiäpp"** ja vali alustamiseks **"Tühi äpp"**, **"CRM"** (kliendid ja müügitehingud tahvlil) või **"Tiimi ülesanded"** (ühine ülesannete tahvel).
3. Sisesta **"Nimi"** ja **"Mis on tema ülesanne"**, seejärel vali **"Loo tiimile"**.
4. Vali nupuga **"Vali, kes sellele ligi pääseb"**, kes saavad äppi kasutada. See käib samamoodi nagu kõige muu jagamine, vaata [Ettevõte ja sinu tiim](team.md).

Seejärel palu Taibul lisada vajalikud tabelid ja väljad, näiteks: „Lisa meie sülearvutite tabel, kus on kirjas, kelle käes iga arvuti on ja mis seisus see on.” Sama saad teha äpis nupuga **"Küsi Taibult"**.

## Ridadega töötamine

- Vaheta vaateid **"Tabel"** ja **"Tahvel"**. Loendit saad kitsendada valikutega **"Otsi"** ja **"Filtreeri"**.
- Uue rea lisamiseks vali **"Lisa"**. Rea avamiseks ja muutmiseks klõpsa sellel. **"Ajalugu"** näitab versioonide kaupa, kes mida muutis.
- Kui keegi muudab rida samal ajal, kui sina seda redigeerid, ei salvestata sinu muudatust ja näed uusimaid väärtusi. Tee muudatus uuesti.
- Kustutatud rea saad taastada. Vali **"Kuva kustutatud read"** ja seejärel **"Taasta"**.

Muutmisõigus oleneb tabelist. Kõik võivad muuta kõiki ridu, igaüks võib muuta ainult enda lisatud või talle kuuluvaid ridu, kusjuures rühmajuhid võivad muuta kõiki ridu, või on tabel ainult vaatamiseks. Äpp näitab, milline reegel kehtib.

![Kommentaaride ja failidega rida](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-team-app-row.png)

## Failid, kommentaarid ja teated

- **Failid real**: vali **"Manusta"** või lohista failid reale. Iga fail võib olla kuni 10 MB ja failid krüpteeritakse.
- **"Kommentaarid"**: kellegi mainimiseks sisesta **@**. Mainitud inimene saab kellukese alla teate.
- **Teated**: tiimiäpp saab saata teate inimesele või rühmale. Teated ja mainimised kuvatakse kellukese all koos valikuga **"Ava rida"**.

## Reast ülesande määramine

**"Määra ülesanne"** muudab rea inimesele või rühmale määratud ülesandeks. Selleks täida väljad **"Saaja"**, **"Mida teha"** ja **"Üksikasjad"**. Rühmale määramisel luuakse igale inimesele eraldi ülesanne. Jaotises **"Tabeli seaded"** saad valikuga **"Kui ülesanne märgitakse tehtuks"** määrata, et rea mõne välja väärtus muutuks automaatselt, näiteks välja Olek väärtuseks Kontrollitud.

## Agendinupud

Jaotises **"Tabeli seaded"** → **"Agendinupud"** saad lisada nupud, mis annavad rea kindla juhisega iga kasutaja isiklikule agendile, näiteks „Koosta selle seadme hooldusmärge”. Nupu vajutamisel kuvatakse esmalt **"Kas saata see sinu agendile?"** ja täpselt need andmed, mis agendile saadetakse. Kui agent soovib seejärel tiimi andmeid muuta, küsitakse iga muudatuse kohta uuesti kinnitust. Korraga kuvatakse üks Kinnita kaart.

## CSV importimine, eksportimine ja varundamine

- **"Impordi CSV"**: vali kuni 2 MB suurune fail ja määra igale veerule vastav väli. Vigadega read jäetakse vahele ja kuvatakse loendis.
- **"Ekspordi CSV"**: salvestab read sinu projekti.
- **"Tee äpist varukoopia"**: salvestab äpi täieliku koopia sinu projekti.

## Kohandatud kuvad

Tiimiäpil võib tavalise andmevaate asemel olla oma kuva, näiteks töölaud, vorm või sinu soovide järgi paigutatud tahvel. Palu agendil see luua.

- Kuva uus versioon on **"Eelvaade, pole avaldatud"**, mida näeb ainult selle autor. Eelvaates kasutatakse tegelikke andmeid ja autori enda juurdepääsuõigusi.
- Tiimi omanik kinnitab iga versiooni. Esmalt valib ta **"Vaata"**, seejärel **"Kinnita"** või **"Lükka tagasi"**. Seni kasutavad teised tiimiliikmed avaldatud versiooni.
- Jaotises **"Versioonid"** saab omanik valida **"Taasta see versioon"** või **"Peata see kuva"**, mis taastab andmevaate.
- Kuvad töötavad suletud keskkonnas. Need saavad ainult Taibu kaudu lugeda ja muuta äpi enda andmeid. Enne rea lisamist, muutmist või kustutamist, faili lisamist, kommenteerimist, ülesande määramist või teate saatmist küsitakse kasutajalt kinnitust.

## Agentidele

Agendid töötavad tiimiäppidega abivahendi `node .taibu/bin/team.mjs` kaudu:

- `team.mjs data help` loetleb kõik võimalused: äpid, tabelid (määratlemine, muutmine), read (loetlemine, vaatamine, lisamine, uuendamine, eemaldamine, taastamine, hulgitöötlus, ajalugu), muudatused, failid, kommentaarid, teated, ülesanded, agendinupud, importimine, eksportimine, varundamine ja taastamine.
- `team.mjs app help` hõlmab kohandatud kuvasid: näidis, kontrollimine, eelvaade, avaldamine ja versioonid.

Lugemistoimingud käivitatakse kohe. Iga muudatus ootab, kuni inimene selle Kinnita kaardil heaks kiidab.
