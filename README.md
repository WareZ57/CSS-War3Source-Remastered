# War3Source (W3S) #

**Requires** Metamod:Source 1.12 and SourceMod: 1.12 or later on the 32-bit server, the 64-bit SourceMod 1.13 on the
64-bit server.

> **This version is updated for SourceMod 1.12 and Counter-Strike: Source as of 2025.** The upstream code no
> longer compiled with current SourceMod; it now does, several gameplay bugs are fixed and XP is saved with
> SQLite out of the box. See [CHANGELOG.md](CHANGELOG.md) and [INSTALLATION.md](INSTALLATION.md).
>
> **Install:** download `War3Source-CSS-SM1.12.zip` (32-bit server) or `War3Source-CSS-SM1.13-x64.zip` (64-bit
> server) from the [latest release](https://github.com/WareZ57/CSS-War3Source-Remastered/releases/latest) and drop
> its content into your server's `cstrike` folder (Metamod:Source 1.12 and SourceMod 1.12 or later required, the
> 64-bit SourceMod 1.13 on the 64-bit server).
>
> **Game update of December 15, 2026:** checked on the updated game, on the 32-bit server and on Valve's new 64-bit
> server. On the 32-bit server, SourceMod's gamedata must be up to date for that update, see
> [INSTALLATION.md](INSTALLATION.md#requirements).
>
> War3Source was created by Anthony Iacono ("pimpinjuice"), then led by Yi (Derek) Luo ("Ownz", DarkEnergy) and the
> War3Source community (see below); their history is kept in this repository.

War3Source  brings the Warcraft 3 leveling style and races into the game.
It is originally based on the amxmodx (AMX) version War3FT.

Each standard race has total of 16 levels, made up of 3 skills and 1 ultimate 
where each skill/ultimate can be leveled 4 times for a total of 16 levels.

War3Source features a modular design where races can be coded independently and loaded into the main plugin.
Independent plugins (Addons) can be created to complement or change aspects War3Source.

There are also items in W3S as there are in all Warcraft mods.

War3Source is written in SourcePawn under the SourceMod extension.

War3Source is not WCS (warcraft-source), and we ask that you do not call it 
or refer to it as WCS (or even just "warcraft source") for any reason. 
W3S and WCS are similar such as they can feature the same races and they bring forth the same style of gameplay, 
but they are two completely different projects.

War3Source offers unbeatable performance and quality under SourcePawn and involves much more interaction between races.
Procedural programming language easily allows for complex data interactions and pseudo-object oriented approach.
Many subsystems are available to the coder that EventScripts does not offer, such as:
A Cooldown System which simplifies skills and ultimate cooldowns
A buff/debuff system where races are expected to respect other race's buffs and debuffs, resolves conflicts between races.
A Aura tracking system which simplifies the coding and application of Auras.
An internal event system for inter-plugin communication.

W3S came first to the source engine, WCS came later and matured faster under the nature of ES/Python prototyping 
languages, but reached its limit in performance and features compared to W3S. 

The mod was originally founded by Anthony Iacono (AKA "pimpinjuice") who passed it on to Yi (Derek) Luo AKA Ownage | Ownz (DarkEnergy) who then
passed it on to the community. To see a list of contributors since we've moved to Github check https://github.com/War3Source/War3Source/contributors