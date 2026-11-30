---
title: Mobs left out after you stand still
description: "How the Clean Up Mobs When Standing Still setting keeps despawned mobs out of a download once you stay in one place: when it acts, what it can lose, and the servers it does not suit."
---

Stand at a farm for an hour while a download runs, and the server despawns mob after mob around you. Your client is told only that each one left view, the same as a mob that walked away. Without help the download would keep every one of them, and the saved world would fill up with mobs that are long gone. Why a mob you kill or scoop into a bucket can still be in the copy is covered in [a mob or item that vanishes can stay in the copy](/concepts/wrong-contents/#a-mob-or-item-that-vanishes-can-stay-in-the-copy).

The setting **"Clean Up Mobs When Standing Still"** deals with the despawned ones. It sits in the Mobs section of the Download tab in the settings screen, and it is on by default. In the config file it is `cleanUpMobsWhenStill`.

Once you have stayed within 8 blocks of one spot for about 90 seconds, everyday mobs that go out of view are left out of the download. Exactly when the wait starts again, which mobs are always kept, and when the setting does nothing are listed in [Download settings](/reference/config/download/#clean-up-mobs-when-standing-still).

## Right after you join, respawn, or change dimension

Right after you join a server, respawn, or change dimension, the game briefly uses a stand-in position until the server sends your real one. The spot the wait counts from can then be up to 8 blocks from you, so you can walk up to 16 blocks in one direction before the wait starts again.

## When a mob is left out

A mob is not left out the moment it goes out of view. The download waits about five seconds at full speed first. Walk out of the 8 blocks inside that time and the mob stays in the download.

## What it can lose

A mob that is still alive also leaves view, and the setting cannot tell it from one that despawned. These are left out too:

- A mob that wandered past the distance the server shows mobs at and lives on out there. How far a server sends entities is covered in [how coverage is measured](/concepts/coverage-measurement/#why-entity-coverage-lags-terrain). Many servers show mobs nearer than they despawn them, and the mobs that cross that gap most are fliers and swimmers: Bats, Ghasts, Phantoms, Squid, and fish. Your render distance under 8 chunks widens the gap. On servers at 1.20.1 and older it is the server's view distance under 8 that does.
- A mob at the very edge of view, the first time the server hides it. Once it has been hidden and shown again while you stayed, it is kept.
- Mobs at the far edge of view when you take a few steps inside the 8 blocks, or when you leave slowly by sneaking, swimming, or climbing.
- Mobs the server keeps for a reason your client cannot see. A Piglin with stowed gold, a swamp hut's Witch, and a raid's Pillagers are left out like any other mob of their kind.
- Mobs a server plugin hides from you, for example behind walls.

## Servers that hide mobs

On a server that hides mobs from players, the setting drops live mobs as readily as despawned ones. With the setting off, a download keeps every mob you saw, and the despawned ones stay in the save with them.
