# Royal Spin Club

Tragaperras de 3 rodillos con créditos virtuales para Pi Browser. React + Vite + Tailwind y Node + Express.

## Antes de publicar: léelo

1. **Riesgo de rechazo por apuestas.** Las normas de Pi prohíben ofrecer o facilitar apuestas o loterías con PI "directa o indirectamente"
   (https://minepi.com/appstudio_community_guidelines/). Aquí no hay canje, pero se venden por PI créditos que se juegan al azar.
   Nadie salvo Pi puede confirmar si lo admite. Alternativa más segura: vender solo aspectos por PI y que los créditos sean únicamente gratuitos.
2. **Marca.** El nombre "Royal Spin Club" no usa "Pi" (https://minepi.com/pi-trademark-guidelines/). Antes de publicar, comprueba que nadie
   lo tenga registrado (OEPM, EUIPO) y usa un dominio que no empiece por "pi". El título está en `frontend/src/config.js` y `frontend/index.html`.
3. **Normativa de tu país y edad mínima.** Los juegos de casino simulados con compras pueden tener reglas propias. Consulta a un profesional.

## Estructura

```
royal-spin-club/
├── README.md
├── backend/
│   ├── server.js            arranque
│   ├── package.json
│   ├── .env.example
│   ├── src/app.js           API (sesión, tiradas, aspectos, pagos, anuncios, ranking)
│   ├── src/config.js        precios, premios y probabilidades
│   ├── src/slots.js         sorteo en servidor
│   ├── src/db.js            base de datos JSON
│   ├── src/pi.js            Pi Platform API
│   └── test/api.test.js
└── frontend/
    ├── index.html           carga pi-sdk.js
    ├── package.json, vite.config.js, tailwind.config.js, postcss.config.js, .env.example
    ├── public/portada.jpg, validation-key.txt
    └── src/
        ├── App.jsx, main.jsx, config.js, index.css (los 6 temas)
        ├── lib/pi.js, lib/api.js, lib/audio.js (música y efectos)
        └── components/ Header, NavBar, SlotMachine, Reel, Skins, SkinPreview, Shop, Leaderboard, Splash, Effects
```

## 1. Probar en tu ordenador sin Pi (login simulado)

Necesitas Node 20 o superior. En una terminal:

    cd backend
    npm install
    cp .env.example .env        # Windows: copy .env.example .env
    # en .env pon ALLOW_MOCK_AUTH=true
    npm run dev

En otra terminal:

    cd frontend
    npm install
    cp .env.example .env
    # en .env pon VITE_MOCK_PI=true
    npm run dev

Abre http://localhost:5173. Los anuncios se simulan; los pagos no. Pruebas automáticas: `cd backend && npm test`.

## 2. Probar en el Sandbox de Pi

1. Pon `VITE_MOCK_PI=false`, `VITE_PI_SANDBOX=true` y `ALLOW_MOCK_AUTH=false`.
2. En Pi Browser abre `develop.pi` y registra una app nueva en **Pi Testnet**.
3. Copia su **API Key** en `backend/.env` (`PI_API_KEY`). No la subas a GitHub ni la pongas en el frontend.
4. En la configuración de la app, como URL de desarrollo pon `http://localhost:5173`.
5. Configura la cartera de la app (necesaria para recibir pagos de prueba).
6. Reinicia backend y frontend.
7. En el checklist de la app busca la URL **Sandbox** y ábrela en el navegador del ordenador. Verás un código.
8. En la app móvil de Pi: Pi Utilities → **Authorize Sandbox** → escribe el código.
9. Prueba: login (100 créditos), tiradas, comprar un paquete con Test-PI y aspectos.

Guía oficial: https://pi-apps.github.io/pi-sdk-docs/getting-started/Sandbox

## 3. Publicar (HTTPS, para usarla en el móvil)

El backend sirve también el frontend compilado, así que basta un servidor:

    cd frontend && npm install && npm run build    # con VITE_MOCK_PI=false
    cd ../backend && npm install --omit=dev && NODE_ENV=production npm start

- Hosting con HTTPS y **disco persistente** (si el disco se borra al redesplegar, se pierden los saldos). Una sola instancia.
- Haz copias de `backend/data/db.json`.
- Sustituye `frontend/public/validation-key.txt` por la clave de verificación de dominio del portal y vuelve a compilar.
- Pon esa URL como URL de la app en el portal.
- Para Mainnet: app en Mainnet con su propia API Key, `VITE_PI_SANDBOX=false`, recompilar, y KYC de desarrollador para listarla.
- Añade una política de privacidad y términos (el portal los pide).

## Anuncios

El botón usa `Pi.Ads` y el servidor comprueba cada `adId` (`mediator_ack_status = granted`).
Para monetizar con anuncios, Pi tiene que aprobar tu app; hasta entonces pueden no estar disponibles. Límite: 10 al día.

## Reglas del juego

| Premio | Probabilidad | Multiplicador |
|---|---|---|
| π π π | 0,5 % | x20 |
| 7 7 7 | 1,5 % | x10 |
| 💎💎💎 | 4 % | x5 |
| 🍒🍒🍒 | 6 % | x2 |
| 2 cerezas | 38 % | x1 |
| Sin premio | 50 % | x0 |

Retorno teórico: 95 %. Se cambia en `backend/src/config.js` y se muestra al jugador dentro de la app.

- Ranking **Total**: créditos actuales. **Diario/Semanal**: premios netos ganados en el periodo (UTC).

## Portada y sonido

- Portada: `frontend/public/portada.jpg`. El botón animado está colocado sobre el "Tap to spin" del dibujo (`.cover-btn` en `index.css`).
- Música y efectos: `frontend/src/lib/audio.js`. Empiezan al tocar la portada; el botón del altavoz los silencia.
