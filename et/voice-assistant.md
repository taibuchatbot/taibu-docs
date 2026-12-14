# Hääl- ja ekraanijuhtimine

Räägi Taibuga, dikteeri kirjutamise asemel ja lase Taibul enda eest lehti avada. Siit saad teada, kuidas kasutada häälassistenti ja dikteerimist ning kuidas agendid äpi vaateid juhivad.

## Häälassistent

Häälassistent võimaldab Taibuga suuliselt vestelda. Küsi, mis toimub või mida agent äsja vastas. Samuti võid öelda, mida soovid avada või teha. Sisulise töö annab Taibu sinu agentidele ja ütleb, milline agent sellega tegeleb.

![Häälassistent](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-orb.png)

Ava häälassistent akna paremas alanurgas oleva ümmarguse häälenupu või sõnumikasti kõrval oleva helilaine nupuga. Vestluse lõpetamiseks jäta hüvasti või ütle, et oled lõpetanud.

**Häälassistent ei saada kunagi midagi omal algatusel.** Ootel mustand saadetakse alles siis, kui häälassistent on selle sulle ette lugenud ja sa oled selgelt nõustunud.

## Kuidas häälassistent sisse lülitada?

Häälassistent kasutab sinu enda AssemblyAI võtit. Kuni võtit pole salvestatud, on häälassistendi nupud peidetud. See on tavapärane ega tähenda, et midagi oleks valesti.

1. Ava **Seaded → Kohanda → "Häälassistent"**.
2. Vajuta **"Ava AssemblyAI"**, loo assemblyai.com lehel konto või logi sisse, ava API-võtmete jaotis ja kopeeri oma võti.
3. Kleebi see väljale **"AssemblyAI API võti"** ja vajuta **"Salvesta"**. Nupuga **"Testi"** saad kontrollida, kas AssemblyAI võtab võtme vastu.
4. Veendu, et lüliti **"Häälassistent"** oleks sisse lülitatud.

Häälenupud ilmuvad kohe. Rakendust pole vaja taaskäivitada. Jaotises **"Hääl"** saad valida, millise häälega Taibu sulle vastab.

![Häälassistendi seaded](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-voice-settings.png)

Ära kunagi kleebi võtit vestlusse. Sisesta see ainult sellele väljale. Võti salvestatakse koos projektiga.

**Kuhu mu hääl saadetakse?** Kui häälassistent on sisse lülitatud, töödeldakse sinu kõnet ja häälassistendi suulisi vastuseid AssemblyAI Euroopa Liidus asuvates serverites. Mõtlemiseks kasutab Taibu sinu enda Claude'i paketti.

## Dikteerimine

Sõnumikasti mikrofoninupp muudab sinu kõne tekstiks, mille saad enne saatmist üle vaadata. Selleks pole võtit vaja:

- Dikteerimine toimub selles arvutis. Esimesel korral palub Taibu alla laadida umbes 200 MB kõnetuvastusfaile. Seda on vaja teha vaid korra. Edaspidi töötab dikteerimine võrguühenduseta ja sinu hääl ei lahku arvutist.
- Jaotises **Seaded → Kohanda → "Häälassistent" → "Dikteerimine"** saad valida, kas mikrofoninupp kasutab kõnetuvastuseks **"See arvuti"** või **"AssemblyAI"**.

## Agendid saavad sinu eest asju avada

Kõik agendid ja häälassistent saavad muuta seda, mida sa ekraanil näed. Palu oma sõnadega näiteks „ava mu äpid”, „näita tegevusjuhendit”, „ava võtmete seaded” või „lülitu tumedale kujundusele”. Muu hulgas saavad nad:

- avada lehe: Avaleht, Agendid, Rakendused, Kinnitused, Ülesanded, Rutiinid, Ettevõte, Abi, Seaded
- avada Seadete jaotise või Ettevõtte vahekaardi
- avada agendi, äpi või faili
- kuvada või peita [Kiirjuurdepääsu](quick-access.md) või failisahtli
- vahetada heleda ja tumeda kujunduse vahel
- alustada tutvustust
- avada kausta jagamise dialoogi

Nende toimingutega saab äpis liikuda ja selle välimust muuta. Need ei saada ega kinnita mustandeid, kustuta faile ega muuda võtmeid või turvarežiimi. Kohaliku äpi avamisel võib käivituda selle salvestatud server.

## Küsi Taibult, kuidas Taibu töötab

Kõik agendid saavad neid abilehti lugeda. Küsi näiteks „kuidas jagada kausta Jakobiga?” või „mida tähendab „Saab kasutada”?” Agent vastab õige abilehe põhjal ja ütleb ka selle nime, et saaksid Abi jaotisest edasi lugeda.
