# Westrienen Meubels — Website

Productionklare React + Vite website met Supabase database.

## Lokaal starten

```bash
npm install
npm run dev
```

Open http://localhost:5173

## Online zetten (Vercel — aanbevolen, gratis)

1. Maak een account op https://vercel.com
2. Koppel je GitHub account
3. Maak een nieuw GitHub repository aan en push dit project:
   ```bash
   git init
   git add .
   git commit -m "eerste versie"
   git remote add origin https://github.com/JOUW-NAAM/westrienen-meubels.git
   git push -u origin main
   ```
4. Ga naar Vercel → "Add New Project" → selecteer je repository
5. Voeg environment variables toe in Vercel (Settings → Environment Variables):
   - `VITE_SUPABASE_URL` → zie .env bestand
   - `VITE_SUPABASE_ANON_KEY` → zie .env bestand
6. Klik "Deploy" — de site is live!

## Supabase dashboard (berichten bekijken)

Ga naar https://supabase.com/dashboard/project/fxaqsorekbsiqdnwhkwa

- **contact_berichten** — alle berichten van het contactformulier
- **offerte_aanvragen** — alle offerteaanvragen met afmetingen en prijs

## Nog aanpassen vóór live gaan

- [ ] KvK-nummer in `src/App.jsx` (zoek op `12345678`)
- [ ] BTW-nummer in `src/App.jsx` (zoek op `NL000000000B01`)
- [ ] Portretfoto van Noud toevoegen (vervang placeholder op Over-pagina)
- [ ] Echte portfolio foto's toevoegen (vervang Unsplash links)
- [ ] Instagram/Facebook links aanpassen
- [ ] Domein koppelen in Vercel (Settings → Domains)

## Vercel koppelen aan eigen domein (westrienenmeubels.nl)

1. Vercel → Settings → Domains → voeg `westrienenmeubels.nl` toe
2. Vercel geeft DNS-instellingen
3. Voer die in bij je domeinprovider (bijv. TransIP, Hostnet)
4. Na max. 24 uur is het live op je eigen domein
