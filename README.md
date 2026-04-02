# ICU Companion — Vercel Deployment

## Struktura
```
/
├── index.html      ← App-i kryesor
├── api/
│   └── claude.js   ← Proxy për Anthropic API (server-side)
└── vercel.json     ← Konfigurim Vercel
```

## Hapat e Deployment

### 1. Krijo llogari në Vercel
Shko te https://vercel.com dhe regjistrohu falas.

### 2. Instalo Vercel CLI
```bash
npm install -g vercel
```

### 3. Deploy
```bash
cd icu-vercel
vercel
```
Ose drag & drop folder-in në https://vercel.com/new

### 4. Shto API Key (i rëndësishëm!)
Pas deploy-it:
- Hap Vercel Dashboard → projekti yt
- Settings → Environment Variables
- Shto: Name = `ANTHROPIC_API_KEY`, Value = `sk-ant-api03-...`
- Shtyp Save
- Redeploy projektin (Deployments → Redeploy)

### 5. Hap në telefon
- Hap URL-në e Vercel nga Safari (iPhone) ose Chrome (Android)
- Share → "Add to Home Screen"
- Funksionon si app nativ!

## Siguria
- API key ruhet vetëm në Vercel server
- Nuk shihet kurrë nga browser-i
- Të dhënat e pacientit ruhen vetëm në telefonin tënd (localStorage)
- Foto nuk ruhen — përdoren vetëm për ekstraktim

## Kostot
- Vercel: FALAS (Hobby plan — 100k thirrje/muaj)
- Anthropic API: ~$0.01-0.05 për çdo ekstraktim foto ose pyetje AI
