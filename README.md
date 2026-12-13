# Kdam Keyboard's Scoop bucket

[Scoop](https://scoop.sh) bucket for **Kdam Keyboard for Windows**, a Khmer keyboard: Khmer with word completion and
next-word prediction, and romanized Khmer, where you type `knhom` and pick ខ្ញុំ. Everything it learns stays on your
PC: no network, no logging ([privacy policy](https://12rithy.github.io/kdam-privacy/)).

    scoop bucket add kdam https://github.com/12rithy/scoop-kdam
    scoop install kdam/kdam

New versions come with `scoop update kdam`: Kdam itself never connects to check.

The manifest installs the setup from Kdam's [releases](https://github.com/12rithy/kdam-windows/releases), after checking
its SHA-256. Kdam is installed for the whole PC, not in Scoop's folder: its keyboards must be where every app, sandboxed
ones too, can load them. So Windows asks for an administrator when it's installed, updated or uninstalled, and it's
listed in Settings > Apps too. Windows 10 (1809) or 11 on an x64 PC.

`scoop uninstall kdam` doesn't delete what Kdam learned from your typing: to delete it, use Clear learned words in
Kdam's settings first, or uninstall Kdam from Settings > Apps, which asks.

The installer isn't signed yet; it will be, by Soramitsu Khmer CO., LTD., once its certificate is set up. More about
Kdam for Windows: https://12rithy.github.io/windows.html
