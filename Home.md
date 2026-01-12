Cuncibot Wiki

Tartalom

1. Áttekintés


2. Rendszerkövetelmények (Linux)


3. Telepítés Linuxon (lépésről lépésre)


4. Python környezet


5. Függőségek


6. API kulcsok beállítása


7. Konfiguráció (CFG) magyarázat


8. Indítás


9. Docker futtatás (opcionális)


10. Logok és monitorozás


11. Gyakori hibák


12. Biztonsági megjegyzések




---

1. Áttekintés

A Cuncibot egy ADX-szűrt, ATR-alapú grid trading bot Bybit USDT-M (linear) piacokra.
Célja oldalazó piacokban profitot termelni, miközben trend esetén automatikusan szünetel.

Ez a wiki üzemeltetéshez készült, nem stratégiai oktatóanyag.


---

2. Rendszerkövetelmények (Linux)

Ajánlott:

Ubuntu 20.04 LTS vagy újabb

1 vCPU

1 GB RAM

5 GB szabad tárhely

Stabil internetkapcsolat


Támogatott:

Ubuntu

Debian

bármely modern Linux disztró



---

3. Telepítés Linuxon (lépésről lépésre)

3.1 Rendszer frissítése

```sudo apt update && sudo apt upgrade -y```

3.2 Szükséges csomagok

```sudo apt install -y \
  python3 \
  python3-pip \
  python3-venv \
  git \
  tzdata```

Ellenőrzés:

```python3 --version```

Elvárt: Python 3.10+


---

4. Python környezet (ajánlott)

Virtuális környezet létrehozása:

```python3 -m venv .venv
source .venv/bin/activate```

Ha aktív, ilyet látsz:

```(.venv) user@server:~/cuncibot$```


---

5. Függőségek telepítése

5.1 requirements.txt használata

```pip install -r requirements.txt```

A fájl tartalma:

ccxt>=4.2.0
pandas>=2.0.0


---

6. API kulcsok beállítása (KÖTELEZŐ)

⚠️ Soha ne írd be az API kulcsot a kódba.

6.1 Bybit API kulcs létrehozása

Permissions:

✅ Trade

❌ Withdrawal


Ajánlott: IP whitelist


6.2 Environment variable beállítása

```export BYBIT_API_KEY="your_api_key"
export BYBIT_API_SECRET="your_api_secret"```

Ellenőrzés:

```echo $BYBIT_API_KEY```


---

7. Konfiguráció (CFG) magyarázat

A bot minden beállítása a CFG dictben van.

7.1 Piac

"market": {
    "symbol": "DOGE/USDT:USDT",
    "timeframe": "15m",
    "ohlcv_limit": 300,
    "poll_seconds": 15,
}

7.2 Grid

"grid": {
    "lookback_bars": 48,
    "atr_period": 14,
    "atr_buffer": 0.5,
    "max_grids": 20,
    "min_step_pct": 0.001,
    "order_count_cap": 40,
    "refill_ratio": 0.7,
}

7.3 ADX regime

"regime": {
    "adx_period": 14,
    "adx_on": 25.0,
    "adx_off": 35.0,
}

7.4 Risk

"risk": {
    "equity_usdt_assumed": 80.0,
    "grid_equity_ratio": 0.6,
    "daily_dd_usdt": 15.0,
}

7.5 ADX cooldown

"adx": {
    "cooldown_sec": 60,
}


---

8. Indítás

```python bot.py```

Sikeres indulás:

--- Cuncibot FINAL elindult ---
LOOP 2026-01-12T08:15:00+00:00

Ajánlott:

első futás kis tőkével

legalább 24 órás megfigyelés



---

9. Docker futtatás (opcionális)

9.1 Build

```docker build -t cuncibot .```

9.2 Run
```
docker run -d \
  -e BYBIT_API_KEY=your_key \
  -e BYBIT_API_SECRET=your_secret \
  --name cuncibot \
  cuncibot
```

---

10. Logok és monitorozás

A bot JSONL formátumban logol:

```grid_bot_log.jsonl```

Események:

START_SESSION

ADX_PAUSE

GRID_REBUILD

GRID_REFILL

DAILY_DD_STOP

LOOP_ERROR


Elemzéshez:

pandas

Jupyter Notebook

Grafana / Loki



---

11. Gyakori hibák

❌ Nincs order

ADX túl magas

Piac trendel

Range túl szűk


❌ Folyamatos rebuild

ATR buffer túl kicsi

Timeframe túl alacsony


❌ Daily DD STOP

Leverage túl magas

Volatilis piac

Rossz timeframe


Megoldás: leverage 5×


---

12. Biztonsági megjegyzések

API kulcs soha ne legyen commitolva

Használj isolated margint

Mindig legyen daily DD limit

Ne hagyd felügyelet nélkül napokig



---
