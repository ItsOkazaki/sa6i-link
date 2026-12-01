# Sa6i Link — a copy to hand over

This folder is meant to be sent as it is. Open `presentation.html` in any browser —
it is one self-contained file with no internet needed. Everything else is here to be
read or checked.

| File | What it is |
| --- | --- |
| `presentation.html` | The 17-slide presentation: the problem, the design, and the evidence behind each claim |
| `speaker-notes-and-questions.md` | What I say on each slide, and the answers to the questions I expect |
| `source-code.zip` | The whole source tree at the commit this presentation describes |

Repository: <https://github.com/ItsOkazaki/sa6i-link>

---

## What the project is

Two programs that work together.

**Sa6i Link** connects an Android phone to a Windows PC — notifications you can reply
to, SMS and calls, clipboard both ways, file transfer that resumes, screen mirroring
with control, the phone as a webcam — and then reports on the PC itself: CPU per core,
disk, memory, startup programs, and findings that name the measurement that produced
them.

**Sa6i Clean** is the cleanup half: it explains what would be deleted and why before
anything is deleted, and it refuses to clean a folder reached through a symlink or
junction, so a cleanup cannot be redirected somewhere it was not meant to go.

The idea that ties them: *a tool that guesses a cause is worse than one that says
nothing.* Every conclusion in the interface can be traced back to the reading that
produced it.

## What is true about it today

Said plainly, because the presentation says it plainly too.

**Verified on a build machine** (GitHub's Windows runners, not mine):

- The Windows application compiles, links and **opens its main window** with no QML
  warnings.
- **274 of its own tests pass** — the app's, on Windows.
- **472 core tests pass** on Linux and Windows, with no clippy warnings.
- The Android app builds; the ARM64 Windows build cross-compiles.

**Not verified — and I will not claim otherwise:**

- It has **never run on Windows 7**, which is the machine it is meant for. A window
  opening on a Windows Server 2022 runner is not that.
- **No real phone has ever paired with it.** The protocol is tested against a
  simulated one.
- The **installer has never completed an install → run → uninstall cycle.**
- The cleaners' cleanup logic has **not been safety-audited**, and some of it deletes
  directly rather than to the Recycle Bin. Do not run cleanup on a computer you care
  about.

## Where the evidence lives

Nothing in the presentation is asserted without a place to check it:

- `docs/audit/WHAT-HAS-COMPILED.md` — what has actually been built and run, with run
  numbers, and the limits of each result.
- `docs/pitch/` — the deck's sources and the numbers it quotes.
- The repository's CI runs: <https://github.com/ItsOkazaki/sa6i-link/actions>

If a claim is not in one of those, treat it as not yet proven.

---

## En français

**Sa6i Link** relie un téléphone Android à un PC Windows : notifications auxquelles on
peut répondre, SMS et appels, presse-papiers dans les deux sens, transfert de fichiers
qui reprend après coupure, mise en miroir avec contrôle, téléphone utilisé comme
webcam. Il décrit aussi la machine elle-même : processeur cœur par cœur, disque,
mémoire, programmes au démarrage, et des constats qui citent la mesure qui les a
produits.

**Sa6i Clean** s'occupe du nettoyage : il explique ce qui serait supprimé et pourquoi
avant de supprimer quoi que ce soit, et il refuse de nettoyer un dossier atteint par un
lien symbolique.

Ce qui est vérifié : l'application Windows compile et **ouvre sa fenêtre**, **274 tests**
de l'application passent, **472 tests** du noyau passent. Ce qui n'est pas vérifié : elle
n'a **jamais tourné sous Windows 7**, **aucun téléphone réel** ne s'y est connecté, et
l'installateur n'a jamais terminé un cycle complet. Le nettoyage n'a pas été audité pour
la sécurité : ne l'exécutez pas sur une machine importante.

`presentation.html` s'ouvre dans n'importe quel navigateur, sans connexion.
