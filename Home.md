# JRawr User Guide

JRawr is a local browser application for **World of Warcraft: Wrath of the Lich King 3.3.5a**
gear theorycrafting and optimization. It is a Java 25 port of **Rawr v2.3.23.0** and includes all
20 WotLK class/spec models, the gear optimizer, the character editor and the comparison charts.

![JRawr Build editor](images/build-gear.png)

## Start here

| Page | What it covers |
|---|---|
| [[Getting Started]] | Downloading, running, Java, data locations, backups and upgrades |
| [[Build Editor]] | Character identity, gear, gems, enchants, talents, glyphs, buffs and advanced options |
| [[Charts]] | Item, upgrade, enchant, gem, talent, glyph, buff and stat comparisons |
| [[Optimizer]] | Gear, gem, enchant, talent, glyph and consumable searches, constraints and results |
| [[Tools and Data]] | Item filters, gemming templates, item costs, the item editor and item sources |
| [[Files and Import]] | New, open, save, export and Rawr XML import, including missing items |
| [[Settings and Appearance]] | Calculation settings, icon sources, optimizer performance and themes |
| [[Troubleshooting]] | Common launch, network, import, item and calculation problems |

## Quick start

1. Download the archive for your platform from
   [Releases](https://github.com/AdrianoBotti/JRawr/releases/latest).
2. Extract it.
3. Run `./jrawr.sh` on Linux or `jrawr.bat` on Windows.
4. Open <http://127.0.0.1:8080/>.

The Linux and Windows x64 archives include a Temurin JRE 25, so no separate Java installation is
needed. The universal archives require Java 25 on your machine.

## What you can do

- Create a character and choose one of the 20 class/spec models.
- Equip items by hand and compare every candidate with rating deltas.
- Socket gems, apply enchants, choose talents and glyphs, and toggle raid buffs.
- Optimize selected slots, gems, enchants, talents, glyphs and consumables.
- Import and export original Rawr character XML.
- Fetch missing items by ID, add custom items and maintain item pools.

## Important: local use only

JRawr is a single-user local tool. It has **no authentication, no TLS and no database**. Do not
expose it to untrusted networks. By default the launcher binds to `127.0.0.1`; leave it that way
unless you understand the risk.

## Version

This guide covers **JRawr 1.0.1** and was last verified on 2026-11-02. For project source,
releases and issue tracking, see the
[JRawr repository](https://github.com/AdrianoBotti/JRawr).
