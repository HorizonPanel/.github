<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HorizonPanel/Horizon/main/docs/brand/horizon-on-dark.png">
    <img src="https://raw.githubusercontent.com/HorizonPanel/Horizon/main/docs/brand/horizon-on-light.png" alt="Horizon" width="300">
  </picture>
</p>

<p align="center"><strong>Bring your apps to the Windows 11 desktop bar.</strong></p>
<p align="center">
  <a href="https://github.com/HorizonPanel/Horizon">Explore Horizon</a> &nbsp;·&nbsp;
  <a href="https://github.com/HorizonPanel/Horizon#try-horizon">Try it on Windows</a> &nbsp;·&nbsp;
  <a href="https://github.com/HorizonPanel/Horizon#build-a-widget">Build a widget</a>
</p>

[Horizon](https://github.com/HorizonPanel/Horizon) is a Rust fork of [Smooth](https://github.com/fursonek/smooth). We kept the floating bar and expanding home panel, then added **interactive widgets from local apps**. Your program can show live data, take input and respond to clicks while running in its own process.

<p align="center">
  <img src="https://raw.githubusercontent.com/HorizonPanel/Horizon/main/docs/images/horizon-calendar.png" width="35%" alt="Editing a Google Calendar event">
  <img src="https://raw.githubusercontent.com/HorizonPanel/Horizon/main/docs/images/horizon-chat.png" width="30%" alt="Continuing a Codex conversation">
  <img src="https://raw.githubusercontent.com/HorizonPanel/Horizon/main/docs/images/horizon-network.png" width="27%" alt="Testing FlClashX servers">
</p>

### What changes in daily use?

Move a **Google Calendar** meeting without opening a browser. Ask a follow-up in an existing **Codex** thread. Check **FlClashX** latency and switch servers from the network widget. Each connection is optional.

[See how Horizon differs from Smooth →](https://github.com/HorizonPanel/Horizon#how-horizon-differs-from-smooth)

### Put your own tool on the bar

Start with a counter. Click **+1** in Horizon and watch a separate process update the number, progress bar and chart. The same API can power a build monitor, a focus timer or a local service dashboard.

| Start here | What you can learn |
| --- | --- |
| [Python example](https://github.com/HorizonPanel/Horizon/blob/main/examples/widgets/python/counter.py) | Exchange JSON over a Windows named pipe using only the standard library. |
| [Rust example](https://github.com/HorizonPanel/Horizon/blob/main/crates/widgets/examples/counter.rs) | Register a widget, handle button clicks and send updates with the Rust client. |
| [Widgets API](https://github.com/HorizonPanel/Horizon/tree/main/crates/widgets) | Inspect the protocol, client and host together. |

The public repository includes the desktop panel and the Widgets API. You can try both without installing any external extensions.
