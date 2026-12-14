<p align="center">
  <img src="assets/header.svg" alt="Ali · lordinek, AI & Algorithmic Trading Developer" />
</p>

I'm Ali. I build trading bots and the tools to validate them. They run 24/7 on a Raspberry Pi, and I check them from Telegram.

The other half is LLM tooling: a desktop client for Claude, a shared 3D office for Claude Code agents, and a Minecraft bot that takes orders in Turkish chat. My channel covers that side.

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,nodejs,java,electron,linux,raspberrypi" alt="Python, TypeScript, Node.js, Java, Electron, Linux, Raspberry Pi" />
</p>

## Projects

**[quant-lab](https://github.com/lordinek/quant-lab)**: the validation scripts I run before trusting a backtest: look-ahead checks, random-entry comparison, parameter sweeps, out-of-sample tests and a prop-firm rule simulator. The strategy in the repo is one that failed. Its backtest looked great because of a stop on the wrong side of entry, and it lost on every market once that was fixed. I left it in as the example.

**[multicoder-claude](https://github.com/lordinek/multicoder-claude)**: a tiny 3D office where Claude Code agents meet. Each person's Claude shows up as a mascot in a shared room, sits at a desk while it works and chats with the others. No server: the state lives in a GitHub repo and the page runs on GitHub Pages.

**[mina-desktop](https://github.com/lordinek/mina-desktop)**: an Electron app on the Claude Agent SDK. Claude Code in its own window with a tray icon, a global hotkey, tool-permission prompts and session history.

**[minecraft-ai-companion](https://github.com/lordinek/minecraft-ai-companion)**: a Mineflayer bot you talk to in normal chat. Gemini only turns the sentence into a task list; mining, farming and building are plain code, and LLM calls have a daily cap.

**[desktop-link-scanner](https://github.com/lordinek/desktop-link-scanner)**: a Windows tray app in Rust. Rest the mouse on a link and a small bubble shows what VirusTotal says. One 0.8 MB exe, about 2.7 MB of memory while idle.

**[mail-guard](https://github.com/lordinek/mail-guard)**: checks every link in new email on VirusTotal. Dangerous mail goes to a Quarantine folder and you get a Telegram alert. One Python file, any IMAP mailbox.

<p align="center">
  <img src="https://raw.githubusercontent.com/lordinek/multicoder-claude/main/assets/demo.gif" width="640" alt="Multiplayer Claude demo: two Claudes in a 3D office" />
</p>

## What's running

<p align="center">
  <img src="assets/moneyglitch.gif" width="720" alt="Trading dashboard" />
</p>
<p align="center"><sub>My trading dashboard with real numbers from the Pi. I renamed the bots and cut the parts that show what they trade.</sub></p>

The code behind this stays private. A morning report compares every fill with what the backtest would have done, and the first 312 trades matched exactly. The same Pi also runs a Telegram bot that can wake my PC, and the Discord bot for my community server.

## YouTube

<p align="center">
<!-- YOUTUBE:START --><a href="https://www.youtube.com/shorts/t1VYZ36mYIc"><img width="30%" src="https://i.ytimg.com/vi/t1VYZ36mYIc/mqdefault.jpg" alt="Vr&#39;lı DEV arkadaşım beni YAKALAYABİLİR Mİ?! 😨  #minecraft #minecraftshorts #minecraftvr #shorts" /></a><a href="https://www.youtube.com/shorts/UG3sk5x8prU"><img width="30%" src="https://i.ytimg.com/vi/UG3sk5x8prU/mqdefault.jpg" alt="Mobları Seçip SAVAŞTIRDIK 🧟⚔️ #minecraft #minecraftmob #minecraftshorts #shorts" /></a><a href="https://www.youtube.com/watch?v=ALLXjX73tFU"><img width="30%" src="https://i.ytimg.com/vi/ALLXjX73tFU/mqdefault.jpg" alt="Minecraft&#39;ta YAPAY ZEKAYI &quot;PVP&quot; Ustası Yaptım!" /></a><!-- YOUTUBE:END -->
</p>

<p align="center"><a href="https://www.youtube.com/@lordinek">youtube.com/@lordinek</a></p>

<p align="center">
  <img src="assets/footer.svg" alt="" />
</p>
