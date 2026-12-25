# Manual: Counter instruments

← [Manual and Artifacts](INDEX.md) · [Repo README](../../README.md)

## Purpose

This repository describes 6 frequency, period and interval counters for the APK.audio bench. It holds their panel, their records and their command specifications.

## Before you start

- You need a running APK.audio system with the VISA plugin.
- The frequency counter must be reachable over LAN, GPIB, USB or serial.
- Command tables in this family: none.
- Without a table, the panel only shows data.

## Install and start

The family is data. You do not start it on its own.

1. Clone the parent repository with its submodules.
2. Keep this folder at `INSTRUMENT.Counter/` below the parent.
3. Start the APK.audio stacks that copy the instrument library.
4. Open the OS in a browser.

The node image and the OS API image hold a copy of the library. A change shows only after you build those images again.

## Operate

1. Find the counter in the OS Instruments tab or the Discovery Engine page.
2. Open its touch panel.
3. Read the identity fields: model, maker, serial number and firmware.
4. Read the REACHABLE lamp before you trust the other fields.

## Screen description

The panel shows ten read-only fields. It has no control that sends a command.

![The 53131A panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.](../%F0%9F%93%B8Shots/panel-53131A.png)

*The 53131A panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.*

The red NO BUS mark and the TEMPLATE mark show that the page sends nothing.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The panel has no knob or button | No counter model has a `.komand` table | Send raw SCPI through `POST /api/instrument/send`, or write a table |
| The panel does not appear | The node holds an older copy of the library | Build the node image again |
| A new panel edit disappears | The panels are generated from the BIM library | Edit the BIM part, then run the panel generator |

## Limits

- No Counter model has a `.komand` table.
- The commands on each SDK page come from the family baseline, not from a manual check of each model.
- The baseline rows carry no `unverified` mark. That does not prove that an instrument answered them.
