import time, secrets
from fastapi import FastAPI, Header, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import HTMLResponse
from pydantic import BaseModel

app = FastAPI()
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_methods=["*"], allow_headers=["*"])

FREE_MSG_PER_DAY = 20
TOKENS = {}

class ChatIn(BaseModel):
    message: str

@app.get("/guest")
def guest():
    tok = secrets.token_urlsafe(24)
    TOKENS[tok] = {"plan": "free", "count": 0, "day": time.strftime("%Y-%m-%d")}
    return {"token": tok}

def check(tok):
    s = TOKENS.get(tok)
    if not s: raise HTTPException(401, "invalid token")
    today = time.strftime("%Y-%m-%d")
    if s["day"] != today: s["day"], s["count"] = today, 0
    if s["plan"] == "free" and s["count"] >= FREE_MSG_PER_DAY:
        raise HTTPException(429, "free message limit reached")
    s["count"] += 1
    return s

KB = [
 (("rsi",), "RSI is 0 to 100. Above 70 = overbought, below 30 = oversold, 40-60 = neutral. Confirm with trend."),
 (("macd",), "MACD compares 12 and 26 EMA. MACD above signal line = bullish momentum, below = bearish."),
 (("stop loss","stoploss","sl"), "Stop-loss limits your loss. Risk only 1-2% of capital per trade. Example: buy at 100, SL at 95 = max loss 5."),
 (("position size","how much","size","lot"), "Position size = (Capital x Risk%) / (Entry - StopLoss). Example: 10,000 x 2% = 200 risk. Entry 100, SL 95 = 40 shares."),
 (("atr","volatil"), "ATR measures average price movement. High ATR = volatile (wider stop, smaller size). Low ATR = calm market."),
 (("bollinger","boll","band"), "Bollinger Bands = 20-period average +/- 2 std dev. Near upper band = stretched high. Near lower band = stretched low."),
 (("probability","guarantee","100%","sure"), "No system is 100% sure. This app gives a statistical estimate from backtesting. Always use a stop-loss."),
 (("broker","api","zerodha","binance","connect"), "Use read-only API keys in the Brokers tab. Never give withdrawal permissions."),
 (("plan","price","subscri","pay","pro","elite","free"), "Free: 3 signals/day + 20 chats. Pro: Rs.499/month. Elite: Rs.1,499/month. Tap Plans then scan QR to pay."),
 (("up","down","buy","sell","signal"), "Go to Signals tab, enter symbol like BTCUSDT, choose timeframe, tap Analyse. You get UP or DOWN + entry + stop-loss + target."),
 (("trend","ema","moving average"), "EMA20 above EMA50 = uptrend (bullish). EMA20 below EMA50 = downtrend (bearish)."),
 (("risk","loss","safe"), "Never risk more than 1-2% per trade. Always use stop-loss. Never trade money you can't afford to lose."),
 (("time","15m","1h","4h","1d","frame"), "15m = more signals + more noise. 1h or 4h = fewer signals + more reliable trends."),
]

def fallback(msg):
    m = msg.lower()
    for keys, ans in KB:
        if any(k in m for k in keys): return ans
    return "Ask me about RSI, MACD, ATR, Bollinger Bands, stop-loss, position size, trend, risk, brokers, or plans."

@app.post("/assistant")
async def assistant(body: ChatIn, authorization: str = Header("")):
    tok = authorization.replace("Bearer ", "").strip()
    check(tok)
    return {"reply": fallback(body.message), "source": "local"}

@app.post("/broker/connect")
async def broker_connect(authorization: str = Header("")):
    return {"ok": True}

@app.post("/payment/create")
async def payment_create(authorization: str = Header("")):
    return {"ok": True}

@app.get("/payment/status")
def payment_status(ref: str = ""):
    return {"status": "pending", "plan": "free"}

@app.get("/", response_class=HTMLResponse)
def index():
    with open("index.html", "r", encoding="utf-8") as f:
        return f.read()
