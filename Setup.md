# 🚀 Setup

Getting a seat at the tables only takes a minute.

---

## 📋 Requirements

- [.NET 7 SDK](https://dotnet.microsoft.com/download/dotnet/7.0)

---

## ▶️ How to Run

1. Clone the repo:
   ```bash
   git clone https://github.com/Franxtux/Lucky7.git
   ```
2. Go into the project folder:
   ```bash
   cd Lucky7
   ```
3. Run it:
   ```bash
   dotnet run
   ```

You can also open the project in **Rider** or **Visual Studio** and press **Run**.

On your first run you start with **100 credits**. Your progress is saved automatically from then on (see [Saving & Bankroll](Saving-and-Bankroll)).

---

## 🔧 Troubleshooting

**No sound?**
Sound uses `Console.Beep`. If there's no audio device available, the game quietly skips the sound and keeps running.

**The game looks plain, with no animation?**
If input or output is redirected or piped (for example, into another program), the game switches to a simpler text-only mode automatically, without the cursor animation. Run it straight in a terminal for the full experience.

**Lost your progress?**
Your save is `stats.json`, which sits **next to the executable**. If you run the game from a different build folder, it'll look for `stats.json` there instead.

---

[← Back to Home](Home) · Next: [Gameplay →](Gameplay)
