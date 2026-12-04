# LODESTAR demo

A stand-alone demo of LODESTAR, the daily flying ops planner ("One unified plan. One true north.").

Open `index.html` in Edge or Chrome. It opens straight into a demo squadron: five departments (Department 1 to 5),
the Master Planner, Duty Roster and Ops Room, with planning filled in from 1 October to 31 December 2026.
Everything runs in the browser; nothing is sent anywhere. All names and data are made up.

Built from the main LODESTAR repository with:

```bash
python3 .lodestar_build.py dashboard --autodemo --out index.html
```

## Link for people to try it

The site is published by `.github/workflows/pages.yml` on every push to `main`:
https://reverii.github.io/lodestar-demo/
