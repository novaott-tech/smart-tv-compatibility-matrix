# Matrice de compatibilité Smart TV & lecteurs multimédias (2026)

Référence ouverte recensant les systèmes d'exploitation des téléviseurs connectés et boîtiers TV (**Samsung Tizen / Orsay**, **LG webOS / NetCast**, **Android TV / Google TV**, **Fire OS**, **Vega OS**, **Hisense VIDAA**, **Apple TV**, **Freebox**) et les lecteurs multimédias compatibles (installation officielle et licences éditeurs).

> **Version interactive en ligne (sélection par marque de TV) :** [Vérificateur de compatibilité Smart TV — NovaOTT](https://novaott.tech/iptv-compatible/)

---

## Avis technique & conformité

Ce dépôt documente uniquement la **compatibilité matérielle et logicielle des lecteurs multimédias** (applications officielles des stores ou méthodes documentées par leurs éditeurs). Il ne contient aucune liste de chaînes, aucun flux, aucun lien M3U et ne recommande aucun fournisseur de contenu. Chaque utilisateur est responsable de la légalité de ses propres flux (voir les ressources officielles [Arcom](https://www.arcom.fr/)).

---

## Synthèse par système TV / boîtier

| Système / Appareil | Magasin principal | Lecteurs compatibles (vérifiés) | Remarques importantes |
|---|---|---|---|
| **Samsung (2015+ — Tizen)** | Smart Hub (Apps) | HotPlayer, SmartOne IPTV · *Avec réserve :* IBO Player, Smarters Pro (USB), SS IPTV (2015–2019 USB) | Pas de TiviMate / Televizo (Android uniquement). IBO Player retiré du Smart Hub sur de nombreux modèles fin 2026. |
| **Samsung (avant 2015 — Orsay)** | Clé USB / mode développeur | SmartOne IPTV (2012–2015), SS IPTV (archive `orsay` 2012–2015) | Un boîtier HDMI Android TV ou Fire OS offre une compatibilité bien plus large. |
| **LG (webOS & NetCast)** | LG Content Store / LG Apps | IBO Player, SmartOne IPTV (webOS 1.0 → 25), HotPlayer, SS IPTV (M3U uniquement, 2012 → 2025) | Smarters Pro LG annoncé *Coming soon* par l'éditeur. Pas de TiviMate. |
| **Android TV / Google TV** | Google Play (+ Downloader) | TiviMate, Smarters Pro, SmartOne IPTV, IBO Player, Televizo, HotPlayer, VLC | Plus large compatibilité. Codes Downloader officiels : TiviMate `272483`, Televizo `474318`, HotPlayer `395800`, IBO Player `1171959`. |
| **Fire TV (Fire OS)** | Amazon Appstore (+ Downloader) | IBO Player, SmartOne IPTV (Fire OS 5+), TiviMate, HotPlayer, Televizo · *Avec réserve :* Smarters Pro | Concerne Fire TV Stick 4K / 4K Max (2023), modèles antérieurs et Fire TV Cube. |
| **Fire TV Stick 2026 (Vega OS)** | Amazon Appstore uniquement | *Vérifier la disponibilité Vega OS dans l'Appstore* | **Downloader ne fonctionne pas sous Vega OS** (Fire TV Stick 4K Select, HD 2026, 4K 2026). Pas de TiviMate / Televizo / HotPlayer via Downloader. |
| **Hisense / Toshiba / Brandt (VIDAA)** | Magasin VIDAA | HotPlayer, SmartOne IPTV | Pas de version VIDAA officielle pour IBO Player, Smarters Pro, TiviMate ou SS IPTV. |
| **Apple TV (tvOS)** | App Store | Smarters Pro (*Tech Smarters*), HotPlayer · *Avec réserve :* IBO Player (vérifier l'éditeur exact) | Pas de TiviMate (Android uniquement). Attention aux copies aux noms proches sur l'App Store. |
| **Freebox (Player TV)** | Google Play / FreeStore | Pop & Ultra (Player TV Free 4K) + mini 4K = Android TV (Google Play) · Delta & Révolution = FreeStore uniquement | Sur Delta/Révolution, installer le lecteur sur la Smart TV ou un boîtier HDMI externe. |

---

## Détail des lecteurs & licences éditeurs

Les licences applicatives sont réglées directement auprès de chaque éditeur (tarifs constatés sur les portails officiels — susceptibles d'évoluer) :

| Lecteur | Plateformes principales | Modèle éditeur constaté | Guide pas à pas |
|---|---|---|---|
| **IBO Player** | LG webOS, Android TV, Fire OS, Apple TV (vérifier éditeur) | Essai 7 j, puis 5 €/an ou 10 € à vie par appareil | [Activation IBO Player](https://novaott.tech/activation-ibo-player/) |
| **SmartOne IPTV** | Samsung Tizen/Orsay, LG webOS, Android TV, Fire OS, VIDAA | Essai 15 j, puis 2,50 €/an ou 12,99 € à vie par TV | [Guide SmartOne IPTV](https://novaott.tech/smartone-iptv/) |
| **HotPlayer** | Samsung Tizen, LG webOS, VIDAA, Apple TV, Android TV / Fire OS | Essai 30 j, puis activation unique (~3,99 €+) | [Guide HotPlayer](https://novaott.tech/hot-iptv/) |
| **TiviMate** | Android TV / Google TV, Fire OS | Version Premium (tarif affiché à l'achat) | [Guide TiviMate](https://novaott.tech/tivimate/) |
| **IPTV Smarters Pro** | Android TV, Apple TV, Windows (Samsung par USB) | Version Premium requise selon plateforme | [Guide Smarters Pro](https://novaott.tech/installer-iptv-smarters-pro/) |
| **Televizo** | Android TV / Google TV, Fire OS | Gratuit avec pub, Premium 2,99 €–9,89 € (Google Play) | [Guide Televizo](https://novaott.tech/televizo/) |
| **SS IPTV** | LG (NetCast → webOS 25), Samsung 2012–2019 (USB) | Gratuit (M3U uniquement) | [Guide SS IPTV](https://novaott.tech/ss-iptv/) |
| **VLC** | Android TV / Google TV, Windows, macOS, Apple TV | Gratuit & open source (lit les flux M3U/réseau) | [Comparatif lecteurs](https://novaott.tech/meilleure-application-iptv/) |

---

## Données structurées (`compatibility.json`)

La matrice complète est disponible au format JSON dans [`compatibility.json`](./compatibility.json) pour réutilisation dans des outils, documentations ou tableaux comparatifs (licence MIT).

## Contribuer / signaler une évolution

Les stores Smart TV évoluent régulièrement (retraits d'applications, arrivée de Vega OS, nouvelles versions webOS/Tizen). Si vous constatez un changement sur un modèle de téléviseur, ouvrez une **Issue** ou une **Pull Request** en indiquant la marque, l'année/OS et la source officielle.

---

Maintenu par [NovaOTT](https://novaott.tech/) — assistance technique et configuration à distance de lecteurs multimédias sur Smart TV · [Tous les guides Smart TV](https://novaott.tech/guides/) · [Chaîne YouTube @novaott-tech](https://www.youtube.com/@novaott-tech).
