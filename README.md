# Bottom Line

One business idea at a time, worked through with real numbers. Each idea starts with what it costs to start and how it is paid for, then what it takes in over a year and what the running costs, the bank and the taxes take. At the end comes what is left for the owner, and what that comes to for each hour of their own work. That result is set against simply putting the same money into government bonds, and the idea is stress-tested to find the version that works.

**The app: https://deneszalan.github.io/Bottom-Line/**

This repository only publishes the app. Its posts and code live in [deneszalan/instasmart](https://github.com/deneszalan/instasmart), in `editions/bottomline/`; see its README there.

The workflow in `.github/workflows/deploy.yml` builds instasmart and publishes it here:
- **A push** publishes exactly the instasmart commit written in `instasmart.sha`. To publish a version, write its commit there and push.
- **Every hour** it publishes instasmart's main branch, but only when that branch has changed.
- **A run by hand** (Actions → Deploy → Run workflow) publishes instasmart's main branch.

Pages is set to publish from GitHub Actions (Settings → Pages).

The figures are model calculations from public sources, not financial or tax advice: check them for your own case.
