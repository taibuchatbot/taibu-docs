# Jagatud kaustad

Jaga tiimiga tervet projektikausta, näiteks `website/` või `marketing/ads/`. Kaust lisatakse iga kolleegi projektis samasse kohta ja hoitakse sünkroonis.

Kaustade jagamine töötab tiimides, mis kasutavad sinu ettevõtte enda Supabase'i. Kaustu saab jagada ainult tiimijuht.

## Kuidas kausta jagada?

1. Ava [Failide](files.md) sahtel.
2. Paremklõpsa kaustal ja vali **"Jaga tiimiga…"**.
3. Vali jaotises **"Kes selle saab"** kõik tiimiliikmed, rühmad või konkreetsed inimesed.
4. Vali jaotises **"Mida nad teha saavad"** kas **"Saab kasutada"** või **"Saab muuta"**.
5. Vajuta **"Jaga"**.

![Kausta jagamine sahtlist Failid](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-share-folder.png)

Kui kolleegidel on Taibu avatud, jõuab kaust nendeni minuti jooksul. Vastasel juhul saavad nad selle järgmise sünkroonimise ajal. Kui soovid hiljem muuta, kellega kausta jagatakse, paremklõpsa kaustal uuesti ja vali **"Muuda, kellega seda kausta jagatakse…"**.

Kõik jagatud kaustad on loetletud lehel **Ettevõte → "Tiimi seaded" → "Jagatud kaustad"**. Seal näed, kellega iga kausta jagatakse ja millal see viimati sünkrooniti.

## Saab kasutada ja Saab muuta

- **"Saab kasutada"**: kaust on kolleegi Taibus ainult lugemiseks. Selle juures kuvatakse **"Ainult lugemiseks"** ja jagaja nimi. Seal tehtud muudatused tiimini ei jõua.
- **"Saab muuta"**: kolleegi tehtud muudatused jõuavad kõigini, kellega kausta jagatakse.

## Mida ei kaasata

Et kaust jääks väikeseks ja seda oleks turvaline jagada, jätab Taibu välja:

- kompileerimise väljundid, vahemälud ja logid, näiteks `node_modules`, `dist`, `build`, `.git`, `*.log`
- kohalikud salajased andmed, näiteks `.env`-failid, võtmed ja sertifikaadid
- videod, arhiivid ja kõik üle 5 MB failid

Kui soovid veel midagi välja jätta, lisa kausta juurkausta fail `.taibuignore`. Pane igale reale üks nimi või muster, näiteks `drafts/` või `*.psd`.

## Piirangud

- Kuni 2000 faili kogumahuga 25 MB. Taibu hoiatab, kui kaustas on üle 500 faili või selle maht ületab 10 MB, sest iga muudatuse korral saadetakse kogu kaust uuesti kõigile, kellega seda jagatakse.
- Mõnda kausta ei saa jagada: sinu mälu ja `context/`, mis on isiklikud, `scratch/`, mis on ajutine, Taibu enda seaded ja võtmed ning kaustad, millel on juba oma jagamisvõimalus, näiteks oskused, ettevõtte teadmised, tiimifailid ja tiimirakendused.
- Juba jagatud kaustas olevat alamkausta ega jagatud kausta sisaldavat kausta ei saa eraldi jagada.

Dialoogiaknas kuvatakse selgelt, miks kausta ei saa jagada.

## Konfliktid

Taibu ei kirjuta üht koopiat kunagi märkamatult teisega üle. Kui sinu arvutis olevat faili on muudetud ja tiimilt saabub uuem versioon, säilitatakse sinu versioon selle kõrval nimega `<name>.conflict-<date>`. Sama juhtub siis, kui jagatud kaust saabub esimest korda ja sul on juba sama nimega fail. Võrdle faile ja kustuta see, mida sa ei vaja.

## Kuidas jagamine lõpetada?

Paremklõpsa kaustal, vali **"Muuda, kellega seda kausta jagatakse…"** ja seejärel **"Lõpeta jagamine"**. Uuendusi enam ei saadeta ja kõigile jääb alles nende olemasolev koopia. Kellegi arvutist ei kustutata midagi.
