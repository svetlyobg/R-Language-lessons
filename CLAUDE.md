# CLAUDE.md

This file provides guidance for working with this repository.

## Overview

Personal archive of R language learning exercises, linear algebra matrix/determinant scripts, and Bulgarian lottery (Toto 5/35, 6/42, 6/49) number frequency analysis scripts.

## Repository Layout

- Root (`1.`–`16.` `.R`/`.r` files): Intro R lessons covering assignment operators, data types, `nchar()`, dates, logical operators, vectors, data frames, lists, matrices, CSV reading (`brUsers.csv`), package installation, base graphics, and `ggplot2` scatterplots.
- `DeterminantKamelia.R`: Matrix addition, subtraction, element-wise multiplication, determinant (`det()`), and inverse (`solve()`).
- `just-tests/`: Small RStudio project (`just-tests.Rproj`) with `pie.R` and `data.xlsx` for quick chart experiments.
- `Lottery/`: Frequency analysis scripts, draw datasets, and exported results for Bulgarian lottery games (`5-35/`, `6-42/`, `6-49/`).

## Notes & Conventions

- **Legacy files:** Existing historical files (including `.Rhistory`, `.RData`, `.Rproj.user/`, and Office files) are intentionally preserved in git unless explicitly requested to be removed.
- **Hardcoded paths:** `Lottery/6-42/6-42.r` and `Lottery/6-49/LotteryNums6-49.r` contain hardcoded `setwd("R:\\R\\R-Language-lessons\\Lottery\\...")` paths.
- **Packages referenced in scripts:** `ggplot2`, `plyr`, `readxl`, `XML` (and `RCurl` for `getURL()` in lesson 14).
- **README structure:** Bilingual Bulgarian + English (`README.md`). Ask before editing the folder tree structure, and keep all levels sorted alphabetically.
- **Git email:** Keep local `user.email` set to `16277491+svetlyobg@users.noreply.github.com` (never modify global git config).
