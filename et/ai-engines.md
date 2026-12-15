# AI-mootorid

Taibu töötab kolme erineva AI-mootoriga. Vali sobiv jaotises **Seaded → Üldine → "AI-mootor"**. Sinu projektid, failid ja oskused jäävad samaks. Muutub ainult AI, mis töö ära teeb.

## Kolm mootorit

| | Claude Code | OpenAI Codex | Kohalik mudel (Ollama) |
|---|---|---|---|
| **Vajad** | Claude'i tellimust (Pro/Max) | ChatGPT tellimust (Plus/Pro/Team) | Piisavalt võimekat arvutit, ei midagi muud |
| **Maksumus** | Sinu olemasolev tellimus | Sinu olemasolev tellimus | Tasuta, töötab sinu arvutis |
| **Internet** | Vajalik | Vajalik | **Pole vajalik**, töötab täielikult võrguühenduseta |
| **Kvaliteet** | Parim, täielik kasutuskogemus | Väga hea | Oleneb mudelist ja sinu riistvarast, keeruliste ja mitmeetapiliste ülesannete puhul märgatavalt nõrgem |
| **Oskused (/onboard, /audit…)** | Sisseehitatud | Jah, Taibu kopeerib need sinna, kust Codex neid otsib | Jah, kuid vaata allolevat hoiatust |
| **Rutiinid** | Jah | Jah | Ei ole soovitatav |
| **Tööriistade ühendamine (MCP)** | Jah | Jah, oma register | Jah, sama mis Codexil |
| **Gmail / Drive / Calendar** | Jah | **Ei**, need on Claude'i konto ühendused | **Ei** |

**Meie soovitus:** täieliku kasutuskogemuse jaoks vali Claude Code. Codex sobib siis, kui maksad juba ChatGPT eest, kuid mitte Claude'i eest. Kohalik mudel sobib siis, kui privaatsus või võrguühenduseta töö on tähtsam kui viimistlus.

## Claude Code (vaikimisi)

1. Paigaldamine: sisselogimisaknas on paigaldusnupp. Esimesel käivitamisel paigaldab Taibu Claude Code'i sinu eest.
2. Logi sisse oma Claude'i tellimusega. Rakendus juhendab sind.

## OpenAI Codex

1. Ava Codexi sisselogimisaken. Esimesel käivitamisel klõpsa sisselogimisakna allservas nuppu **"Sul on hoopis ChatGPT? Kasuta OpenAI Codexit"**. Hiljem saad valida agendi mootoriks **OpenAI Codex**, kasutades sõnumikasti all olevat nuppu.
2. Klõpsa **"Paigalda OpenAI Codex"**. Taibu laadib OpenAI programmi alla, umbes 200 MB, võrdleb seda OpenAI avaldatud kontrollsummaga ja paigutab selle sinu kasutajakausta. Node.js-i ega terminali pole vaja.
3. Klõpsa **"Logi ChatGPT-ga sisse"** ja logi brauseris oma ChatGPT kontoga sisse (Plus, Pro või Team).
4. Ongi kõik. Sinu projekti juhised töötavad automaatselt, sest tööruumis on fail `AGENTS.md`, mida Codex loeb.

Kui Codex on arvutisse juba paigaldatud, näiteks npm-iga, kasutab Taibu olemasolevat paigaldust ja jätab 2. sammu vahele.

Taibu käivitab Codexi toetatud valikuga, mis ei nõua koodihoidlat. Seetõttu töötab uus Taibu projekt ka siis, kui seda pole Git-hoidlana lähtestatud. AI kasutamiseks pole vaja käivitada käsku `git init`.

## Kohalik mudel (Ollama)

Töötab täielikult sinu arvutis. Midagi ei saadeta arvutist välja. Sobib hästi tundlike andmete ja võrguühenduseta töö jaoks.

1. Paigalda [Ollama](https://ollama.com) ja laadi alla programmeerimiseks mõeldud mudel, näiteks `ollama pull gpt-oss:20b`
2. Paigalda kohalikku mudelit juhtiv Codex. Kohaliku mudeli sisselogimisaknas on nupp **"Paigalda OpenAI Codex"**.
3. Seaded → Üldine → "AI-mootor" → **Kohalik mudel (Ollama)**. Mudelivalikus kuvatakse kõik Ollamasse paigaldatud mudelid.

**Realistlikud ootused:** kohalik mudel ei ole Claude ja erinevus on suurem, kui esmapilgul paistab. Taibu annab kohalikule mudelile samad juhised, mälu ja oskused nagu teistele mootoritele. Piirang ei ole tehnilises lahenduses, vaid mudelis endas. Väike mudel, umbes 4B, võib pikalt arutleda, kuid ei pruugi lõpuks ühtegi tööriista käivitada. See tähendab, et mudel ei saa faile muuta, käske käivitada ega ühendatud tööriistu kasutada. Kui soovid, et mudel teeks päriselt tööd, mitte ei kirjutaks ainult teksti, kasuta vähemalt 20B mudelit. Enne lõplikku valikut katseta oma tegelikku töövoogu.

Samal põhjusel ei ole soovitatav kasutada kohaliku mudeliga ajastatud rutiine. Järelevalveta töö, mis ei saa tööriistu kasutada, ei anna kasulikku tulemust.

## Mis muutub mootori vahetamisel

Taibu hoiab kasutuskogemuse kõigi mootorite puhul ühesugusena ja teeb vajalikud kohandused sinu eest:

- **Sinu juhised** edastatakse Claude'ile otse ning teistele faili `AGENTS.md` kaudu, mida nad automaatselt loevad.
- **Sinu oskused** kopeeritakse kausta, kust vastav mootor neid otsib. Claude loeb kausta `.claude/skills`, Codex ja kohalikud mudelid kausta `.agents/skills`. Sina ei pea sellele mõtlema.
- **Kaldkriipsukäsud**, näiteks `/onboard`, töötavad kõikjal. Ainult Claude tunneb need ise ära. Teiste mootorite puhul teisendab Taibu käsu enne saatmist täielikuks juhiseks.
- **Rutiinid** töötavad sinu valitud mootoriga. Lehel Rutiinid näed, millist mootorit kasutatakse, ja saad hoiatuse, kui see pole valmis.
- **Ühendatud tööriistad** on mootoripõhised. Claude ja Codex hoiavad kumbki oma loendit, seega ei ole ühe mootoriga ühendatud tööriist automaatselt teisega ühendatud.

Kaks asja töötavad ainult Claude'iga: **Gmail, Google Drive ja Google Calendar**, sest need on seotud sinu Anthropicu kontoga ega ole Taibu paigaldatud tööriistad, ning **õiguste alampiir**, mis blokeerib ohtlikud käsud igas režiimis. Teiste mootorite puhul töötab ajastatud töö liivakastis, mis ei lase sellel sinu projektist väljuda.

Väljalogimine: **Seaded → Üldine → "Logi välja"**, nupu **"Logi uuesti sisse"** kõrval, logib Claude'i või ChatGPT sellest arvutist välja. Sisse saad uuesti logida igal ajal.

## Mootori vahetamine

Mootori vahetamine on kohene ja turvaline. See muudab vastuseid andvat AI-d, mitte sinu andmeid. Iga vestlusseanss kuulub ühele mootorile. Pärast mootori vahetamist saada uus sõnum. Uus mootor tutvub projektiga selle failide kaudu (CLAUDE.md / AGENTS.md, memory.md, context/).
