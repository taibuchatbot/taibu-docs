# Äpid

Taibu saab sinu ettevõttele luua tarkvara: juhtpaneele, aruandeid, tahvleid ja väikseid portaale. Kirjelda, mida soovid näha. Taibu võtab andmed sinu ühendatud tööriistadest, loob äpi ja lisab selle Äppide lehele.

Äpid kuuluvad Business paketti. Ava külgribal **"Veel"** alt **Äpid** või kinnita see külgribale parema hiireklõpsuga.

![Äppide leht](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-apps.png)

## Kuidas äppi luua?

Kirjuta ülaosas olevasse kasti, mida soovid, näiteks „reklaamikulu nende müügivihjete kõrval, millest päriselt tehing sai“, ja saada sõnum. Ülesande jaoks avaneb uus agent. See koostab plaani, küsib vajalikku teavet, loob äpi ja lisab selle valmimisel jaotisse **"Sinu äpid"**. Samal ajal saad muude asjadega edasi tegeleda.

## Äpimallid

Kasti all kuvatakse **"Ideid sinu ettevõttele"**, mis on valitud sinu profiili, ettevõtte failide ja ühenduste põhjal. **"Vaata kõiki 12"** avab kogu kataloogi: päringute sobitaja, CRM-i tahvel, arvete meeldetuletaja, kliendidokumentide postkast, kliendiaruanded, kampaaniatahvel, järeltegevuste loend, koosolekumärkmete lisamine CRM-i, tellimuste tahvel, hinnapäringute haldur, e-kirjade sorteerimine ja muud.

Vajuta soovitud mallil **"Algus"**. Esmalt esitab agent mõned lühikesed küsimused. Enamikule saad vastata sobivat valikut puudutades: mida äpp peab tegema, millised tööriistad ühendada, kes seda kasutavad, kui sageli andmeid uuendada ja mida äpp ei tohi kunagi iseseisvalt teha. Seejärel näitab agent plaani ja ootab sinu kinnitust.

Kõik, mida äpp saadaks või avaldaks, jõuab mustandina jaotisse [Kinnitused](outbox.md).

## Äppide avamine ja käitamine

Igal paanil on äpi reaalajas eelvaade. Klõpsa paani, et avada äpp Taibus.

![Taibus avatud äpp](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-app-open.png)

| Tüüp | Kuidas see töötab | Millal seda kasutada |
|---|---|---|
| **Kasutusel** | Väike kohalik server loeb äpi avamisel alati värsked andmed | Kasutad äppi ise ja vajad tänaseid andmeid |
| **Hetktõmmis** | Üks HTML-fail, millesse andmed on salvestatud | Soovid selle saata kliendile või raamatupidajale |

Paan kirjega **"Ei tööta"** tähistab äppi, mille server on peatatud. Paani avamisel käivitub server automaatselt, kui äpil on salvestatud käivituskäsk. Kui käivitamine ei õnnestu, vali **"Käivita server"** ja vaata kuvatud veateadet.

Lehe allosas oleva valikuga **"Lisa käsitsi"** saad lisada HTML-faili või juba töötava serveri ning soovi korral ka käivituskäsu.

## Sinu äpid ja tiimiäpid

- **"Sinu äpid"** töötavad selles arvutis ja kasutavad sinu ühendusi. Neid näed **"Ainult sina"**.
- **"Tiimiäpid"** on sinu tiimiga reaalajas jagatud ning andmed jäävad sinu ettevõtte Supabase'i. Vaata [Tiimiäpid](team-apps.md).

## Kuhu andmed lähevad?

Äpp töötab sinu arvutis ja loeb andmeid sinu ühendatud tööriistadest. Taibusse ei laadita midagi üles. Äpp koosneb sinu projektis olevatest failidest, mida saad avada, muuta või kustutada.
