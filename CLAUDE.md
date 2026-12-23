# silica-np-synthesis: session guide

Read this first in every session, and update it when the status changes. Status as of 2026-12-22, from the repository itself.

## What this is

Working repository for Stöber silica nanoparticle synthesis on Science Jubilee with syringe tools, X-ray scattering and optimization rounds. Main author: Brenden Pelkie. The published mesoporous part is in [automated-mesoporous-silica](https://github.com/pozzo-research-group/automated-mesoporous-silica).

## Objectives

The folders show closed-loop optimization towards target particles, for example 80 nm. Next steps are not written down in this repository. **Ask Lilo Pozzo or the maintainer before starting new work.**

## Status

- Last change 2025-06-10. It looks dormant: confirm before building on it.

## Where things are

| Folder | Contents |
|---|---|
| `OptimizationRound1/`, `OptimizationRound2/` | Campaigns by date: notebooks, sample tables, distance scores |
| `ReproducibilityTesting/` | Repeat runs |
| `APS/`, `APS_data_analysis/`, `mesoporous/` | Beamtime March 2025 and analysis |
| `subtracted_data_kiran/` | Subtracted scattering data |
| `stober_synthesis_utils.py`, `usaxs_utils.py` | Shared code |

## Working here

Install [science-jubilee](https://github.com/machineagency/science-jubilee) in the same environment. The clone is about 1 GB.

## Known gaps

- The README is only a title.
- Large data is stored in Git. Do not add more.
- No environment file.

## Rules

- **Never move a real robot without a clear go-ahead for that run.** Test in simulation first. The person at the machine starts it, with a hand near the emergency stop.
- Never invent offsets, calibration values or concentrations. They are measured at the machine.
- Changes go through a branch and a pull request. The maintainer decides what is merged.
- Follow the group's [repository guide](https://github.com/pozzo-research-group/.github/blob/main/REPOSITORY_GUIDE.md). No passwords, raw data or large files.
