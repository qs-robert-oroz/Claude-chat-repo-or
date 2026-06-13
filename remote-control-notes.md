# Claude Code Remote Control – összefoglaló

Setup: PC = Claude for Windows desktop kliens, vezérlő = Android. Cél: PC-n futó Code session vezérlése távolról.

## Alapok
- A funkció neve **Remote Control** (`claude remote-control`, ill. session-ben `/remote-control` vagy `/rc`). Nem "remote-work".
- A kód és a fájlok végig a helyi gépen maradnak; csak a chat-üzenetek és tool-eredmények mennek át az Anthropic titkosított relay-én. Nem felhős futtatás.
- A web/mobil felület egy élő ablak a helyi session-re – valódi vezérlés, nem külön cset.

## Melyik gép / melyik session
- A session-öket **név szerint** választod a claude.ai/code listában és a Claude app Code fülén.
- Online session = számítógép-ikon + zöld státuszpont.
- Névsorrend: `--name`/`/rc <név>` adott név → `/rename` cím → utolsó üzenet → auto-generált (hostnév-prefixszel).
- Egy interaktív instance egy session-t regisztrál; több sessionhöz server mode (`claude remote-control`).

## Konfiguráció
1. **claude.ai loginnal, NEM API kulccsal** (ANTHROPIC_API_KEY-t törölni a környezetből).
2. Remote Control v2.1.51+.
3. Projektmappában legalább egyszer futtatni (workspace trust).
4. Telefonon ugyanaz a fiók + szervezet.
5. Indítás névvel: `claude --remote-control "BC-UAT"` / `/rc BC-UAT` / VS Code: `/rc`.
6. Desktop appban: Settings → Claude Code → Enable remote control by default.
7. Push: `/config` → "Push when Claude decides" (v2.1.110+).

## Engedélykezelés
- A nem engedélyezett bash promptja a telefonon ugrik fel (Allow/Deny).
- Buktatók: telefonos jóváhagyás néha beragasztja a hostot (csak helyi feloldás); iOS ~100 karakteren csonkolja a parancsot; a `--dangerously-skip-permissions` NEM öröklődik mobilra (ott úgyis promptol).
- Read-only parancsok (ls, cat, grep, git read-only stb.) sosem kérdeznek.

## settings.json – minden shell engedélyezése
Windows-on a PowerShell-hívások is a `Bash` toolon mennek (nincs külön PowerShell permission).

```json
{
  "permissions": {
    "allow": ["Bash"],
    "deny": ["Bash(rm *)", "Bash(Remove-Item *)", "Bash(* push *)"],
    "ask": [],
    "defaultMode": "bypassPermissions",
    "additionalDirectories": ["C:\\Projects\\BC-Shared", "C:\\Temp"]
  }
}
```
- `Bash` == `Bash(*)` = minden shell-parancs.
- Desktop-integrációnál a wildcard néha nem érvényesül és tovább kérdez → `defaultMode: "bypassPermissions"` a megbízható "autopilot".
- Szabálysorrend: deny → ask → allow; deny mindig nyer.
- Helyek: globális `%USERPROFILE%\.claude\settings.json`; projekt `.claude\settings.json`; helyi `.claude\settings.local.json`.

## Workspace-en kívüli írás
- `permissions.additionalDirectories` tágítja a hozzáférési határt (külön a prompttól).
- Backslash escape-elve (`\\`) vagy forward slash.
- Gotcha 1: a hozzáférés != prompt-mentes írás; kell mellé Write allow vagy bypass.
- Gotcha 2: a hozzáadott mappa `.claude` configját NEM tölti be.
- Újabb verzió: bizonyos config-fájlok (.npmrc, shell startup) acceptEdits módban is kérdeznek; bypassPermissions minden path-promptot levesz.

## Publikálás visszavonása
- Ugyanabban a sessionben: `/rc` újra → státusz-panel → "Disconnect this session".
- VS Code: banner bezárás ikon vagy `/rc` újra.
- Kemény leállítás: folyamat/terminál bezárása.
- FIGYELEM: nincs `--revoke`; a kiadott session-link a leállítás után is feloldódhat. Ha kiszivárgott, a folyamat leállítása a biztos lezárás.

## Session-lista
- CLI-ből nincs listázó parancs (feature request: `--list`).
- A nyitott session-öket a claude.ai/code-on és a Code fülön látod (zöld pont = aktív).

## Szinkron és hosszú futás Androidon
- A beszélgetés minden csatlakoztatott eszközön szinkronban marad.
- Androidon élőben streamel: agent üzenetek, tool-aktivitás, engedélykérések; push a fontos pillanatokra.
- Gyakori panasz: hosszú sessionnél csendben elejti a kapcsolatot, az auto-reconnect nem mindig megy → a gépnél kell ciklizálni.

## Távoli futás megállítása Androidról
- Van stop-ikon (a küldés gomb futáskor stop-ra vált), de megbízhatatlan.
- Beragadt toolnál a mobil stop gyakran nem hat; csak helyi Esc oldja fel.
- Bug: Androidon a send gomb stop-ban ragad, az első üzenet csak desktopról küldhető.

## Hangvezérlés és interrupt
- Natív integrált hangmód a Remote Controlhoz NINCS; csak eszköz-diktálás (speech-to-text), ~30 mp limit.
- Maga a megszólalás nem szakít meg semmit; az ELKÜLDÉS futás közben alapból hard interrupt (a futó művelet leáll, az új utasítás indul; nincs natív queue).
- Remote Controlnál a gomb- és sorba-állítási bugok miatt ez nem kiszámítható.

## Mentés GitHubra (ez a fájl)
- A sandbox bash kimenő allowlistája tartalmazza github.com / api.github.com; van git.
- Push működik write-jogú PAT-tal, de a konténer minden session után törlődik → nincs perzisztencia, sessionönként újra kell adni a tokent.
- Eldobható user + szűk scope + push utáni revoke a helyes minta.

---

## Haladás reflexió
Steady progress, gyakorlatilag célnál. Végigvettük a Remote Control teljes életciklusát (setup → vezérlés → engedélyek → leállítás) és a fő korlátokat (kapcsolat-stabilitás, mobil interrupt megbízhatatlansága, nincs natív hangmód, nincs link-revoke). A fő nyitott súrlódás: a "voice-only, hands-free" igény és a Remote Control hiányosságai nem fedik egymást teljesen – a perzisztens mentésre a GitHub-push a kerülőmegoldás, ephemerális token-kezeléssel.
