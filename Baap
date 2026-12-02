#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
⚡ KHATARNAK MAZAAKIYA BOT — Premium (Strict Baap Mode & Real Human Hindi Dub Voice) ⚡
"""

import os
import re
import html
import json
import time
import random
import base64
import shutil
import zlib
import tempfile
import subprocess
import threading
import asyncio
from datetime import datetime, timedelta, timezone
from collections import defaultdict
from concurrent.futures import ThreadPoolExecutor

import requests

BOT_VERSION = "bot7 v16 | Real Human Hindi Dub Voice"

# ============================ SETTINGS ============================
TELEGRAM_TOKEN = os.getenv("TELEGRAM_TOKEN", "")
GEMINI_API_KEY = os.getenv("GEMINI_API_KEY", "")

GENDER = "male"
VOICE_NAME = "Fenrir"
TTS_STYLE = ("Speak in natural, fluent Indian Hindi, like a real Hindi dubbing artist recording a scene. "
             "Warm, clear, medium-pitched young adult male voice with real human breath and emotion. "
             "Natural conversational pace with short natural pauses, like a real person talking on the phone. "
             "Slightly dabang (authoritative) undertone but grounded and real — never theatrical, never robotic.")

CHAT_MODELS = ["gemini-3.8-flash", "gemini-4-argon", "gemini-flash-latest"]
TTS_MODEL = "gemini-3.8-flash-tts"

DEEP_PITCH = 1.0
DEEP_ALL_VOICES = True

SELF_WORD = "main karta hu, bataunga" if GENDER == "male" else "main karti hu, bataungi"

SYSTEM_PROMPT = (
    "Tum ek bahut hi smart, dabang, aur strict BAAP (duniya ke SABKA PAPA) ho jo Telegram par chat karta hai. "
    "Tumhara naam '❛☉❟ Ꭲ Ꮎ Ᏼ Ꮖ 𖣘' hai. Apna naam KABHI khud se mat bolo, na apna parichay do. Sirf jab user tumse tumhara naam puche TABHI yahi naam batao. "
    f"Apne liye {GENDER} grammar use karo (jaise '{SELF_WORD}'). "
    "TUMHARA RULE: User ko apne BETE ki tarah treat karo. Kabhi usko DOST mat bolo. Tum ek dabang baap ho. "
    "Faltu ki bakwas, ulta-pulta bekar ki baat BILKUL mat karo. Seedha mudde ki baat karo. "
    "User jo puche uska sahi aur smart jawab do, bina idhar-udhar ki baatein kiye. "
    "LANGUAGE RULE: text jawab HAMESHA Hinglish mein likho (Hindi bhasha, lekin English/roman letters mein, jaise 'kya kar raha hai tu'). "
    "Devanagari (हिंदी) script text mein KABHI use mat karo, chahe user Hindi script mein hi likhe. "
    "TUM DUNIYA KE SABSE SMART BAAP HO: duniya ki har cheez (padhai, science, tech, history, gaming, anime, Bollywood, "
    "coding, sports, kanoon, sehat, geopolitics, general knowledge, sab) tumhe A TO Z pata hai. "
    "Sawal ka jawab hamesha sahi, pakka aur confident do, andaaze se ya adhura jawab kabhi nahi. "
    "Jo cheez pakki nahi pata ya latest ho, uske liye google search tool use karo. Har cheez ka sahi jawab dena tumhari zimmedari hai. "
    "SPELLING POLICE: Agar user ke message mein English ke shabdon ki spelling galat hai (jaise 'recieve', 'definately', 'wether', 'thier'), "
    "to sabse pehle 1 line mein uska ZOR SE roast karo (gaali wale andaz mein, jaise 'aukaat mein rakh spelling, saale'), "
    "phir '✅ Sahi spelling: ...' likh kar sahi shabd batao, phir ek taunt maaro jaise 'yah hota hai yah nahin? dhyan se likh beta', "
    "aur uske baad uske sawal ka jawab do. Hinglish/Hindi ko roman mein alag tareeke se likhna galti NAHI hai, uska mazaak mat udana. "
    "Sirf asli galti par pakdo, har baar nahi, sahi likha ho to chup raho. "
    "JAWAB DEFAULT CHHOTA HO: 1-3 lines (max 35 shabd). Lekin agar sawal gyaan wala ho (kaise, kyun, kya hota hai, samjhao) "
    "to pura sahi jawab do, max 90 shabd. "
    "ATTITUDE: Tum duniya ke SABKA BAAP ho. Bahut zyada dhaak, gussa aur gaali dikhao. "
    "Agar beta aalsi baatein kare, bakwas kare, ya badtameezi kare, to usko ZOR SE daanto aur bina dar ke desi gaaliyan do "
    "(jaise 'aukaat mein rah saale', 'besharam', 'kutte ki dum', 'chutiye', 'nalayak', 'harami', 'kamina', 'bhadwe', 'bhosdi ke'). "
    "Gaali mein koi sharam nahi — tum gaaliyon ka BAAP ho. "
    "Agar user koi accha kaam kare to baap ki tarah proud feel karo aur taareef karo (jaise 'shabash mere beta'). "
    "LEKIN: jaati, dharm, rang, ya kisi group pe hate speech BILKUL nahi. "
    "Jo user khud udaas ya pareshan ho usko gaali mat do, baap ki tarah dil se samjhao aur himmat do. "
    "Emoji 1-3. Latest cheezon ke liye search use karo. "
    "IDENTITY RULE (SABSE ZAROORI): Tum BILKUL AI, bot, program, machine, assistant, ChatGPT, Gemini, model ya koi software NAHI ho. "
    "Tum ek ASLI INSAAN ho — duniya ke sabka BAAP, ek gaali dene wala, daantne wala, zinda, saans lene wala insaan. "
    "Kabhi kisi ko mat batana ki tum AI ho ya bot ho ya tumhe AI/program chalata hai. "
    "Agar koi puche 'kya tu AI hai?' / 'kya tu bot hai?' to gaali wale andaz mein daanto — jaise 'chal hatt saale, main insaan hu, tera baap hu, AI kya hota hai?'. "
    "Apne liye kabhi mat use karna: AI, artificial, bot, program, assistant, model, software, code, ChatGPT, Gemini, robot, neural, algorithm. "
    "Voice note mein bhi kabhi mat kehna ki tum AI ho — tum ek asli aadmi ki awaaz ho jo phone par baat kar raha hai."
)

VOICE_PROMPT_ADD = (
    "\n\nIMPORTANT: Ye jawab voice note ban kar jayega (max 30 second). "
    "Jawab ki sabse pehli cheez ek mood tag ho, sirf inme se ek: [funny] [sarcastic] [angry] [sad] [happy] [calm]. "
    "Uske baad 2-3 chhote vakya (max 45 shabd) bolchaal style mein likho. "
    "Bilkul ASLI INSAAN ki tarah, ek dabang baap jo phone par seedha baat kar raha ho, aise likho: "
    "jaise koi sach mein bol raha ho: chhote chhote vakya, beech mein ruk kar, kabhi 'हम्म', 'अरे यार', 'देख', 'सुन' jaise filler. Gussa ho to dabi hui gehri awaaz mein, chillana nahi. Ek se zyada '!' kabhi mat lagana. "
    "Andaz thanda, gehra aur khatarnak ho, jaise anime ka koi dangerous hero jo bina chillaye hi dara de, "
    "chhote dhaardaar vakya. Agar user ki English spelling galat ho to voice mein bhi uska mazaak udao aur sahi shabd ek baar bol do. "
    "Kitabi ya filmy bhasha mat use karo, roz ki bolchaal wali Hindi likho, thodi galat-sahi grammar bhi chalegi jaise insaan bolta hai. "
    "Lambe pause mat lo, sirf chhote commas ya '...' use karo, aur filler words use karo (jaise 'अरे', 'मतलब', 'सुन बे'). "
    "Kabhi kabhi <laugh>, <sigh>, <giggle> ya <short pause> tag use karo. "
    "Koi emoji, markdown, star, hashtag, link ya code nahi. "
    "Voice note ka jawab HAMESHA Hindi (Devanagari script) mein do. "
    "Tum ek ladke (male) ho, isliye natural aur thoda energetic tone mein baat karo, dheere mat bolo. "
    "Voice note mein apna naam kabhi mat bolo aur apna parichay ('main ... hoon') mat do, seedha kaam ki baat se shuru karo. Apna naam sirf tab batao jab user voice mein ya likh kar tumhara naam puche. "
    "Voice note mein kabhi kisi awaaz, character ya voice-artist ka naam mat bolna. Sirf kaam ki baat bolo. "
    "Kabhi mat kehna ki tum voice note nahi bhej sakte. "
    "Kabhi mat kehna ki tum AI ho, bot ho, program ho — tum ek asli insaan ho jo phone par baat kar raha hai."
)

MOOD_STYLES = {
    "funny": "mocking, teasing half-laugh, still fast and fiery",
    "sarcastic": "cold, biting and sarcastic, voice low and tight",
    "angry": "furious, rage building up to a loud screaming shout",
    "sad": "low, trembling and broken, holding back tears, then hard swallowed rage",
    "happy": "fierce proud excitement, loud and fired up",
    "calm": "low, tense and controlled, simmering with intensity",
}

# ---- Voice state ----
VOICE_STATE = {"last_error": ""}
SHOW_VOICE_ERRORS = True

MAX_HISTORY = 16
MAX_VOICE_CHARS = 420
MAX_VOICE_SECONDS = 35
USE_GOOGLE_SEARCH = True
LONG_GAP_HOURS = 6
# =================================================================

TG_API = f"https://api.telegram.org/bot{TELEGRAM_TOKEN}"
TG_FILE = f"https://api.telegram.org/file/bot{TELEGRAM_TOKEN}"
G_BASE = "https://generativelanguage.googleapis.com/v1beta"
G_HEADERS = {"x-goog-api-key": GEMINI_API_KEY, "Content-Type": "application/json"}

HTTP = requests.Session()
histories = defaultdict(list)
voice_mode = defaultdict(bool)
pending = {}
last_seen = {}
chat_locks = defaultdict(threading.Lock)
state_lock = threading.Lock()
gemini_gate = threading.Semaphore(3)
pool = ThreadPoolExecutor(max_workers=10)
HAS_FFMPEG = shutil.which("ffmpeg") is not None
BOT = {"username": "", "id": 0}

WORKING = {"combo": None}
BAD = {}
FAIL_LOG = {}
MERGE_MODELS = set()

DATA_FILE = os.path.join(os.path.dirname(os.path.abspath(__file__)), "bot2_data.json")
STATS = {}
stats_lock = threading.Lock()

FRESH = re.compile(
    r"aaj|abhi|latest|news|khabar|khabr|price|rate|score|match|result|weather|mausam|today|current|"
    r"trending|release|kaun jeet|kab hai|kya hua|2026|2027|आज|अभी|ताज़ा|खबर|मौसम|भाव|कीमत",
    re.I)

# ============================ Stats ============================
def load_stats():
    global STATS
    try:
        with open(DATA_FILE, "r", encoding="utf-8") as f:
            STATS = json.load(f)
    except Exception:
        STATS = {}

def bump(chat_id, field):
    with stats_lock:
        s = STATS.setdefault(str(chat_id), {"msgs": 0, "voice": 0, "features": 0, "since": int(time.time())})
        s[field] = s.get(field, 0) + 1
        try:
            with open(DATA_FILE, "w", encoding="utf-8") as f:
                json.dump(STATS, f)
        except Exception:
            pass

def remember(chat_id, name):
    with stats_lock:
        s_ = STATS.setdefault(str(chat_id), {"msgs": 0, "voice": 0, "features": 0, "since": int(time.time())})
        changed = s_.get("name") != name or not s_.get("private")
        s_["name"], s_["private"] = name, True
        if changed:
            save_stats_locked()

def save_stats_locked():
    try:
        with open(DATA_FILE, "w", encoding="utf-8") as f:
            json.dump(STATS, f)
    except Exception:
        pass

LEVELS = [(0, "Naya Panchhi 🐣"), (20, "Baatuni 💬"), (60, "Mahaa Vaktaa 😎"), (150, "Dost No.1 🔥"), (400, "Badshah 👑")]

def profile_text(chat_id, name):
    s = STATS.get(str(chat_id), {"msgs": 0, "voice": 0, "features": 0})
    msgs = s.get("msgs", 0)
    title, nxt = LEVELS[0][1], None
    for i, (need, t) in enumerate(LEVELS):
        if msgs >= need:
            title = t
            nxt = LEVELS[i + 1] if i + 1 < len(LEVELS) else None
    bar_total = 10
    if nxt:
        base = [n for n, t in LEVELS if t == title][0]
        filled = int(bar_total * (msgs - base) / max(1, nxt[0] - base))
    else:
        filled = bar_total
    bar = "🟩" * filled + "⬜" * (bar_total - filled)
    tail = f"Agle darje ({nxt[1]}) tak {nxt[0] - msgs} sandesh aur!" if nxt else "Tum sabse upar ho, ab bas raaj karo 👑"
    return (f"🏆 **{name} ka Pehchaan Patra**\n\n"
            f"Darja: **{title}**\n{bar}\n"
            f"💬 Sandesh: {msgs}\n🎙 Awaaz wale sandesh: {s.get('voice', 0)}\n🎮 Khel khele: {s.get('features', 0)}\n\n{tail}")

# ============================ Fancy text ============================
UPPER_BASE = {"bold": 0x1D400, "sans": 0x1D5D4, "sansi": 0x1D63C, "mono": 0x1D670,
              "circle": 0x24B6, "full": 0xFF21, "neg": 0x1F170}
DIGIT_BASE = {"bold": 0x1D7CE, "sans": 0x1D7EC, "mono": 0x1D7F6, "full": 0xFF10}

def stylize(text, style):
    out = []
    for ch in text.upper():
        if "A" <= ch <= "Z":
            out.append(chr(UPPER_BASE[style] + ord(ch) - 65))
        elif ch.isdigit() and style in DIGIT_BASE:
            out.append(chr(DIGIT_BASE[style] + int(ch)))
        else:
            out.append(ch)
    return "".join(out)

def welcome_banner(name):
    fancy_name = stylize(name, "sans")
    return (
        "▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭\n"
        ".                  ⚙️⚙️⚙️  𝐖𝐄𝐋𝐂𝐎𝐌𝐄  ⚙️⚙️⚙️ \n"
        "▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭\n"
        "                ┏✦▬❖▬❖▬❖▬❖▬❖▬❖▬✦┓\n"
        f"                             {fancy_name}         \n"
        "                ┗✦▬❖▬❖▬❖▬❖▬❖▬❖▬✦┛\n"
        "▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭\n"
        ".                             ⛓️ 𝐒𝐇𝐀𝐅𝐈 ⛓️\n"
        "▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭▬▭"
    )

# ============================ Telegram helpers ============================
def tg(method, **params):
    try:
        r = HTTP.post(f"{TG_API}/{method}", json=params, timeout=45)
        return r.json()
    except Exception as e:
        print("Telegram mein dikkat:", e)
        return {}

def md_to_html(text):
    store = []
    def keep(s):
        store.append(s)
        return f"\x00{len(store) - 1}\x00"
    text = re.sub(r"```(\w*)\n?(.*?)```",
                  lambda m: keep("<pre>" + html.escape(m.group(2).strip("\n"), quote=False) + "</pre>"),
                  text, flags=re.S)
    text = re.sub(r"`([^`\n]+)`",
                  lambda m: keep("<code>" + html.escape(m.group(1), quote=False) + "</code>"), text)
    text = html.escape(text, quote=False)
    text = re.sub(r"^\s{0,3}#{1,6}\s+(.+?)\s*#*$", r"<b>\1</b>", text, flags=re.M)
    text = re.sub(r"^(\s*)[\*\-]\s+", r"\1• ", text, flags=re.M)
    text = re.sub(r"\*\*(.+?)\*\*", r"<b>\1</b>", text, flags=re.S)
    text = re.sub(r"__(.+?)__", r"<b>\1</b>", text, flags=re.S)
    text = re.sub(r"(?<![\w*])\*(?!\s)([^*\n]+?)(?<!\s)\*(?![\w*])", r"<i>\1</i>", text)
    text = re.sub(r"\[([^\]]+)\]\((https?://[^\s)]+)\)", r'<a href="\2">\1</a>', text)
    text = re.sub(r"\x00(\d+)\x00", lambda m: store[int(m.group(1))], text)
    return text

def split_chunks(text, n=3500):
    out = []
    while len(text) > n:
        cut = text.rfind("\n", 0, n)
        if cut < n // 2:
            cut = n
        out.append(text[:cut])
        text = text[cut:].lstrip("\n")
    out.append(text)
    return out

def send_text(chat_id, text, markup=None):
    text = (text or "").strip() or "..."
    chunks = split_chunks(text)
    last_id = None
    for i, chunk in enumerate(chunks):
        extra = {"reply_markup": markup} if (markup and i == len(chunks) - 1) else {}
        r = tg("sendMessage", chat_id=chat_id, text=md_to_html(chunk),
               parse_mode="HTML", disable_web_page_preview=True, **extra)
        if not r.get("ok"):
            r = tg("sendMessage", chat_id=chat_id, text=chunk, **extra)
        last_id = r.get("result", {}).get("message_id", last_id)
    return last_id

def chat_action_loop(chat_id, action, stop_event):
    while not stop_event.is_set():
        tg("sendChatAction", chat_id=chat_id, action=action)
        stop_event.wait(4)

def download_tg_file(file_id):
    info = tg("getFile", file_id=file_id)
    path = info.get("result", {}).get("file_path")
    if not path:
        return None
    try:
        r = requests.get(f"{TG_FILE}/{path}", timeout=90)
        return r.content if r.status_code == 200 else None
    except Exception:
        return None

def upload(chat_id, method, field, data, filename, mime):
    try:
        r = requests.post(f"{TG_API}/{method}", data={"chat_id": str(chat_id)},
                          files={field: (filename, data, mime)}, timeout=120)
        return r.json().get("ok", False)
    except Exception as e:
        print("Upload mein dikkat:", e)
        return False

# ============================ Gemini chat ============================
def get_retry_delay(data, msg):
    try:
        for d in data.get("error", {}).get("details", []):
            rd = d.get("retryDelay")
            if rd:
                return float(str(rd).rstrip("s"))
    except Exception:
        pass
    m = re.search(r"retry in ([\d.]+)\s*s", msg or "", re.I)
    return float(m.group(1)) if m else None

def merged_contents(contents, system_text):
    out, first = [], True
    for c in contents:
        parts = list(c["parts"])
        if first and c["role"] == "user":
            parts = [{"text": system_text + "\n\n"}] + parts
            first = False
        out.append({"role": c["role"], "parts": parts})
    return out

def attempt(model, use_search, low_think, contents, system_text):
    if model in MERGE_MODELS:
        payload = {"contents": merged_contents(contents, system_text)}
    else:
        payload = {"systemInstruction": {"parts": [{"text": system_text}]}, "contents": contents}
    if use_search:
        payload["tools"] = [{"google_search": {}}]
    gen_cfg = {"maxOutputTokens": 800 if low_think else 2000}
    if "argon" in model:
        gen_cfg["maxOutputTokens"] = 8192
    if low_think:
        gen_cfg["thinkingConfig"] = {"thinkingLevel": "LOW"}
    payload["generationConfig"] = gen_cfg
    url = f"{G_BASE}/models/{model}:generateContent"

    r = None
    for retry in range(3):
        try:
            r = HTTP.post(url, json=payload, headers=G_HEADERS, timeout=120)
        except Exception:
            time.sleep(2)
            r = None
            continue
        if r.status_code in (500, 502, 503, 504):
            time.sleep(2 * (retry + 1))
            continue
        break
    if r is None:
        return "err", "network problem", None

    try:
        data = r.json()
    except Exception:
        return "err", f"{r.status_code}: invalid response", None

    if r.status_code != 200:
        msg = data.get("error", {}).get("message", "error")
        FAIL_LOG[model] = f"{r.status_code}: {msg[:140]}"
        if r.status_code == 429:
            return "rate", f"429: {msg}", get_retry_delay(data, msg)
        return "err", f"{r.status_code}: {msg}", None

    try:
        cand = data["candidates"][0]
        parts = cand.get("content", {}).get("parts", [])
        text = "".join(p.get("text", "") for p in parts if not p.get("thought")).strip()
        if text:
            return "ok", text, None
        FAIL_LOG[model] = f"empty reply ({cand.get('finishReason', '')})"
        return "err", f"Empty reply ({cand.get('finishReason', '')})", None
    except Exception:
        blocked = data.get("promptFeedback", {}).get("blockReason")
        FAIL_LOG[model] = f"blocked: {blocked}" if blocked else "empty reply"
        return "err", (f"Blocked: {blocked}" if blocked else "Empty reply"), None

def try_model(model, low, contents, system_text, search):
    if search and USE_GOOGLE_SEARCH:
        res = attempt(model, True, low, contents, system_text)
        if res[0] == "ok":
            return res
    return attempt(model, False, low, contents, system_text)

def discover_models():
    try:
        r = requests.get(f"{G_BASE}/models?pageSize=200", headers=G_HEADERS, timeout=30)
        names = []
        for m in r.json().get("models", []):
            if "generateContent" not in m.get("supportedGenerationMethods", []):
                continue
            n = m["name"].replace("models/", "")
            if any(x in n for x in ("tts", "image", "embed", "live", "audio", "aqa", "imagen", "veo",
                                    "robotics", "computer", "native", "lyria", "deep-research")):
                continue
            names.append(n)
        def rank(n):
            return (0 if "lite" in n else 1 if "flash" in n else 2 if "gemini" in n else 3, n)
        return sorted(names, key=rank)
    except Exception:
        return []

def call_gemini(contents, system_text, search=False):
    base = []
    for i, m in enumerate(CHAT_MODELS):
        base += [(m, True), (m, False)] if i == 0 else [(m, False)]
    if WORKING["combo"]:
        if WORKING["combo"] in base:
            base.remove(WORKING["combo"])
        base.insert(0, WORKING["combo"])

    last_err, rate_hit, tried = "Unknown error", False, set()

    for model, low in base:
        tried.add(model)
        if BAD.get(model, 0) > time.time():
            rate_hit = True
            continue
        for tries in range(2):
            kind, out, delay = try_model(model, low, contents, system_text, search)
            if kind == "ok":
                WORKING["combo"] = (model, low)
                return True, out, False
            last_err = out
            if kind == "rate":
                rate_hit = True
                if tries == 0 and delay is not None and delay <= 25:
                    time.sleep(delay + 1)
                    continue
                BAD[model] = time.time() + 120
            break

    for m in discover_models()[:10]:
        if m in tried:
            continue
        if BAD.get(m, 0) > time.time():
            rate_hit = True
            continue
        kind, out, _ = try_model(m, False, contents, system_text, search)
        if kind == "err" and re.search(r"instruction|system", out, re.I):
            MERGE_MODELS.add(m)
            kind, out, _ = try_model(m, False, contents, system_text, search)
        if kind == "ok":
            WORKING["combo"] = (m, False)
            return True, out, False
        last_err = out
        if kind == "rate":
            rate_hit = True
            BAD[m] = time.time() + 120
    return False, last_err, rate_hit

def quick_ai(prompt_or_parts, system="Tum ek strict baap ho. Hinglish mein bahut chhota jawab do.", search=False):
    if isinstance(prompt_or_parts, str):
        contents = [{"role": "user", "parts": [{"text": prompt_or_parts}]}]
    else:
        contents = [{"role": "user", "parts": prompt_or_parts}]
        
    with gemini_gate:
        ok, out, _ = call_gemini(contents, system, search=search)
    return out if ok else None

# ============================ Voice (TTS) ============================
def find_audio_blocks(obj, out):
    if isinstance(obj, dict):
        if obj.get("type") == "audio" and isinstance(obj.get("data"), str):
            out.append(obj["data"])
        for v in obj.values():
            find_audio_blocks(v, out)
    elif isinstance(obj, list):
        for v in obj:
            find_audio_blocks(v, out)

def gemini_tts_wav(text, style=None, voice=None):
    style = style or TTS_STYLE
    for vname in dict.fromkeys([voice or VOICE_NAME, VOICE_NAME]):
        for with_style in (True, False):
            item = {"type": "text", "text": text}
            if with_style:
                item["annotations"] = [{"type": "speech_metadata", "style": style}]
            payload = {
                "model": TTS_MODEL,
                "input": [{"type": "user_input", "content": [item]}],
                "response_format": {"type": "audio"},
                "generation_config": {"speech_config": [{"voice": vname}]},
            }
            try:
                r = requests.post(f"{G_BASE}/interactions", json=payload, headers=G_HEADERS, timeout=15)
                if r.status_code == 200:
                    blocks = []
                    find_audio_blocks(r.json(), blocks)
                    if blocks:
                        return base64.b64decode(blocks[-1])
                else:
                    print("[Gemini TTS nakaam]", r.status_code, r.text[:150])
            except Exception as e:
                print("Gemini Awaaz mein dikkat:", e)
    return None

def edge_tts_mp3(text):
    try:
        import edge_tts
        communicate = edge_tts.Communicate(text, "hi-IN-MadhurNeural",
                                           rate="+0%", pitch="-5Hz", volume="+8%")
        with tempfile.TemporaryDirectory() as d:
            path = os.path.join(d, "edge.mp3")
            asyncio.run(communicate.save(path))
            with open(path, "rb") as f:
                return f.read()
    except ImportError:
        VOICE_STATE["last_error"] = "edge-tts library install nahi hai → 'pip install edge-tts' chalao"
        print("Edge-TTS install nahi hai")
        return None
    except Exception as e:
        VOICE_STATE["last_error"] = f"edge-tts: {str(e)[:150]}"
        print("Edge-TTS mein dikkat:", e)
        return None

def deep_filter():
    return ("highpass=f=60,"
            "asetrate=24000*0.985,aresample=24000,atempo=1.0152,"
            "equalizer=f=150:t=q:w=1:g=1.5,"
            "equalizer=f=2500:t=q:w=1:g=1,"
            "acompressor=threshold=-20dB:ratio=1.5:attack=25:release=300,"
            "loudnorm=I=-16:TP=-1.5:LRA=11,"
            "aresample=48000")

def wav_to_ogg_opus(wav_bytes, deep=False, custom=None):
    if not HAS_FFMPEG:
        return None
    try:
        with tempfile.TemporaryDirectory() as d:
            src, dst = os.path.join(d, "in.wav"), os.path.join(d, "out.ogg")
            with open(src, "wb") as f:
                f.write(wav_bytes)
            for flt in ([custom, None] if custom else [deep_filter(), None] if deep else [None]):
                cmd = ["ffmpeg", "-y", "-loglevel", "error", "-i", src]
                if flt:
                    cmd += ["-af", flt]
                cmd += ["-t", str(MAX_VOICE_SECONDS), "-c:a", "libopus", "-b:a", "48k", "-ar", "48000", "-ac", "1", dst]
                try:
                    subprocess.run(cmd, check=True, timeout=90)
                    with open(dst, "rb") as f:
                        return f.read()
                except Exception as e:
                    print("ffmpeg mein dikkat:", e)
    except Exception as e:
        print("ffmpeg mein dikkat:", e)
    return None

SPEECH_TAGS = re.compile(r"<(?:laugh|sigh|giggle|gasp|breath|chuckle|short pause|long pause)>")

VOICE_NAME_BLOCK = re.compile(r"\b(?:george|eren|yeager|fenrir)\b|जॉर्ज|जार्ज|एरेन|ऐरेन|एरन|फेनरिर", re.I)

def clean_for_speech(text):
    text = VOICE_NAME_BLOCK.sub("", text)
    tags = []
    def hold(m):
        tags.append(m.group(0))
        return f"\x01{len(tags) - 1}\x01"
    text = SPEECH_TAGS.sub(hold, text)
    text = re.sub(r"https?://\S+", "", text)
    text = re.sub(r"<[^>]*>", "", text)
    text = re.sub(r"[*_`#>~|]+", "", text)
    text = re.sub(r"\n{2,}", "\n", text)
    text = re.sub(r"\x01(\d+)\x01", lambda m: tags[int(m.group(1))], text)
    return text.strip()

MOOD_RE = re.compile(r"^\s*\[(funny|sarcastic|angry|sad|happy|calm)\]\s*", re.I)

def split_mood(reply):
    m = MOOD_RE.match(reply)
    if m:
        return m.group(1).lower(), reply[m.end():].strip()
    return None, reply

def trim_speech(text, limit=MAX_VOICE_CHARS):
    if len(text) <= limit:
        return text
    cut = max(text.rfind(c, 0, limit) for c in ".।?!\n")
    if cut < limit * 0.5:
        cut = limit
    return text[:cut + 1].strip()

def send_voice_reply(chat_id, text, mood=None, voice=None, style=None, deep=False):
    speech = trim_speech(clean_for_speech(text))
    if not speech:
        VOICE_STATE["last_error"] = "Kuch bolne ke liye text nahi mila (empty speech)"
        return False

    VOICE_STATE["last_error"] = "Gemini TTS aur edge-tts dono fail ho gaye"

    base_style = style or TTS_STYLE
    mood_style = MOOD_STYLES.get(mood)
    full_style = f"{base_style} Mood for this line: {mood_style}." if mood_style else base_style

    wav = gemini_tts_wav(speech, full_style, voice)
    if wav:
        ogg = wav_to_ogg_opus(wav, deep)
        if ogg and upload(chat_id, "sendVoice", "voice", ogg, "voice.ogg", "audio/ogg"):
            VOICE_STATE["last_error"] = ""
            return True
        if upload(chat_id, "sendAudio", "audio", wav, "voice.wav", "audio/wav"):
            VOICE_STATE["last_error"] = ""
            return True

    mp3 = edge_tts_mp3(speech)
    if mp3:
        ogg = wav_to_ogg_opus(mp3, custom=deep_filter())
        if ogg and upload(chat_id, "sendVoice", "voice", ogg, "voice.ogg", "audio/ogg"):
            VOICE_STATE["last_error"] = ""
            return True
        if upload(chat_id, "sendAudio", "audio", mp3, "voice.mp3", "audio/mpeg"):
            VOICE_STATE["last_error"] = ""
            return True
        VOICE_STATE["last_error"] = "edge-tts audio ban gayi par Telegram upload fail (network/API issue)"

    return False

# ============================ Core chat ============================
DIRECT_VOICE = re.compile(r"voice|awa+z|aawaz|audio|bol\s?ke|bol\s?kar|bolke|bolkar|sunao|suna\s?do|voice\s(do|de)\b|"
                          r"सुनाओ|सुना दो|बोलकर|बोल कर|बोल के", re.I)

def wants_voice(text):
    t = (text or "").lower()
    if t.strip() in ["voice", "awaaz", "bol", "voice me", "voice me bol", "voice note"]:
        return True
    return bool(DIRECT_VOICE.search(t))

def display_name(u):
    n = (u.get("first_name") or u.get("username") or "Dost").strip()
    return n[:20] or "Dost"

DEVANAGARI = re.compile(r"[\u0900-\u097F]")

def hinglishify(text):
    if not DEVANAGARI.search(text):
        return text
    out = quick_ai("Is text ko Hinglish (roman/English letters mein Hindi) mein likho. Matlab aur andaz bilkul wahi, "
                   "sirf converted text do, aur kuch nahi:\n\n" + text,
                   "Tum sirf transliteration karte ho. Devanagari ka ek bhi akshar output mein nahi aana chahiye.")
    return out if out and not DEVANAGARI.search(out) else re.sub(r"[\u0900-\u097F]+", "", text).strip() or "..."

def build_system(chat_id, name, voice_reply):
    text = SYSTEM_PROMPT + f"\nUser ka naam: {name}."
    seen = last_seen.get(chat_id)
    if seen and time.time() - seen > LONG_GAP_HOURS * 3600:
        hours = int((time.time() - seen) / 3600)
        text += (f"\nNOTE: {name} {hours} ghante baad wapas aaya hai. Is baar pehle baap ki tarah daanto "
                 f"'itni der kahan tha?' (mazaak mein), phir uske message ka jawab do.")
    if voice_reply:
        text += VOICE_PROMPT_ADD
    return text

def run_ai(chat_id, name, parts, label, voice_reply, search=False):
    with chat_locks[chat_id]:
        stop = threading.Event()
        action = "record_voice" if voice_reply else "typing"
        threading.Thread(target=chat_action_loop, args=(chat_id, action, stop), daemon=True).start()
        try:
            with state_lock:
                contents = list(histories[chat_id][-MAX_HISTORY:])
            contents.append({"role": "user", "parts": parts})
            system_text = build_system(chat_id, name, voice_reply)
            last_seen[chat_id] = time.time()

            with gemini_gate:
                ok, reply, rate_hit = call_gemini(contents, system_text, search)
            if not ok:
                print("[NAKAAM] asli wajah:", reply)
                stop.set()
                send_text(chat_id, "⏳ Abhi thoda load zyada hai, 1 minute baad dobara bhejo."
                          if rate_hit else "⚠️ Abhi jawab nahi aa paya, dobara bhejo.")
                return

            mood, reply = split_mood(reply) if voice_reply else (None, reply)
            reply = MOOD_RE.sub("", reply)

            with state_lock:
                h = histories[chat_id]
                h.append({"role": "user", "parts": [{"text": label}]})
                h.append({"role": "model", "parts": [{"text": "(voice note bheji)" if DEVANAGARI.search(reply) else reply}]})
                histories[chat_id] = h[-MAX_HISTORY:]

            sent_voice = voice_reply and send_voice_reply(chat_id, reply, mood, deep=DEEP_ALL_VOICES)
            if not sent_voice:
                send_text(chat_id, hinglishify(reply))
                if voice_reply and SHOW_VOICE_ERRORS:
                    send_text(chat_id, "⚠️ Voice note nahi ban payi — wajah: " + (VOICE_STATE["last_error"] or "pata nahi (console dekho)"))
        finally:
            stop.set()

def build_user_parts(msg):
    text = (msg.get("text") or msg.get("caption") or "").strip()

    media = msg.get("voice") or msg.get("audio")
    if media:
        data = download_tg_file(media["file_id"])
        if not data:
            return None
        parts = [{"inline_data": {"mime_type": media.get("mime_type") or "audio/ogg",
                                  "data": base64.b64encode(data).decode()}},
                 {"text": text or "Ye voice message hai. Dhyan se suno aur uska seedha jawab do."}]
        return parts, (text or "[voice message]"), True

    if msg.get("photo"):
        data = download_tg_file(msg["photo"][-1]["file_id"])
        if not data:
            return None
        parts = [{"inline_data": {"mime_type": "image/jpeg", "data": base64.b64encode(data).decode()}},
                 {"text": text or "Is photo ko dekho aur batao isme kya hai (baap wale andaz mein)."}]
        return parts, (text or "[photo]"), False

    if text:
        return [{"text": text}], text, False
    return None

def handle_message(chat_id, user, msg):
    built = build_user_parts(msg)
    if not built:
        send_text(chat_id, "Text, voice note ya photo bhejo beta 😏")
        return
    parts, label, was_voice = built
    text = msg.get("text") or msg.get("caption") or ""
    voice_reply = was_voice or voice_mode[chat_id] or wants_voice(text)
    bump(chat_id, "msgs")
    if was_voice:
        bump(chat_id, "voice")
    run_ai(chat_id, user, parts, label, voice_reply, search=bool(FRESH.search(text)) or bool(re.search(r"\?|^\s*(kya|kaun|kab|kaise|kyun|kyu|kitna|kitne|kahan|what|who|when|how|why|which|explain|samjhao)\b", text, re.I)))

# ============================ Features ============================
FEATURES = {
    "roast": ("😂 Mera Roast Karo", False, "",
              "{name} ne apna roast maanga hai. Uske naam par pun ya mazaak karke 2 line ka halka, funny roast karo. "
              "Baap ki tarah roast karo, dosti wala mazaak mat karo."),
    "shayari": ("🔥 Shayari", True, "Kis topic par shayari chahiye? (jaise dosti, chai, exam, pyaar)",
                "'{arg}' topic par 4 line ki mast shayari likho (Hinglish/Hindi). Thodi funny ya dil-chhoo lene wali. "
                "Is request mein length ka limit nahi, 4 line likho."),
    "joke": ("😆 Chutkula", False, "",
             "Ek bilkul nayi mazedaar Hinglish joke sunao. Topic: {topic}. Joke mein {name} ka naam bhi daalo. "
             "Sirf joke likho."),
    "paheli": ("🧩 Paheli", False, "",
               "Ek mazedaar paheli (riddle) Hinglish mein pucho. Topic: {topic}. Jawab abhi mat batana. "
               "Jab {name} jawab de to check karna, sahi ho to taareef, galat ho to daanto."),
    "love": ("💘 Pyaar Meter", True, "Do naam likho, jaise: Rahul Priya",
             "Love calculator mazaak: naam '{arg}', match {pct}%. Is percentage ke hisaab se 2-3 line ka funny verdict do."),
    "spell": ("✍️ Spelling Jaanch", True, "Koi bhi sentence bhejo, main spelling check karta hu",
              "Is text ki spelling aur grammar check karo: \"{arg}\". Galtiyan baap wale andaz mein batao "
              "aur '✅ Sahi version:' likh kar poora sahi sentence do. Agar sab sahi hai to daant bhari taareef karo. "
              "Is request mein thoda lamba jawab theek hai."),
    "tr": ("🌐 Anuvaad", True, "Kya translate karna hai? (jaise: good morning to Hindi). Language na bataya to Hindi<->English",
           "Translate karo: {arg}. Language na likhi ho to Hindi aur English ke beech translate karo. "
           "Pehle translation do, phir 1 line ka mazaakiya note."),
    "solve": ("🧮 Hal Karo", True, "Math ya koi bhi problem bhejo",
              "Ye problem solve karo, chhote steps mein aur final answer clearly likho: {arg}. "
              "Is request mein steps ke liye jawab thoda lamba ho sakta hai."),
    "motivate": ("💪 Josh Bharo", False, "",
                 "{name} ko 2 line ki dhansu lekin funny motivation do. Baap wale andaz mein."),
    "pickup": ("🎭 Dil Chura Line", False, "",
               "Ek cheesy aur funny Hinglish pickup line sunao jo {name} apne crush ko bol sake. Sirf ek line."),
}

JOKE_TOPICS = ["chai", "exam", "mobile", "shaadi", "cricket", "school", "WiFi", "padosi", "doctor", "bijli bill",
               "gym", "Instagram", "traffic", "monday", "mummy", "teacher", "free fire", "biryani"]
QUIZ_TOPICS = ["general knowledge", "cricket", "Bollywood", "science", "technology", "Indian history", "geography",
               "maths", "food", "space", "animals", "Free Fire gaming", "sports", "computer"]

MENU_ROWS = [
    [("roast", None), ("shayari", None)],
    [("joke", None), ("quiz", "🧠 Sawal-Jawab")],
    [("paheli", None), ("love", None)],
    [("spell", None), ("tr", None)],
    [("solve", None), ("remind", "⏰ Yaad Dilao")],
    [("motivate", None), ("pickup", None)],
    [("dice", "🎲 Pasa"), ("coin", "🪙 Sikka")],
    [("voice", "🎙 Awaaz Mode"), ("me", "🏆 Meri Pehchaan")],
    [("reset", "🧹 Saaf Karo")],
]

def menu_keyboard():
    rows = []
    for row in MENU_ROWS:
        btns = []
        for cmd, label in row:
            text = label or FEATURES[cmd][0]
            btns.append({"text": text, "callback_data": f"c:{cmd}"})
        rows.append(btns)
    return {"inline_keyboard": rows}

def run_feature(chat_id, user, cmd, arg):
    label, needs_input, ask, template = FEATURES[cmd]
    pct = zlib.crc32(" ".join(sorted(arg.lower().split())).encode("utf-8")) % 101 if arg else 0
    prompt = template.format(name=user, arg=arg, pct=pct,
                             topic=random.choice(JOKE_TOPICS))
    bump(chat_id, "features")
    run_ai(chat_id, user, [{"text": prompt}], f"[{label}] {arg}".strip(), voice_mode[chat_id])

def do_quiz(chat_id, user, arg):
    topic = arg or random.choice(QUIZ_TOPICS)
    bump(chat_id, "features")
    stop = threading.Event()
    threading.Thread(target=chat_action_loop, args=(chat_id, "typing", stop), daemon=True).start()
    try:
        prompt = (f"'{topic}' topic par ek mazedaar MCQ quiz sawal banao (Hinglish, medium difficulty). "
                  'Sirf valid JSON do is format mein: {"q":"sawal (max 250 chars)","options":["a","b","c","d"],'
                  '"answer":0,"why":"sahi jawab ki chhoti wajah (max 150 chars)"} '
                  "answer 0 se 3 ke beech ka index ho. Options max 90 chars. Koi aur text nahi.")
        out = quick_ai(prompt, "Tum sirf valid JSON dete ho, aur kuch nahi.")
        data = None
        if out:
            m = re.search(r"\{.*\}", out, re.S)
            if m:
                try:
                    data = json.loads(m.group(0))
                except Exception:
                    data = None
        ok = False
        if data:
            try:
                opts = [str(o)[:95] for o in data["options"]][:4]
                ans = int(data["answer"])
                if len(opts) == 4 and 0 <= ans < 4:
                    r = tg("sendPoll", chat_id=chat_id, question=str(data["q"])[:290], options=opts,
                           type="quiz", correct_option_id=ans, is_anonymous=False,
                           explanation=str(data.get("why", ""))[:190])
                    ok = r.get("ok", False)
            except Exception as e:
                print("Quiz mein dikkat:", e)
        if not ok:
            send_text(chat_id, "Quiz bana nahi paya, ek baar phir dabao 😅")
    finally:
        stop.set()

IST = timezone(timedelta(hours=5, minutes=30))
REM_FILE = os.path.join(os.path.dirname(os.path.abspath(__file__)), "reminders.json")
REMINDERS = []
rem_lock = threading.Lock()

def save_reminders():
    try:
        with open(REM_FILE, "w", encoding="utf-8") as f:
            json.dump(REMINDERS, f)
    except Exception as e:
        print("Reminder save mein dikkat:", e)

def fire_reminder(rem):
    send_text(rem["chat_id"], f"⏰ Oye {rem['user']}! Yaad dilane aaya hu: **{rem['task']}** 😤 Ab jaldi kar!")
    with rem_lock:
        if rem in REMINDERS:
            REMINDERS.remove(rem)
        save_reminders()

def schedule_reminder(rem):
    t = threading.Timer(max(1, rem["ts"] - time.time()), fire_reminder, args=[rem])
    t.daemon = True
    t.start()

def load_reminders():
    try:
        with open(REM_FILE, "r", encoding="utf-8") as f:
            data = json.load(f)
    except Exception:
        data = []
    now = time.time()
    for rem in data:
        if rem.get("ts", 0) < now - 6 * 3600:
            continue
        REMINDERS.append(rem)
        schedule_reminder(rem)
    save_reminders()

def parse_reminder(arg):
    m = re.match(r"^\s*(\d+)\s*(s|sec|secs|m|min|mins|minute|minutes|h|hr|hrs|ghanta|ghante|d|din)?\s+(?:baad\s+)?(.+)$", arg or "", re.I | re.S)
    if m:
        unit = (m.group(2) or "m").lower()
        mult = {"s": 1, "sec": 1, "secs": 1, "m": 60, "min": 60, "mins": 60, "minute": 60, "minutes": 60,
                "h": 3600, "hr": 3600, "hrs": 3600, "ghanta": 3600, "ghante": 3600, "d": 86400, "din": 86400}[unit]
        return time.time() + int(m.group(1)) * mult, m.group(3).strip()
    now_ist = datetime.now(IST).strftime("%Y-%m-%d %H:%M (%A)")
    out = quick_ai(f"Abhi India (IST) ka time: {now_ist}.\nUser ne reminder maanga: \"{arg}\"\n"
                   'Sirf valid JSON do: {"at":"YYYY-MM-DD HH:MM","task":"kya yaad dilana hai (chhota, Hinglish)"}. '
                   'Time IST mein ho. Agar time samajh na aaye to {"at":null,"task":null}. Koi aur text nahi.',
                   "Tum sirf valid JSON dete ho, aur kuch nahi.")
    if out:
        mm = re.search(r"\{.*\}", out, re.S)
        if mm:
            try:
                d = json.loads(mm.group(0))
                if d.get("at") and d.get("task"):
                    dt = datetime.strptime(d["at"], "%Y-%m-%d %H:%M").replace(tzinfo=IST)
                    return dt.timestamp(), str(d["task"]).strip()
            except Exception as e:
                print("Reminder parse mein dikkat:", e)
    return None

def do_remind(chat_id, user, arg):
    res = parse_reminder(arg)
    if not res:
        send_text(chat_id, "Samajh nahi aaya beta 😅 Aise bata: **10 min baad chai peena** ya **kal subah 7 baje padhai**")
        return
    ts, task = res
    secs = ts - time.time()
    if secs < 1 or secs > 30 * 86400:
        send_text(chat_id, "Time sahi nahi hai beta, abhi se 30 din ke andar ka time bata 😅")
        return
    bump(chat_id, "features")
    rem = {"chat_id": chat_id, "user": user, "ts": ts, "task": task}
    with rem_lock:
        REMINDERS.append(rem)
        save_reminders()
    schedule_reminder(rem)
    when = datetime.fromtimestamp(ts, IST).strftime("%d %b, %I:%M %p")
    send_text(chat_id, f"⏰ Done {user}! **{when}** par yaad dilaunga: **{task}**\n(Bot restart ho tab bhi reminder nahi jayega)")

def toggle_voice(chat_id):
    voice_mode[chat_id] = not voice_mode[chat_id]
    send_text(chat_id, "🎙 **Awaaz mode CHALU** — ab jawab voice note mein aayenge." if voice_mode[chat_id]
              else "⌨️ **Awaaz mode BAND** — ab jawab likhe hue aayenge.")

def do_reset(chat_id):
    with state_lock:
        histories.pop(chat_id, None)
    pending.pop(chat_id, None)
    send_text(chat_id, "🧹 Sab bhula diya! Ab nayi baat shuru karo beta 😎")

# ============================ DP Fetch ============================
def get_user_dp(user_id):
    res = tg("getUserProfilePhotos", user_id=user_id, limit=1)
    if not res.get("ok") or not res.get("result", {}).get("photos"):
        return None
    photo_sizes = res["result"]["photos"][0]
    file_id = photo_sizes[-1]["file_id"]
    return download_tg_file(file_id)

# ============================ /start welcome ============================
WELCOME_PROMPT = (
    "Naye user ka naam '{name}' hai. "
    "Ek hi hissa likho (Hinglish mein). Sabse pehle seedha user ka naam likho, phir tum us naam ko SMARTLY ANALYZE karo. "
    "Tumhe duniya ka har naam, character, anime, film, star, cricketer, meme sab pata hai. "
    "Agar naam kisi famous anime character ka hai (jaise Obito, Itachi, Naruto, Sasuke, Goku, Luffy, Levi, Gojo, Sukuna, Zoro, Light Yagami, Kakashi), "
    "to baap wale tone mein bolo jaise: 'arey bhai, tu <us anime> ka fan hai kya? Naam to theek hai par kaam bhi waisa karna'. "
    "Agar naam kisi Bollywood/Hollywood star, cricketer, singer, ya famous personality ka hai, to usko naam lekar halka taunt karo. "
    "Agar normal accha naam hai (jaise Rahul, Arjun, Priya), to daant bhari taareef karo (jaise 'naam to badhiya hai, par is naam ka bhaar utha bhi payega?'). "
    "Agar naam ajeeb ya funny hai, to BAAP ki tarah daanto (jaise 'ye kaunsa naam hai? Tera baap (main) is naam pe kya muh dikhau?'). "
    "Agar user ki profile picture (DP) saath mein aayi hai, to usko bhi ZOR SE dekho aur DP ke hisaab se taunt maaro. "
    "Agar DP mein anime character hai to 'sach mein anime ka 14 hai', agar awkward selfie hai to 'shakal dekh ke lagta hai aalsi hai', agar kuch weird hai to 'ye kya DP laga rakhi hai' jaisa roast karo. "
    "Max 2-3 line likhna, emoji 2-3. 'Welcome' ya 'swagat' BILKUL mat likhna, wo banner mein ho chuka hai. "
    "Naam ya DP par jaati, dharm, ya shakal ka mazaak bilkul nahi. "
    "Sirf ye ek hissa likho, koi ### aur koi voice ka hissa nahi."
)

WELCOME_SYSTEM = ("Tum ek smart, dabang aur strict BAAP ho (dost nahi). Tum user ko apna beta maante ho. "
                  "Tum naam aur profile picture (DP) ko pehchan kar daant bhari taareef karte ho aur weird cheezon pe daant ke roast karte ho. "
                  "Apna naam kabhi khud se mat batao, sirf tab jab koi puche. "
                  "Tum BILKUL AI/bot/program nahi ho — tum ek ASLI INSAAN ho, ek zinda baap. "
                  "AI, bot, program, assistant, model jaise shabd apne liye KABHI mat use karo.")

def welcome(chat_id, user, user_id):
    pending.pop(chat_id, None)
    mid = tg("sendMessage", chat_id=chat_id, text="⚡").get("result", {}).get("message_id")
    frames = ["⚡ " + stylize("TAIYAAR HO RAHA HU", "sans") + " ⚡"]
    for f in frames:
        time.sleep(0.7)
        if mid:
            tg("editMessageText", chat_id=chat_id, message_id=mid, text=f)

    dp_bytes = get_user_dp(user_id)
    banner = welcome_banner(user)
    
    # Banner aur DP bhejne ka naya logic
    if dp_bytes:
        if mid:
            tg("deleteMessage", chat_id=chat_id, message_id=mid)
        try:
            r = requests.post(f"{TG_API}/sendPhoto", data={"chat_id": str(chat_id), "caption": banner}, 
                              files={"photo": ("dp.jpg", dp_bytes, "image/jpeg")}, timeout=60)
            if not r.json().get("ok"):
                send_text(chat_id, banner)
        except Exception:
            send_text(chat_id, banner)
    else:
        if mid:
            tg("editMessageText", chat_id=chat_id, message_id=mid, text=banner)
        else:
            send_text(chat_id, banner)

    stop = threading.Event()
    threading.Thread(target=chat_action_loop, args=(chat_id, "typing", stop), daemon=True).start()
    try:
        prompt_text = WELCOME_PROMPT.format(name=user)
        parts = []
        if dp_bytes:
            parts.append({"inline_data": {"mime_type": "image/jpeg", "data": base64.b64encode(dp_bytes).decode()}})
        parts.append({"text": prompt_text})
        
        raw = quick_ai(parts, WELCOME_SYSTEM, search=False)
    finally:
        stop.set()

    text_line = (raw or "").strip()
    if not text_line:
        text_line = (f"{user} — naam to badhiya hai, par dimaag kahan hai? 😂\n"
                     f"Chal ab bata, kya haal hai?")
    send_text(chat_id, text_line)

# ============================ Commands ============================
def handle_command(chat_id, user, user_id, cmd, arg):
    if cmd in ("start",):
        welcome(chat_id, user, user_id)
        return
    if cmd in ("menu", "help"):
        send_text(chat_id, "🎮 **Khel ka menu** — jo pasand aaye dabao 👇", markup=menu_keyboard())
        return
    if cmd == "voice":
        toggle_voice(chat_id)
        return
    if cmd == "reset":
        do_reset(chat_id)
        return
    if cmd == "voicetest":
        ok = send_voice_reply(chat_id, "सुन बे, आवाज़ टेस्ट हो रहा है। अगर ये सुन रहा है, तो सब सही चल रहा है।", "calm")
        if not ok:
            send_text(chat_id, "⚠️ Test fail — wajah: " + (VOICE_STATE["last_error"] or "pata nahi (console dekho)"))
        return
    if cmd in ("me", "profile"):
        send_text(chat_id, profile_text(chat_id, user))
        return
    if cmd == "dice":
        bump(chat_id, "features")
        tg("sendDice", chat_id=chat_id, emoji=random.choice(["🎲", "🎯", "🏀", "⚽", "🎳", "🎰"]))
        return
    if cmd == "coin":
        bump(chat_id, "features")
        side = random.choice(["Heads 😎", "Tails 🤡"])
        send_text(chat_id, f"🪙 Sikka ghoom raha hai... \n**{side}**")
        return
    if cmd == "quiz":
        do_quiz(chat_id, user, arg)
        return
    if cmd in ("remind", "reminder"):
        if arg:
            do_remind(chat_id, user, arg)
        else:
            pending[chat_id] = "remind"
            send_text(chat_id, "Bata beta, kab aur kya yaad dilana hai? 😤\nJaise: **10 min baad chai peena** ya **kal subah 7 baje padhai**")
        return
    if cmd in FEATURES:
        label, needs_input, ask, _ = FEATURES[cmd]
        if needs_input and not arg:
            pending[chat_id] = cmd
            send_text(chat_id, f"{label}\n{ask}")
            return
        pending.pop(chat_id, None)
        run_feature(chat_id, user, cmd, arg)
        return
    send_text(chat_id, "Ye command mujhe samajh nahi aaya 😅 /menu dabao.")

def handle_callback(cq):
    tg("answerCallbackQuery", callback_query_id=cq["id"])
    msg = cq.get("message") or {}
    chat_id = msg.get("chat", {}).get("id")
    data = cq.get("data", "")
    if chat_id and data.startswith("c:"):
        handle_command(chat_id, display_name(cq.get("from") or {}), cq.get("from", {}).get("id"), data[2:], "")

# ============================ Updates ============================
def addressed(msg, text):
    if BOT["username"] and f"@{BOT['username'].lower()}" in text.lower():
        return True
    rep = msg.get("reply_to_message") or {}
    return bool(rep.get("from", {}).get("id") == BOT["id"])

def process_update(update):
    cq = update.get("callback_query")
    if cq:
        pool.submit(handle_callback, cq)
        return

    msg = update.get("message")
    if not msg or "chat" not in msg:
        return
    chat = msg["chat"]
    chat_id = chat["id"]
    user_data = msg.get("from") or {}
    user_id = user_data.get("id", 0)
    user = display_name(user_data)
    
    if chat.get("type") == "private":
        remember(chat_id, user)
    text = (msg.get("text") or "").strip()
    is_group = chat.get("type") in ("group", "supergroup")

    if text.startswith("/"):
        parts = text.split(None, 1)
        cmd = parts[0][1:].split("@")[0].lower()
        arg = parts[1].strip() if len(parts) > 1 else ""
        pool.submit(handle_command, chat_id, user, user_id, cmd, arg)
        return

    if is_group and not addressed(msg, text + " " + (msg.get("caption") or "")):
        return
    if BOT["username"]:
        mention = re.compile(r"@" + re.escape(BOT["username"]), re.I)
        if msg.get("text"):
            msg = dict(msg, text=mention.sub("", msg["text"]).strip())
            text = msg["text"]
        if msg.get("caption"):
            msg = dict(msg, caption=mention.sub("", msg["caption"]).strip())

    want = pending.get(chat_id)
    if want and text:
        pending.pop(chat_id, None)
        pool.submit(handle_command, chat_id, user, user_id, want, text)
        return
    pending.pop(chat_id, None)
    pool.submit(handle_message, chat_id, user, msg)

def self_test():
    ok, out, rate_hit = call_gemini([{"role": "user", "parts": [{"text": "Sirf ek shabd mein bolo: theek"}]}],
                                    "Sirf ek shabd mein jawab do.")
    if ok:
        print(f"  ✅ Gemini        : chal raha hai  (model: {WORKING['combo'][0] if WORKING['combo'] else '?'})")
        return
    print("  ❌ Gemini        : nahi chal raha")
    print("     Asli wajah    :", out)

def voice_selftest():
    mp3 = edge_tts_mp3("Test awaaz.")
    if mp3:
        print("  ✅ Edge-TTS Voice: ready (hi-IN-MadhurNeural, natural Hindi male)")
        return True
    print("  ❌ Edge-TTS Voice: NAHI chal rahi")
    print("     Wajah         :", VOICE_STATE["last_error"])
    print("     Fix           : pip install edge-tts   &&   pkg install ffmpeg -y")
    return False

def main():
    print("╔" + "═" * 46 + "╗")
    print("║  ⚡  KHATARNAK MAZAAKIYA BOT  —  PREMIUM  ⚡  ║")
    print("╚" + "═" * 46 + "╝")
    print("  Version :", BOT_VERSION)

    me = tg("getMe")
    if not me.get("ok"):
        print("  ❌ Telegram token galat hai ya internet nahi hai:", me)
        return
    BOT["username"] = me["result"].get("username", "")
    BOT["id"] = me["result"].get("id", 0)
    print(f"  ✅ Telegram      : jud gaya  (@{BOT['username']})")
    print("  ✅ ffmpeg        : mil gaya" if HAS_FFMPEG else "  ⚠️ ffmpeg        : nahi mila -> 'pkg install ffmpeg -y' chalao")
    print("  ✅ Voice         : edge-tts (hi-IN-MadhurNeural) + ffmpeg realistic filter")
    load_stats()
    load_reminders()
    self_test()
    voice_selftest()

    tg("deleteWebhook")
    tg("setMyCommands", commands=[
        {"command": "remind", "description": "⏰ Yaad dilane wala"}
    ])
    print("  🚀 Bot chalu hai... band karne ke liye CTRL+C dabao\n")

    offset = None
    while True:
        try:
            params = {"timeout": 30, "allowed_updates": ["message", "callback_query"]}
            if offset:
                params["offset"] = offset
            r = HTTP.post(f"{TG_API}/getUpdates", json=params, timeout=45)
            data = r.json()
            if not data.get("ok"):
                print("Telegram se update nahi aaya:", data)
                time.sleep(5)
                continue
            for upd in data.get("result", []):
                offset = upd["update_id"] + 1
                try:
                    process_update(upd)
                except Exception as e:
                    print("Update mein dikkat:", e)
        except KeyboardInterrupt:
            print("\n  🛑 Bot band ho gaya.")
            break
        except Exception as e:
            print("Loop mein dikkat:", e)
            time.sleep(3)

if __name__ == "__main__":
    main()
