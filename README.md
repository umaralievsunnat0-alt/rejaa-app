# Kundalik: rejalar + ingliz tili (Telegram mini app)

## Tuzilma
- `backend/` — bot + API + eslatmalar (kompyuteringizda yoki serverda ishlaydi)
- `docs/` — mini app (GitHub Pages). Repo sozlamalarida: Settings → Pages → Branch: main, papka: `/docs`

## Kompyuterda ishga tushirish
1. `cd backend && pip install -r requirements.txt`
2. `.env.example` ni `.env` ga nusxalab to'ldiring (TELEGRAM_TOKEN, WEBAPP_URL = GitHub Pages manzili)
3. Tunnel: `cloudflared tunnel --url http://localhost:8080` → chiqqan `https://....trycloudflare.com` ni `.env` dagi `API_URL` ga yozing (tunnel har yoqilganda manzil o'zgaradi, GitHub'dagi faylga tegmaysiz)
4. `python bot.py` (Windows: `start.bat`)
5. Botda /start → "Mini appni ochish"

## Eski ma'lumotlarni ko'chirish
`tasks.db` va `lugat.db` ni `backend/` ga qo'ying, bot.py ni bir marta ishga tushirib to'xtating, so'ng:
`python migrate.py SIZNING_TELEGRAM_ID`

## Serverga ko'chirish (24/7)
Kodni serverga nusxalang, tunnel o'rniga doimiy HTTPS manzilni `API_URL` ga yozing, botni `systemd` yoki Docker bilan ishga tushiring.
