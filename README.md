<p align="center"><img src="https://zenemygames.pages.dev/icon.png" width="88" alt="Vault Kings crown"></p>
<h1 align="center">Vault Kings</h1>
<p align="center"><b>2–5 players · One device · Offline Android play</b><br>By Zenemy Games</p>
<p align="center"><a href="https://zenemygames.pages.dev/play.html">Play in your browser</a> · <a href="https://zenemygames.pages.dev/#android">Get the Android app</a> · <a href="https://zenemygames.pages.dev/#rules">Learn the rules</a></p>

## Passing one phone around the table

Each player gets two moves per turn. Build a district, bank a card, collect rent or bid in a sealed auction. When the turn ends, the game hides the hand before the next player takes the phone. Reach 14 prestige first or lead at the end of round 14.

<p align="center">
<img width="30%" alt="A player's private hand" src="https://zenemygames.pages.dev/01-hand.png">
<img width="30%" alt="Sites available in the market" src="https://zenemygames.pages.dev/02-market.png">
<img width="30%" alt="Guide to the action cards" src="https://zenemygames.pages.dev/03-actions.png">
</p>

## Engineering the release

The same JavaScript game runs in a browser and in an Android WebView. The APK bundles the game, artwork and fonts so a match can finish without connectivity. Browser and Android saves stay separate.

```mermaid
flowchart LR
  A[Pull request] --> B[Game simulations]
  A --> C[Mobile browser tests]
  A --> D[Security checks]
  A --> E[Android build]
  B & C & D & E --> F{Release review}
  F -->|Approved| G[Sign and verify APK]
  G --> H[Cloudflare Pages]
```

| Engineering question | How the project checks it |
| --- | --- |
| Can a match finish? | Simulate 1,000 games and exercise the 2–5 player flows in a mobile browser. |
| Will a private hand stay hidden? | Exercise handoff, sealed bids, pause and resume. |
| Do cards fit small screens? | Check all 43 cards at four viewport widths. |
| Is the update signed by the same publisher? | Verify the APK signature against the published certificate before distribution. |
| What changes need attention? | Check commits for secrets and scan dependencies, JavaScript, Python and Android configuration. |

## Distribution

The [official website](https://zenemygames.pages.dev/) hosts the Android download and [SHA-256 checksum](https://zenemygames.pages.dev/SHA256.txt). This public portfolio contains documentation. The implementation and release workflows are maintained privately.

[Support Zenemy Games](https://buymeacoffee.com/zenemygames)

© 2026 Zenemy. All rights reserved. Third-party materials retain their respective licences.
