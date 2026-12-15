# Duel Masters for OCTGN (original repository)

This is the original Duel Masters game definition for [OCTGN](https://www.octgn.net/), the free
online card table. It holds the plugin as it stood in January 2017: version 1.0.4.7, with sets up
to DMR-04 (Episode 1).

**The plugin is no longer developed here.** The version that OCTGN installs today is maintained at
[szefo09/dm-ocg-octgn](https://github.com/szefo09/dm-ocg-octgn). Go there for new sets, card
automation, bug reports and pull requests.

## Play Duel Masters on OCTGN

1. Install OCTGN from [octgn.net](https://www.octgn.net/) (Windows).
2. Open **Games Manager**, find **Duel Masters** in the game list and install it. OCTGN keeps it
   up to date from its game feed.
3. Add card images. Without them OCTGN draws a text proxy for each card, so the game is playable
   either way. Image packs are `.o8c` files: in Games Manager choose **Add Image Packs** and pick
   the file. See [Card images](#card-images) for where to get them.

You do not need anything from this repository to play.

## Where the plugin lives now

| Repository | Active | What it is |
|---|---|---|
| [naveed92/dm-ocg-octgn](https://github.com/naveed92/dm-ocg-octgn) (this one) | to January 2017 | The original definition: sets up to DMR-04, common card effects automated |
| [PranjalBishtNX/dm-ocg-octgn](https://github.com/PranjalBishtNX/dm-ocg-octgn) | 2017 to August 2020 | A fork of this repository with more sets, more automation and card images kept in the repository |
| [szefo09/dm-ocg-octgn](https://github.com/szefo09/dm-ocg-octgn) | November 2024 to now | The maintained plugin, based on the fork above. This is what OCTGN's game feed serves |

All three use the same OCTGN game id, `bb784fc6-fe21-4603-90d7-82c049908a74`, so they are one game
to OCTGN and only one can be installed at a time.

## Card images

- **Current plugin:** the maintained repository links its image packs from the game's page in
  OCTGN.
- **Sets DM-01 to DM-39 (2016 pack):** 3,196 images in one file,
  [DuelMasters-DM01-DM39-images.o8c](https://github.com/naveed92/dm-ocg-octgn/releases/download/image-pack-dm01-dm39/DuelMasters-DM01-DM39-images.o8c)
  (174 MB). In Games Manager choose **Add Image Packs** and pick the file. The pack is foldered
  for version 1.0.4.7, the version in this repository; details are on the
  [release page](https://github.com/naveed92/dm-ocg-octgn/releases/tag/image-pack-dm01-dm39).

## What is in this repository

```
dm-ocg-octgn/game/
  definition.xml     game definition (table, groups, card properties, actions)
  scripts/actions.py card automation (OCTGN Python API)
  Sets/              one folder per set, each with a set.xml card list
  proxy/             frames and layout for the generated text proxies
  documents/         banlist
```

It is kept as a record of the original plugin. Open issues and pull requests here are not being
worked on; please raise them at the maintained repository.

## Credits

Original authors: naveed92 (Light), ZeroVash, vokes and nitrox, with contributions from manveersk,
PranjalBisht, owaiskidd and HamzaS1412. Later work is credited in the repositories listed above.

## Disclaimer

This is an unofficial fan project. Duel Masters, its card names and its card art belong to their
owners, including Wizards of the Coast, Takara Tomy and Shogakukan. This project is not affiliated
with or endorsed by them.
