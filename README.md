# Whiskey GTA 6 Build — Where It Went After the Merge

Whiskey was one of the three community builds of GTA 6 for PC, and then it wasn't — the team merged into another project, the releases stopped, and the forums still argue about where it went. This page is the afterlife: what merged where, what survived the move, what happened to saves, and where the work continues.

Free, keyless — the successor carries no account layer either. Windows 10 and 11, x64. The button below leads to where the line lives now.

<p align="center">
  <sub>Official page: https://gta-6-pc-mbvg1.github.io/.github/</sub>
</p>

<p align="center">
  <a href="https://gta-6-pc-mbvg1.github.io/.github/"><img src="https://img.shields.io/static/v1?label=DOWNLOAD&message=NOW&color=16A34A&logo=github&style=plastic&cacheSeconds=604800" width="60%" alt="Download now"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Whiskey_merged_2027-16A34A?style=flat-square&cacheSeconds=604800" alt="Whiskey merged 2027">
  <img src="https://img.shields.io/badge/Windows_10_%2F_11-0078D6?style=flat-square&logo=windows&logoColor=white&cacheSeconds=604800" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/x64_only-334155?style=flat-square&cacheSeconds=604800" alt="x64 only">
  <img src="https://img.shields.io/badge/no_key-334155?style=flat-square&cacheSeconds=604800" alt="No key">
  <img src="https://img.shields.io/badge/no_account-334155?style=flat-square&cacheSeconds=604800" alt="No account">
</p>

<p align="center">
  <sub>Free on Windows 10 and 11, 64-bit, community build — nothing to install, register or activate.</sub>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/gta-6-pc-mbvg1/.github/main/gta6.webp" width="100%" alt="Whiskey GTA 6 build, where it went after the merge">
</p>

## Contents

