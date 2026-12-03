# My BRAVIA 5

Notes and files for tidying up my Sony BRAVIA 5 (K-55XR55BP, Google TV) — a cleaner, sensible
home screen without risking the TV.

## Rules for this exercise

- Never switch off the Google TV home (`launcherx`) or the setup app (`setupwraith`): those are what brick or boot-loop TVs.
- Hide before removing. Only disable things that are truly bloat (tracking, ads, promos, demo mode).
- Everything is disabled with `pm disable-user`, never uninstalled, so it can all be undone.

## Plan

1. **Set up and calibrate the TV first**, everything stock (test patterns from USB).
2. **Level 1, no computer:**
   - Settings → Accounts and Login → your account → **App Only Mode**
   - Arrange or remove tiles in the favourites row (hold OK on a tile)
   - Settings → Apps: disable unused preloads (Crunchyroll, Sony Pictures Core, Play Games, YouTube Music)
   - Turn off Samba TV, ad personalisation, usage and diagnostics in the TV's menus
3. **Level 2, optional, with ADB:** apply [`sony-bravia5-conservative.txt`](sony-bravia5-conservative.txt)
   with [CleanYourTV](https://github.com/Gathin23/cleanyourtv)'s `tools/disable.sh`. Checks to do first
   are in the file's header.

## Apply and undo (Level 2)

```bash
git clone https://github.com/Gathin23/cleanyourtv && cd cleanyourtv
python3 -m venv tools/venv && tools/venv/bin/pip install -r tools/requirements.txt
export TV_HOST=<tv ip>
tools/venv/bin/python -I tools/tv.py --probe        # must report BRAVIA_AE2
tools/disable.sh ../my-bravia-5/sony-bravia5-conservative.txt
# undo:
tools/restore.sh ../my-bravia-5/sony-bravia5-conservative.txt
```

Afterwards: turn **Debugging over Wi-Fi / USB debugging** off again in Developer options.

## Sources

- Tested BRAVIA 5 list: `examples/sony-bravia-ae2/debloat-k55xr50-eu.txt` in CleanYourTV
- Also reviewed: [Seagey/couch-tv](https://github.com/Seagey/couch-tv) (home screen + phone remote; not used)

## Log

- 2026-12-03 — Reviewed CleanYourTV and Couch TV; made the conservative list.
