## Melih Gürlek

AI engineer. Istanbul. I built RAG agents on Azure at **Ensight Data & AI**; now looking for what's next.

I build LLM systems that aren't allowed to lie, and I read other people's code for the bugs they didn't see. The second one is faster.

#### In other people's code

- containerd sits under Docker and most of Kubernetes. One malformed digest crashes it. **[CVE-2026-95839](https://github.com/containerd/containerd/security/advisories/GHSA-vwhp-8p66-mq4f)**, credited.
- Feed the NSA's **Ghidra** one crafted Android app and it eats all the memory it can find. [GHSA-gh9w-rvr5-4gmp](https://github.com/NationalSecurityAgency/ghidra/security/advisories/GHSA-gh9w-rvr5-4gmp), published.
- [perses/shared#255](https://github.com/perses/shared/pull/255): their panel links menu didn't open inside the overflow menu. Now it does. Merged.

#### Things I've built

- **AlignCV**: tailors a resume to any job posting and cannot invent a single line. It also reads the job boards every morning so I don't have to. *Private. Ask.*
- **[hum](https://github.com/melihgurlek/hum)**: YouTube Music without the ads, the account or the weight. Linux, Windows and Android, in Tauri and Rust. It talks to YouTube through [ytmusic-rs](https://github.com/sonorahq/ytmusic-rs), which I didn't write but do [send fixes to](https://github.com/sonorahq/ytmusic-rs/pulls/melihgurlek).
- **[Stub](https://github.com/melihgurlek/entertainment-tracker)**: tracks movies, shows and anime on Android. Tear off the ticket stub and the episode is watched. No account, no feed, no streak to feel bad about.
- **[Kigae](https://github.com/melihgurlek/Kigae)**: hold Meta+Shift+T, pick a rice, and the whole KDE desktop changes. No logging out.
- **[pafta](https://github.com/melihgurlek/pafta)**: a KDE rice that turns the desktop into a nautical chart of İstanbul, with real depths and real ferry routes. Paper by day, night chart after dark.
- **[rklight](https://github.com/melihgurlek/rklight)**: my RK65 keyboard's lights, without the vendor app. One 6 MB Rust binary, CLI and a window.
- **[lexiconweaver-core](https://github.com/melihgurlek/lexiconweaver-core)**: machine translators rename the same character three times in ten chapters. This one doesn't.
- **[InsiderProject](https://github.com/melihgurlek/InsiderProject)**: a Go transaction engine from my Insider internship. Concurrent task queue on PostgreSQL, Redis in front, and a p95 latency dashboard, because I wanted the number.
- **[GoodreadsScore](https://github.com/melihgurlek/GoodreadsScore)**: Goodreads ratings on Amazon and Kitapyurdu. I shouldn't need a second tab.
- **[frostpeak-mail](https://github.com/melihgurlek/frostpeak-mail)**: Gmail, but there's a dragon.
- **[lg-webos-mirroring](https://github.com/melihgurlek/lg-webos-mirroring)**: my TV's Wi-Fi died. I didn't buy a new TV. [Here's why I didn't have to.](https://github.com/melihgurlek/lg-webos-mirroring/blob/main/FINDINGS.md)
- **[Match-3](https://github.com/melihgurlek/Match-3-Case-Study)** and **[Void Drifter](https://github.com/melihgurlek/Project-Boost-Platformer-Game)**: two games. [Playable in your browser.](https://aciros.itch.io/)

#### Currently researching

- **Ricci flow** on the CUDA–PyTorch version compatibility manifold
- **Non-Abelian gauge symmetries** in transformer attention heads
- **Ergodicity** of `npm install`
- **Renormalization group methods** for legacy codebases
- **Kolmogorov complexity** of commit messages
- **Adiabatic quantum annealing** for merge conflict resolution
- **Category-theoretic semantics** of YAML indentation
- **Entropy production** in long-lived feature branches
- **Galois-theoretic obstructions** to timezone handling

---

Python, Go, Rust, TypeScript, C#. Whatever you're using, I'll have it by Monday.

If you're hiring: [LinkedIn](https://linkedin.com/in/melihgurlek). If you're a maintainer: check your security advisories.
