# İlişki Haritası (Relationship Map)

<p align="center">
  <img src=".github/kapak.gif" alt="Sixty days of reminders for three fictional people, due every 14, 30 and 60 days" width="100%">
</p>

<p align="center"><b>Know who to call today. A personal contact tracker built on the pinging idea from Never Eat Alone.</b></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-PolyForm%20Noncommercial-0b2545" alt="license: PolyForm Noncommercial"></a>
  <a href="package.json"><img src="https://img.shields.io/badge/Next.js-15-000000" alt="Next.js: 15"></a>
  <a href="data/seed.json"><img src="https://img.shields.io/badge/people-fictional-2e7d32" alt="people: fictional"></a>
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> · <a href="#run-it">Run it</a> · <a href="#privacy">Privacy</a> · <a href="README.tr.md">Türkçe</a>
</p>


Keith Ferrazzi suggests staying in touch with people at regular intervals. I kept that list in a spreadsheet until it stopped working, so I turned it into an app for one person.

## What it does

- You give each person a circle and a rhythm: 14, 30 or 60 days. The app works out who is due today.
- Logging a call or a message takes three taps on a phone.
- A network map links people through shared workplaces, schools, sectors and cities.
- It imports LinkedIn's `Connections.csv` and profile PDFs, and exports to Excel, CSV and JSON.
- Edits keep their history, so old details are not lost.

## Run it

You need Node and a free [Supabase](https://supabase.com) project.

```bash
git clone https://github.com/FlyerFukas/iliski-haritasi-acik.git
cd iliski-haritasi-acik
npm install
cp .env.local.example .env.local   # fill in the values
# run the SQL files in supabase/migrations/ in order
npm run seed                       # loads the fictional people
npm run dev                        # http://localhost:3000/<APP_SLUG>
```

The root address returns 404 on purpose. The interface is in Turkish.

## Privacy

It is made for a single user, behind a secret path and a password. The people in `data/seed.json` are invented, and no real contact is in this repo. The "learned link" suggestions on the map come from a separate closed engine, so that panel stays empty here. The rest works without it.

## Licence

Source-available. Free for noncommercial use under [PolyForm Noncommercial 1.0.0](LICENSE).
