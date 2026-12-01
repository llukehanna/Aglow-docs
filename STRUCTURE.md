# Aglow: file structure

Every tracked file in the private source repository, 440 in all, as of the current main branch. Directories deeper than three levels, and long lists of files, are summarized.

```
├── .github/
│   └── screenshot.webp
├── docs/
│   └── prototype/
│       ├── aglow-prototype.html
│       ├── festive-mockup.html
│       ├── icons-mockup.html
│       └── radio-mockup.html
├── migrations/
│   ├── 0001_init.sql
│   ├── 0002_history_import.sql
│   ├── 0003_star_head.sql
│   ├── 0004_home_alone.sql
│   ├── 0005_games_recent.sql
│   ├── 0006_daily.sql
│   ├── 0007_daily_sweep.sql
│   ├── 0008_unlocks.sql
│   ├── 0009_ledgers.sql
│   └── README.md
├── public/
│   ├── _headers
│   ├── apple-touch-icon.png
│   ├── favicon-32.png
│   ├── favicon.svg
│   ├── og.jpg
│   └── star-head.png
├── scripts/
│   ├── backfill-facts.ts
│   ├── deploy-check.ts
│   ├── facelift-shots.mjs
│   ├── icon.mjs
│   └── og.mjs
├── src/
│   ├── admin/
│   │   ├── admin.css
│   │   ├── api.ts
│   │   ├── dom.ts
│   │   ├── history-card.ts
│   │   ├── history.ts
│   │   ├── leave.ts
│   │   ├── lengths.ts
│   │   ├── main.ts
│   │   ├── names.ts
│   │   ├── queue.ts
│   │   ├── retry.ts
│   │   ├── tags.ts
│   │   ├── validate.ts
│   │   └── watchdog.ts
│   ├── api/
│   │   ├── claims.ts
│   │   ├── client.ts
│   │   ├── names.ts
│   │   ├── outcome.ts
│   │   ├── session.ts
│   │   └── types.ts
│   ├── audio/
│   │   ├── context.ts
│   │   ├── home-alone-sounds.ts
│   │   └── sfx.ts
│   ├── career/
│   │   ├── career.css
│   │   ├── charts.ts
│   │   ├── format.ts
│   │   ├── index.ts
│   │   ├── log.ts
│   │   └── page.ts
│   ├── core/
│   │   ├── advent.ts
│   │   ├── board.ts
│   │   ├── career.ts
│   │   ├── catalogue.ts
│   │   ├── clock.ts
│   │   ├── dirs.ts
│   │   ├── facts.ts
│   │   ├── generate.ts
│   │   ├── ghost.ts
│   │   ├── goals.ts
│   │   ├── judge.ts
│   │   ├── log.ts
│   │   └── … and 8 more files
│   ├── eggs/
│   │   ├── eggs.ts
│   │   └── load.ts
│   ├── radio/
│   │   ├── ambient-dsp.ts
│   │   ├── ambient-kit.ts
│   │   ├── ambient-recipes.ts
│   │   ├── ambient-worker.ts
│   │   ├── beat.ts
│   │   ├── builtin.ts
│   │   ├── carols.ts
│   │   ├── catalog.ts
│   │   ├── dsp.ts
│   │   ├── embed.ts
│   │   ├── fireplace.ts
│   │   ├── id3.ts
│   │   └── … and 12 more files
│   ├── render/
│   │   ├── strands/
│   │   │   ├── bubble.ts
│   │   │   ├── c9.ts
│   │   │   ├── candle.ts
│   │   │   ├── kit.ts
│   │   │   └── wire.ts
│   │   ├── trees/
│   │   │   ├── firs.ts
│   │   │   └── tinsel.ts
│   │   ├── aurora.ts
│   │   ├── backdrop.ts
│   │   ├── beat-frame.ts
│   │   ├── beat-fx.ts
│   │   ├── blur.ts
│   │   ├── bulbs.ts
│   │   ├── camera.ts
│   │   ├── color.ts
│   │   ├── decor.ts
│   │   ├── effects.ts
│   │   ├── face-sprites.ts
│   │   ├── faces.ts
│   │   └── … and 29 more files
│   ├── replay/
│   │   ├── index.ts
│   │   └── replayer.ts
│   ├── store/
│   │   ├── daily.ts
│   │   ├── ghosts.ts
│   │   ├── home-alone.ts
│   │   ├── look.ts
│   │   ├── progress.ts
│   │   ├── radio-settings.ts
│   │   ├── saved-looks.ts
│   │   ├── settings.ts
│   │   ├── star-head.ts
│   │   ├── stats.ts
│   │   ├── storage.ts
│   │   └── unlocks.ts
│   ├── ui/
│   │   ├── account-cards.ts
│   │   ├── account-menu.ts
│   │   ├── account.css
│   │   ├── accounts.ts
│   │   ├── advent.ts
│   │   ├── board-sheets.ts
│   │   ├── decorate-art.ts
│   │   ├── decorate.css
│   │   ├── decorate.ts
│   │   ├── dom.ts
│   │   ├── format.ts
│   │   ├── frost-pause.css
│   │   └── … and 25 more files
│   ├── app.ts
│   ├── career-opener.ts
│   ├── debug.ts
│   ├── input.ts
│   ├── main.ts
│   ├── styles.css
│   └── unlock-state.ts
├── tests/
│   ├── e2e/
│   │   ├── accounts.spec.ts
│   │   ├── admin.spec.ts
│   │   ├── beat.spec.ts
│   │   ├── career.spec.ts
│   │   ├── decorate.spec.ts
│   │   ├── facelift.spec.ts
│   │   ├── fixtures.ts
│   │   ├── helpers.ts
│   │   ├── home-alone.spec.ts
│   │   ├── key-card.spec.ts
│   │   ├── next-step.spec.ts
│   │   ├── online.spec.ts
│   │   └── … and 7 more files
│   ├── unit/
│   │   ├── admin/
│   │   │   ├── guards.test.ts
│   │   │   ├── helpers.test.ts
│   │   │   ├── history-card.test.ts
│   │   │   ├── history.test.ts
│   │   │   ├── lengths.test.ts
│   │   │   ├── queue.test.ts
│   │   │   └── retry.test.ts
│   │   ├── api/
│   │   │   ├── claims.test.ts
│   │   │   ├── client.test.ts
│   │   │   ├── names.test.ts
│   │   │   └── session.test.ts
│   │   ├── audio/
│   │   │   ├── home-alone-sounds.test.ts
│   │   │   └── sfx.test.ts
│   │   ├── build/
│   │   │   └── chunks.test.ts
│   │   ├── career/
│   │   │   ├── charts.test.ts
│   │   │   ├── log.test.ts
│   │   │   └── page.test.ts
│   │   ├── core/
│   │   │   ├── advent.test.ts
│   │   │   ├── board.test.ts
│   │   │   ├── career.test.ts
│   │   │   ├── clock.test.ts
│   │   │   ├── dirs.test.ts
│   │   │   ├── facts.test.ts
│   │   │   ├── generate.test.ts
│   │   │   ├── ghost.test.ts
│   │   │   ├── goals.test.ts
│   │   │   ├── headless.test.ts
│   │   │   ├── judge.test.ts
│   │   │   ├── log.test.ts
│   │   │   └── … and 8 more files
│   │   ├── eggs/
│   │   │   └── load.test.ts
│   │   ├── radio/
│   │   │   ├── ambient-kit.test.ts
│   │   │   ├── beat.test.ts
│   │   │   ├── carols.test.ts
│   │   │   ├── catalog.test.ts
│   │   │   ├── dsp.test.ts
│   │   │   ├── embed.test.ts
│   │   │   ├── id3.test.ts
│   │   │   ├── lightshow.test.ts
│   │   │   ├── mp3-duration.test.ts
│   │   │   ├── musicbox.test.ts
│   │   │   ├── player.test.ts
│   │   │   ├── queue.test.ts
│   │   │   └── … and 5 more files
│   │   ├── render/
│   │   │   ├── aurora.test.ts
│   │   │   ├── backdrop-recorder.ts
│   │   │   ├── beat-frame.test.ts
│   │   │   ├── beat-fx.test.ts
│   │   │   ├── blur.test.ts
│   │   │   ├── camera.test.ts
│   │   │   ├── color.test.ts
│   │   │   ├── confetti.test.ts
│   │   │   ├── decor.test.ts
│   │   │   ├── face-draw.test.ts
│   │   │   ├── face-sprites.test.ts
│   │   │   ├── faces.test.ts
│   │   │   └── … and 30 more files
│   │   ├── replay/
│   │   │   └── replayer.test.ts
│   │   ├── scripts/
│   │   │   └── backfill-facts.test.ts
│   │   ├── store/
│   │   │   ├── daily.test.ts
│   │   │   ├── ghosts.test.ts
│   │   │   ├── look.test.ts
│   │   │   ├── progress.test.ts
│   │   │   ├── saved-looks.test.ts
│   │   │   ├── stats-storage.test.ts
│   │   │   ├── stats.test.ts
│   │   │   ├── storage.test.ts
│   │   │   └── unlocks.test.ts
│   │   ├── ui/
│   │   │   ├── account-cards.test.ts
│   │   │   ├── account-menu.test.ts
│   │   │   ├── accounts.test.ts
│   │   │   ├── advent.test.ts
│   │   │   ├── board-sheets.test.ts
│   │   │   ├── decorate.test.ts
│   │   │   ├── format.test.ts
│   │   │   ├── frost-pause.test.ts
│   │   │   ├── hector-glare.test.ts
│   │   │   ├── hector.test.ts
│   │   │   ├── home-alone.test.ts
│   │   │   ├── key-card.test.ts
│   │   │   └── … and 18 more files
│   │   ├── worker/
│   │   │   ├── daily.test.ts
│   │   │   ├── days.test.ts
│   │   │   ├── fake-bucket.ts
│   │   │   ├── history.test.ts
│   │   │   ├── imports.test.ts
│   │   │   ├── ipkey.test.ts
│   │   │   └── stations-store.test.ts
│   │   ├── app-career.test.ts
│   │   ├── app-daily.test.ts
│   │   ├── app-quiet.test.ts
│   │   ├── debug.test.ts
│   │   ├── deploy-check.test.ts
│   │   ├── input.test.ts
│   │   ├── sanity.test.ts
│   │   └── unlock-state.test.ts
│   └── worker/
│       ├── admin.test.ts
│       ├── auth.test.ts
│       ├── board.test.ts
│       ├── career.test.ts
│       ├── daily.test.ts
│       ├── games.test.ts
│       ├── harness.ts
│       ├── history.test.ts
│       ├── home-alone.test.ts
│       ├── progress.test.ts
│       ├── reads.test.ts
│       ├── replays.test.ts
│       └── … and 4 more files
├── worker/
│   ├── lib/
│   │   ├── board-cache.ts
│   │   ├── bucket.ts
│   │   ├── crypto.ts
│   │   ├── daily-board.ts
│   │   ├── daily.ts
│   │   ├── days.ts
│   │   ├── db.ts
│   │   ├── env.ts
│   │   ├── history.ts
│   │   ├── http.ts
│   │   ├── ledger.ts
│   │   ├── progress.ts
│   │   └── … and 5 more files
│   ├── routes/
│   │   ├── admin/
│   │   │   ├── history.ts
│   │   │   ├── session.ts
│   │   │   ├── stations.ts
│   │   │   └── upload.ts
│   │   ├── auth.ts
│   │   ├── board.ts
│   │   ├── career.ts
│   │   ├── games.ts
│   │   ├── me.ts
│   │   ├── replays.ts
│   │   └── stations.ts
│   ├── index.ts
│   └── router.ts
├── .dev.vars.example
├── .gitignore
├── LICENSE
├── README.md
├── admin.html
├── index.html
├── package-lock.json
├── package.json
├── playwright.config.ts
├── privacy.html
├── tsconfig.json
├── tsconfig.node.json
└── … and 3 more files
```
