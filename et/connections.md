# Ühendused ja võtmed

Ühenda tööriist ühe korra. Seejärel saavad seda kasutada kõik agendid, oskused, rutiinid ja äpid. Ava **Seaded → "Ühendused"**.

![Ühendused](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-connections.png)

Iga tööriista juures kuvatakse **"Ühendatud"** või **"Saadaval"**. **"Testi"** teeb ühenduse kontrollimiseks ühe väikese päringu, mis ainult loeb andmeid. **"Juhend"** avab seadistusjuhendi.

## Kolm tüüpi ühendusi

- **API-võtmega tööriistad** (näiteks Stripe, HubSpot, QuickBooks, Meta Ads, Google Ads ning mõnel turul Merit Aktiva, Montonio või Pipedrive). Vajuta **"Ühenda"**. Taibu selgitab, milliseid võtmeid vajad ja kust need saada, ning aitab need sammhaaval lisada.
- **Otseühendused** (näiteks Notion, Slack, GitHub või brauser). Vajuta **"Ühenda"** ja Taibu aitab sul ühenduse sammhaaval seadistada.
- **Claude'i konto ühendused** (Gmail, Google Drive, Google Calendar). Need lülitatakse sisse Claude'i enda ühenduste seadetes ja toimivad kõigis projektides. Need on saadaval ainult Claude Code'i mootoris.

Pakutavad tööriistad erinevad turuti, sest eri turgudel kasutatakse erinevaid raamatupidamis- ja CRM-tööriistu.

Kui vahetad mootorit, saad nupuga **"Kopeeri siia"** kopeerida ühendused, mille oled teise mootori jaoks juba seadistanud.

## Võtmed

Ava **Seaded → "Võtmed"**. Sisesta võtme nimi (näiteks STRIPE_SECRET_KEY) ja väärtus ning vajuta **"Lisa"**. **"Näita"** kuvab väärtuse, **"Eemalda"** kustutab selle.

![Seaded, võtmed](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-keys.png)

**Ära kunagi kleebi API-võtit vestlusesse.** Taibu suunab sind alati sellele vahekaardile. Võtmed salvestatakse iga projekti jaoks eraldi sinu arvutis olevasse lihttekstifaili ja neid ei kuvata vestluses. Ära lisa seda kausta avalikesse repositooriumidesse ega jagatud ketastele.

AssemblyAI häälassistendi võtit hallatakse jaotises **Seaded → Kohanda → "Häälassistent"**.
