# Telegram Improvements — Δώσε αυτό στον Cowork Agent

## ΑΛΛΑΓΕΣ ΣΤΑ TELEGRAM ΜΗΝΥΜΑΤΑ:

### 1. Ώρα στα generated charts
Όταν τρέχεις chart_generator.py, τα charts ΗΔII δείχνουν ώρα στον τίτλο (π.χ. "EURUSD -- Daily | 1.1535 | 2026-03-26 00:00"). Αλλά η ώρα δεν είναι πάντα σωστή γιατί είναι UTC. Στο Telegram μήνυμα ΠΑΝΤΑ γράφε τώρα EET ξεκάθαρα:
```
🕐 Chart data: [ΩΡΑ UTC] = [ΩΡΑ EET]
```

### 2. Charts ΜΟΝΟ όταν υπάρχει πιθανότητα trade
ΜΗΝ στέλνεις charts για COLD assets. Στείλε charts ΜΟΝΟ:
- Αν ένα asset είναι 🟢 HOT ή 🟡 WARM
- Αν μόλις ανοίξαμε ή κλείσαμε trade
- Αν ο χρήστης ζητήσει συγκεκριμένο asset

Για COLD assets αρκεί κείμενο μόνο.

### 3. News links πρέπει να είναι CLICKABLE
Χρησιμοποίησε HTML <a> tags:
```
📎 <a href="https://www.reuters.com/...">Reuters: Headline</a>
```
ΟΧΙ απλά "[Reuters, 26/3]" — ο χρήστης πρέπει να πατήσει και να διαβάσει.

### 4. FOCUS section για κάθε WARM/WATCH asset
Η ενότητα "ΧΡΥΣΟΣ FOCUS" που κάνεις είναι τέλεια. Κάνε το ίδιο για ΚΑΘΕ WARM/WATCH asset:
```
🎯 [ASSET] FOCUS:
[3-4 γραμμές αναλυτικό σκεπτικό — τι γίνεται, τι περιμένουμε, τι κίνδυνοι]
```

### 5. Σύγκριση με προηγούμενη ανάλυση
Σε κάθε asset γράψε:
```
├ Από #[N-1]: $[ΤΙΜΗ_ΠΡΙΝ] → $[ΤΙΜΗ_ΤΩΡΑ] ([+/-$XX], [+/-%])
```
Αυτό βοηθάει τον χρήστη να δει αν η αγορά κινείται προς ή μακριά από trigger.

### 6. Τιμές XAUUSD σωστά
Πάντα γράφε $4,398 (με 4 μπροστά), ΟΧΙ .398 ή 398.

### 7. Oversold Bounce Exception (ΝΕΟ ΚΑΝΟΝΑΣ)
Αν ένα asset έχει:
- Daily RSI < 25 (extreme oversold)
- Sweep of lows + BOS up στο 5min
- Ακόμα κι αν Daily bias είναι BEAR

Τότε ΜΠΟΡΕΙΣ να πάρεις COUNTER-TREND LONG αλλά:
- Μειωμένο risk (1% αντί 1.5%)
- Γρήγορο TP1 (1x risk αντί 1.5x)
- Σημείωσε στο Telegram: "⚠️ COUNTER-TREND bounce — μειωμένο risk"

### 8. TEMPLATE ΜΗΝΥΜΑΤΟΣ (βελτιωμένο)

ΜΗΝΥΜΑ 1:
```
📊 <b>TRADING ANALYST — Ανάλυση #[N]</b>
📋 Scanner: [ημ/νία τελευταίου scan]
🕐 [ΩΡΑ EST] | [ΩΡΑ EET] | [SESSION]
💼 Portfolio: [BALANCE] EUR | Open: [X]/3 | P&L: [X] EUR
━━━━━━━━━━━━━━━━━━━━━━

🟡 <b>EURUSD | 1.1535 | ΠΑΡΑΚΟΛΟΥΘΩ (WARM)</b>
┌ Bias: D: BULL 📈 | 4H: BEAR 📉 (CONFLICT)
├ RSI(14): D:43 | 4H:41 | 5m:46
├ Asia Range: H=1.1573 — L=1.1557
├ ADR: 60% ✅ (ΜΟΝΟ tradeable σήμερα)
├ Από #14: 1.1550 → 1.1535 (−15 pips, πέφτει)
├ Sweep Asia Low + breakdown — χρειάζεται reversal
└ 🎯 Trigger: Sweep Asia HIGH 1.1573 + BOS down → SHORT

🎯 <b>EURUSD FOCUS:</b>
Bias D+4H aligned SHORT. ADR μόνο 60% = room.
Ψάχνουμε sweep πάνω από 1.1573 + wick rejection.
Αν η τιμή κλείσει πάνω 1.1580 = bias shift, abort.
📎 <a href="https://...">Reuters: ECB warns...</a>

🔴 <b>XAUUSD | $4,398 | ΔΕΝ ΑΝΟΙΓΩ (COLD)</b>
├ ADR: 430% 🟥 EXTREME | Από #14: $4,420→$4,398 (−$22)
└ 🎯 Αναμονή νέου Asia range αύριο

[...υπόλοιπα assets σύντομα...]
```

ΜΗΝΥΜΑ 2 (Ειδήσεις):
```
📰 <b>ΕΙΔΗΣΕΙΣ</b>
━━━━━━━━━━━━━━━━━━━━━━

🔸 <b>Ιράν:</b> [σύνοψη]
📎 <a href="URL">Reuters: Headline</a> ⏰ [ώρα]

🔸 <b>ECB:</b> [σύνοψη]
📎 <a href="URL">ECB: Headline</a> ⏰ [ώρα]

📋 <b>ΣΥΝΟΨΗ:</b>
[2 γραμμές]

📅 Αύριο watchlist: [assets]
⏰ Επόμενη ανάλυση: 20 λεπτά
```
