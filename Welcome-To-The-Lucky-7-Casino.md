# 🎰 Welcome to the Lucky 7 Casino Wiki

Lucky 7 Casino is a terminal-based casino game written in VB.NET (.NET 7). Walk the casino floor, pick a machine, and chase the jackpot.

This wiki covers how to play, what each result pays, and how your stats and bankroll are saved.

---

## 🚀 Getting Started

**You need:** the [.NET 7 SDK](https://dotnet.microsoft.com/download/dotnet/7.0)

```bash
git clone https://github.com/Franxtux/Lucky7.git
cd Lucky7
dotnet run
```

You can also open the project in **Rider** or **Visual Studio** and press **Run**.

---

## 🗺️ The Casino Floor

You're the `@`. The floor is drawn in ASCII from above.

| Symbol | What it is |
|---|---|
| `@` | You |
| `S` | A slot machine (walk into it to play) |
| `D` | The door: walk out to cash out and end your session |

There are four machines on the floor:

- **Golden Sevens**
- **Lucky Strike**
- **Wild Reels**
- **Jackpot Alley**

### Floor Controls

| Key | Action |
|---|---|
| `W` `A` `S` `D` / Arrow keys | Move |
| Walk into `S` | Play that machine |
| Walk into `D` | Cash out and leave |
| `Q` | Cash out and leave (works anytime) |

---

## 🎰 Playing a Machine

Place your bet and pull the lever. The three reels stop **one at a time**, with ticks that rise in pitch and a *thunk* as each reel locks.

### Machine Menu

| Key | Action |
|---|---|
| `SPACE` / `ENTER` | Spin |
| `A` | Autoplay |
| `G` | Gamble your last win |
| `L` | Leave the machine |

---

## 💰 Payouts

Results are checked **in this order**, so only the first one that matches pays out:

| # | Result | What happens | Pays |
|---|---|---|---|
| 1 | `7` `7` `7` | **JACKPOT!** Fireworks, a rainbow banner and a fanfare | **50× bet** |
| 2 | Three of any other digit | *"You got very lucky!"* | **10× bet** |
| 3 | At least one `7` | *"You drew a lucky 7!"* | **2× bet** |
| 4 | Anything else | You lose your bet | 0 |

---

## 🤖 Autoplay

Press `A` at a machine, then choose:

- **Your bet** for each spin
- **How many spins** (up to 50)

Autoplay **stops early** if you hit a jackpot or your balance gets low.

---

## 🪙 Gamble (Double or Nothing)

Just won? Press `G` to put that win on a coin flip.

- **Win:** your winnings double
- **Lose:** that win is gone

Keep winning and you can keep gambling. Know when to walk away.

---

## 🔥 Win Streaks

Win spins in a row and the game calls it out:

> *Win streak: 3 in a row!*

Your **best streak** is saved.

---

## 💾 Stats & Bankroll

Everything is saved to `stats.json`, **in the same folder as the executable**, so your progress carries over between sessions.

**What's tracked:**

- Total spins
- Jackpots
- Lucky 7s
- Triple matches
- Losses
- Dry spell streak
- Best win
- Best win streak
- Current credit balance

**Bankroll:** you start with **100 credits**. If you go broke, you can reset your bankroll and start fresh.

---

## 🔧 Troubleshooting

**No sound?**
Sound uses `Console.Beep`. If there's no audio device available, the game skips the sound and keeps running.

**The game looks plain or text-only?**
If input or output is redirected or piped (for example, piping it into another program), the game switches to a simpler text-only mode automatically. Run it straight in a terminal for the full experience.

---

*May the sevens line up for you.* 🍀