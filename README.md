# <img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/4ea83beb-2f13-4ff6-b82b-a327a2e3cb63" /> Land of Despair – an add-on for Redshift's *Legacy*

<div align="center">
<img width="800" height="480" alt="image" src="https://github.com/user-attachments/assets/dfb78bed-402f-436b-80d8-016632ab92e3" />
</div>

**Land of Despair** is a fan-made adventure add-on for **Legacy**, the first-person
party RPG / dungeon crawler for handhelds by the Hungarian studio
[Redshift](http://www.redshift.hu). It was created in 2006 by me (former Starfish Design & Gamestudio) and sold through Handango and ClickGamer for
Palm OS, Windows Mobile (Pocket PC) and Symbian.

After almost twenty years it turned up again in the depths of an old hard drive,
so here it is, preserved.

<div align="center">
<img width="480" height="185" alt="image" src="https://github.com/user-attachments/assets/518be289-c514-44cf-b8c9-213a6438f68b" />
</div>

## The adventure

> *A cursed kingdom full of quests, enemies and wealth.*

The story takes place in a world parallel to the world of Legacy: a cursed kingdom
with evil emperors, tricky mazes, powerful quests and dark worlds.

- **12 levels**
- **10 quests**. Many quests and their solutions are spread across several levels.
- **2 difficulty levels**, depending on where you enter the kingdom: through the
  **Town of Decrantes** or through **Grendelmoore**
- Enemies range from **level 1/8 to 7/25**, so you need a well-trained party.

## Versions

| Version | Date | Where |
|---|---|---|
| 1.0 | July 2006 | Only the trial survives: `trial/LoD_Trial (2006).*` |
| 1.1, 1.2 | 2006 | Lost |
| 1.3 | 6 August 2006 | Full version in `full/`, trial in `trial/LoD_Trial.*` |
| **1.4** | 2026 | [Releases](https://github.com/Andiweli/LoD-Legacy-Redshift/releases): 1.3 cleaned up with the Legacy Editor |

The full version in `full/` is **1.3**. Its first map is byte-identical to the
one in the 1.3 trial. It was built two hours after that trial, and it was
still the version on the website in 2008. The files themselves carry no
release number, because their internal version fields were never raised.

| | |
|---|---|
| Palm database | name `Despair`, type `maps`, creator `Lega` (Legacy), 80 records |

All three full-version packages contain the same map data. The Pocket PC `.cab`
contains a byte-identical copy of `LoD_Full.pdb`.

## Files

### `full/`: full version 1.3

| File | Platform |
|---|---|
| `LoD_Full.pdb` | Palm OS |
| `LoD_Full.cab` | Windows Mobile / Pocket PC (Windows CE 3.0–5.0, e.g. WM 2003/SE) |
| `LoD_Full.sis` | Symbian (S60 / S80 / UIQ) |

### `trial/`: demo versions

| File | Description |
|---|---|
| `LoD_Trial.pdb` / `.cab` / `.SIS` | Trial of version 1.3 (6 August 2006, first map only) |
| `LoD_Trial (2006).pdb` / `.cab` / `.SIS` | Trial of version 1.0 (20 July 2006, five maps, earlier map layout) |

## Installation

Land of Despair is an add-on. **You need Redshift's *Legacy* installed** on the
same device. The add-on contains no game engine of its own.

- **Palm OS**: install `LoD_Full.pdb` with HotSync (or any other way of copying
  a `.pdb` to the device), next to Legacy.
- **Windows Mobile / Pocket PC**: run `LoD_Full.cab` on the device. It installs
  `LoD.pdb` into the `\Redshift Legacy` folder.
- **Symbian (S60 / S80 / UIQ)**: install `LoD_Full.sis` on the phone.

Legacy's Windows PC version reads the same `.pdb` data files, so the add-on may
also work there. This is untested.

## History

Land of Despair was planned as the first part of the **Land of Despair
Chronicles**. A second part, ***Land of Despair: Legend of Risa***, continued the
story and was also entered through the Town of Decrantes. Its files have not
(yet) been found.

The original website `landofdespair.net` and the studio site
`starfishdesign.at` are no longer online.

## License

The **Land of Despair add-on** (map data and add-on packages) © 2006–2007
Andiweli / Starfish Design & Gamestudio is licensed under
[Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](LICENSE).

**Legacy**, its game engine, graphics, characters, the Legacy name and the
Redshift logo are © 2004–2007 Redshift and are **not** covered by this license.
The screenshots show Legacy's interface and artwork and are included for
documentation only.
