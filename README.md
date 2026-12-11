# Bot BingX Futuros — señal Binance Futures → ejecución BingX

Solo perpetuos USDT-M. Sin spot.

## Flujo
1. WebSocket de Binance Futures (kline 1m, ~250 ms) → evalúa en cada actualización, sin esperar el cierre de vela.
2. Filtros de señal: volumen ≥ `VOL_RATIO`× media, mínimo `MIN_QUOTE_VOL`, movimiento entre `MIN_MOVE` y `MAX_MOVE`, taker-compra ≥ `MIN_TAKER`, cierre en zona alta de la vela, filtro BTC.
3. Filtros en BingX (donde se ejecuta): divergencia de precio, spread, slippage estimado con el libro, contrato operable.
4. Tamaño por % del equity real hasta el SL (ATR 5m), margen aislado, apalancamiento fijado y verificado.
5. Entrada MARKET → SL STOP_MARKET obligatorio (si falla, cierra) → TP opcional.
6. Gestión: breakeven, trailing por R, time stop, SL por software de respaldo, sincronización con el exchange (adopta posiciones existentes y las protege).
7. Kill-switches: pérdida diaria, pérdidas consecutivas, máx posiciones.

## Despliegue en Railway
1. Sube la carpeta a GitHub. Renombra `_env.example` → `.env.example` y `_gitignore` → `.gitignore`.
2. Variables en Railway (ver `_env.example`). Región: UE o Asia (Binance Futures bloquea EE.UU.).
3. API de BingX: permisos Futuros + lectura, SIN retiro, con IP whitelist si puedes.

## Pasos para pasar a real
1. `LIVE_TRADING=NO` (por defecto): simula, valida cada orden con `order/test` de BingX y avisa por Telegram. Déjalo 1–2 días.
2. `LIVE_TRADING=YES` con `RISK_PCT` bajo (0.5–1) las primeras jornadas.
3. Comprueba en BingX que el SL aparece tras cada entrada.

## Notas
- Modo hedge / one-way se detecta solo.
- Si un par no existe con el mismo nombre en ambos exchanges (p. ej. 1000PEPE) se ignora; además hay guarda de divergencia de precio.
- El PnL de cierre en Telegram es aproximado (último precio); el real está en BingX.
- Sin garantías de beneficio. Cada trade puede perder el riesgo definido más slippage y comisiones.