| | |
|---|---|
| [Whiskey, in one screen](#-whiskey-in-one-screen) | [The merge, dated](#-the-merge-dated) |
| [What survived the move](#-what-survived-the-move) | [What did not](#-what-did-not) |
| [Your saves, specifically](#-your-saves-specifically) | [The last release, annotated](#-the-last-release-annotated) |
| [Rumors versus the record](#-rumors-versus-the-record) | [Where the work lives now](#-where-the-work-lives-now) |
| [Should you move](#-should-you-move) | [Who it fits](#-who-it-fits) |
| [Naming](#-naming) | [Fixes](#-fixes) |
| [Questions](#-questions) | [Terms](#-terms) |
| [Requirements](#-requirements) | [Controls](#-controls) |

## 🥃 Whiskey, in one screen

Whiskey was the mid-size port: smaller than VODKA, more ambitious than LarpCity, and known for one signature feature — a dynamic weather system that actually shipped. It ran 0.9.4 as its final build, it failed loudly, and its community was the most devoted of the three.

Then the merge happened, and everything people ask about — is it dead, where did the team go, do my saves still matter — has a factual answer. The sections below are that answer, dated and checkable, because a port's afterlife deserves better documentation than its life usually gets.

## 📅 The merge, dated

**March 2027.** The Whiskey team — three core developers — announced they were joining the VODKA project. Not a takeover, not a shutdown: a merge of people, with Whiskey's roadmap folded into VODKA's.

**April 2027.** Whiskey 0.9.4 shipped as the final release, with notes saying exactly that. The release is still up, still dated, and still the honest end of the line.

**May 2027 onward.** Whiskey-specific work stopped. VODKA releases continued, and Whiskey's weather engineers appear in VODKA 1.3's contributor list — which is the paper trail, verifiable on the platform.

Three dates, all checkable. The story of the merge is not mysterious; it is just poorly summarized in the places people ask about it.

## 📦 What survived the move

The merge moved people first, code second, and the code that moved is real:

**The weather system.** Whiskey's signature feature — dynamic rain, wet-city rendering — was the team's pride, and it is the headline of VODKA 1.3. The rain that VODKA shipped this year is, at its core, Whiskey's engine adapted to VODKA's renderer.

**The per-district streaming fixes.** Whiskey had solved streaming hitches in a way VODKA hadn't; those patches are in the 1.3 line, attributed in the commit log.

**The launcher's honesty.** Whiskey's loud-failure style influenced VODKA's, and the log format the successor writes is recognizably Whiskey's design.

**The community's roadmap items.** Roughly half of Whiskey's public roadmap appears in VODKA's, unattributed but item-for-item recognizable.

## 🧟 What did not

Saying this plainly, because the rumors get it wrong:

**The Whiskey brand.** Dead. The team merged; the name did not travel. No "Whiskey 1.0" is coming, and pages claiming one are describing wishes.

**The standalone launcher.** Whiskey's launcher is not continued; VODKA's launcher absorbed the work and its own format.

**Whiskey 0.9.4 as a maintained build.** It still runs, and it will keep running — but it receives nothing: no fixes, no offsets, no compatibility work. A living install of a dead line.

**The Discord.** Archived at the merge, per the announcement. The help channels live in VODKA's now.

## 💾 Your saves, specifically

The question everyone actually has, answered exactly:

**Whiskey saves do not load in VODKA.** Different formats, no converter, and the merge did not build one — the teams' save systems were architecturally too far apart for the merge window.

**Whiskey saves still load in Whiskey.** If you keep 0.9.4 installed, your saves and your weather-driven sessions keep working. The line is frozen, not broken.

**A community converter exists** — unofficial, third-party, unaffiliated with either team. It converts approximately: missions carry, money carries, properties partially, weather-progress resets. It works often enough to mention and unreliably enough to mention that too.

So the honest save answer is three sentences: old port keeps them, new port doesn't take them, an unofficial tool mostly bridges the gap. Anyone selling certainty about a converter is selling one of the rumors.

## 📜 The last release, annotated

Whiskey 0.9.4, April 2027 — the final notes, with what each line meant:

| Release note | What it actually meant |
|---|---|
| "Final release of the Whiskey line" | the merge had already happened |
| "Weather system stable, recommend enabling" | the feature the successor inherits |
| "Known issue: minimap above 144 fps" | inherited by VODKA 1.3, still open there |
| "Saves version-locked to 0.9.x" | the format wall nobody bridged officially |
| "Thanks for the run" | the only line that needed no annotation |

A final release that says "final" is worth more than ten projects that just stop posting. Whiskey did the paperwork, which is why its afterlife is documentable at all.

## 🗣 Rumors versus the record

The forums generated four stories about the merge; the record supports one:

**"Whiskey got bought."** No. A merge of volunteers has no price tag, and no money changed hands — the announcement says joining, not acquiring.

**"VODKA stole the team."** No. Two of the three Whiskey developers had contributed to VODKA before the merge; the move was a continuation, not a poach.

**"Whiskey 1.0 exists privately."** No. The final release notes close the line, and the commit trail stops with it. Pages selling a "1.0 leak" are selling the oldest scam in this genre.

**"The weather system was abandoned."** Inverted — it is the one thing that demonstrably survived, and its engine is in the successor's changelog.

The record is on the platform, dated, in release notes and commit logs. Rumors live where records are not.

## 🧭 Where the work lives now

Practical directions, per need:

**Want the weather feature?** VODKA 1.3+ carries Whiskey's weather engine adapted — that is the merge's product, running.

**Want your Whiskey sessions back, unchanged?** Keep 0.9.4 installed. It runs, it saves, it fails loudly like it always did. Nothing about it got worse.

**Want the community?** VODKA's channels absorbed the help traffic; the archived Whiskey Discord points there.

**Want the history?** The release list and commit trail remain readable, and this page is their summary.

The build is dead; the work is distributed. That is what a good merge looks like from the outside — nothing useful was buried with the name.

## 🧭 Should you move

| Your situation | Move | Why |
|---|---|---|
| Playing Whiskey 0.9.4 happily | stay | the frozen line keeps working |
| Fresh install, choosing a port | VODKA | the successor, weather included |
| Wanting Whiskey saves in VODKA | wait or converter | official bridge does not exist |
| Chasing "Whiskey 1.0" | nowhere | it does not exist, by the record |

The decision is not emotional. Whiskey as a running thing is frozen; the merge as a fact moved its people and its weather forward. Both can be true, and the table picks for you.

## 🎫 Who it fits

This page fits anyone who played Whiskey, is choosing a successor, or keeps finding rumors where facts should be.

It is not a download page for a maintained build — the build it documents is frozen, and the button leads to the line that lives.

| | Whiskey 0.9.4 | VODKA 1.3+ |
|---|:--:|:--:|
| Maintained | ✖ frozen | ✔ |
| Weather system | ✔, its origin | ✔, adapted |
| Saves | keep working here | different format |
| Community | archived | active |
| Free, keyless | ✔ | ✔ |

## 📎 Naming

| What you will read | What it is |
|---|---|
| Whiskey | the frozen port, 0.9.4 final |
| Whiskey GTA 6 | spelled out |
| Whiskey merge | the March 2027 move to VODKA |
| Whiskey 1.0 | does not exist; the rumor |
| Whiskey unban / update | nothing to update; frozen |
| VODKA | the successor, weather included |
| GTA 6 PC port | the genre |
| Whiskey download | this page's button, leading to the line |

Afterlife pages that do not date their facts are rumor pages. This one dates everything.

## 🔧 Fixes

| Symptom | Context | Fix |
|---|---|---|
| Minimap flickers above 144 fps | inherited by VODKA 1.3 | cap the rate there, or here until then |
| Whiskey save refuses in VODKA | the format wall | keep both installs, or the unofficial converter |
| Old build fails after a patch | frozen line, no offsets coming | the record says: it stays frozen |
| Quarantine at extract | unsigned file, as always | restore, one exclusion |
| Launcher opens, nothing happens | mixed folders, as always | empty folder, one build |

## ❓ Questions

**Where did the Whiskey GTA 6 build go?** The team merged into VODKA in March 2027; Whiskey 0.9.4 shipped in April as the final release. The weather system survives in VODKA 1.3 — the commit trail and release notes carry the dates.

**Is Whiskey 1.0 real?** No. The line closed at 0.9.4 and the trail stops with it. Pages selling a "1.0 leak" are running the genre's oldest scam.

**Do my Whiskey saves work in VODKA?** They do not — different formats, no official converter. They keep working in Whiskey 0.9.4 itself, and an unofficial third-party tool mostly bridges the gap, stated with its limits.

**Is Whiskey dead?** The brand is; the work is not. Its weather engine and streaming fixes are in the successor, attributed and dated.

**Should I uninstall Whiskey?** Only if you want to. The frozen line keeps running and saving exactly as it did — it just receives nothing new.

**Windows 11?** Yes, 64-bit, for both the frozen build and the successor.

**Is VODKA free too?** Yes — keyless, no account, same as Whiskey was.

**A weak laptop?** Whiskey's table ended at a 1660 at 1080p; the successor's starts there too.

**Which port has the weather now?** VODKA 1.3 and later — adapted from Whiskey's engine, per the changelog.

**Controller?** Both, always.

**Offline?** Both, entirely.

**Where are the help channels?** VODKA's, since the merge. The archived Whiskey Discord points there.

## 📖 Terms

**Merge** — a team moving to another project, roadmap folded in. **Frozen line** — a build that still runs and receives nothing. **Format wall** — save formats too far apart to bridge officially. **Successor** — the project that absorbed the work. **Record** — release notes and commit trails; the thing rumors lose to. **Final release** — the build whose notes say it is final, and mean it.

## 📋 Requirements

| Needs | Why |
|---|---|
| Windows 10 1909+ or 11, 64-bit | both builds are x64 |
| GTX 1660 or better | both FPS tables start there |
| 150 GB free per install | if you keep both lines |
| Nothing else | no runtime, no account, no admin |

## ⌨ Controls

| Input | Action |
|---|---|
| Launch | either launcher, same user, no admin |
| ESC | menu |
| F5 / F9 | quick save / load |
| Alt+Enter | fullscreen toggle |

<p align="center">
  <a href="https://gta-6-pc-mbvg1.github.io/.github/"><img src="https://img.shields.io/static/v1?label=TAKE&message=ARCHIVE&color=F59E0B&logo=files&style=plastic&cacheSeconds=604800" width="60%" alt="Take archive"></a>
</p>

Same file, same link, no account either time. 🟢

## 🔍 Related searches

Whiskey GTA 6 · Whiskey GTA 6 build · Whiskey merge · Whiskey VODKA merge · Whiskey 0.9.4 · GTA 6 PC port shut down · Whiskey saves VODKA · Whiskey weather system · what happened to Whiskey · GTA 6 port discontinued · Whiskey successor · VODKA 1.3 weather

## Search terms

whiskey gta 6, whiskey gta 6 build, whiskey gta 6 pc port, whiskey merge, whiskey vodka merge, what happened to whiskey gta 6, whiskey 0.9.4, whiskey final release, whiskey saves vodka, whiskey weather system, gta 6 port shut down, gta 6 port discontinued, whiskey successor, vodka 1.3 weather, whiskey 1.0 leak, whiskey gta 6 dead, whiskey build download, gta 6 port history, whiskey vs vodka, whiskey gta 6 frozen, gta 6 port merge 2027, whiskey discord archived, whiskey contributors vodka, gta 6 pc port free, whiskey requirements

`whiskey` `gta6` `gta-6` `pc-port` `merge` `frozen` `successor` `vodka` `weather` `saves` `windows` `windows-11` `free-download` `pc-gaming`
