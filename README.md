# F10/F11/F18 owner's manual on NBT EVO (ID6) – without downgrading

**Author:** Haug530D · *Norsk versjon: [README.no.md](README.no.md)*

BMW never shipped NBT EVO in the F10/F11/F18 5 Series. If you retrofit one, the integrated owner's
manual ("Bruksanvisning"/"Owner's Handbook") shows the manual of whatever model the head unit is coded
as (usually F06/F12/F13), with that car's 3D model, equipment and steering side. Downgrading the
firmware is the usual "fix".

This project makes the **original F10/F11/F18 manual work on NBT EVO ID6 firmware**, and goes further:

- car chapters from the **F10/F11/F18 manual**, filtered offline for *your* car (model, I-Step from the
  production date, equipment, left/right-hand drive);
- **infotainment chapters from the head unit's own ID6 manual** (iDrive with touchpad, connections,
  Bluetooth, navigation, radio, audio, telephone, ConnectedDrive, CarPlay) – so the manual matches the
  screen you actually have, not CIC;
- working 3D overview hotspots, picture search (Bildesøk), keyword search (Stikkordsøk);
- tested in RAM on the bench first, then installed permanently by replacing a single file, with a
  verified backup and a one-command rollback.

Developed and verified on a 2010 F11 530d with an NBT EVO (Norwegian language). Other languages and
F10/F18 should work with the same method but are **not tested**.

> **No BMW content is included in this repository.** The manuals, images and firmware are BMW's
> copyrighted material. You build the result yourself from data you already have: the F10/F11 manual
> data from your own E-Sys/psdzdata, and the ID6 manual read from your own head unit.

## ⚠️ Disclaimer

Use entirely at your own risk. This requires root SSH access to the head unit. It is not approved by,
affiliated with or supported by BMW. The permanent step briefly remounts `/mnt/data` read-write; a
mistake there can leave the manual empty (the head unit itself keeps working – see *Rollback*). Never
kill `HmiMain3D`, the watchdog or the navigation loopback driver (`prefix=vstore`). A future head
unit software update may restore the original manual.

## How the head unit loads the manual (summary)

- `starter.cfg` runs `/opt/hmi/scripts/mount_iba_ece.sh`: it mounts
  `/mnt/data/iba.bmw/text-ece/iba_text.iso` on `/mnt/data/iba.bmw/swe1`, starts **`/bin/inflator`**
  on it (on-the-fly decompression of the stored files – without it every menu is dead), and creates
  the RAM link `ln -sP /mnt/data/iba.bmw /mnt/data/iba`. No checksum or signature is checked.
- `HmiMain3D -iba1=/mnt/data/iba/swe1/` reads `no.zip/config.xml`, which selects the manual folder by
  model code (category 1, e.g. F06 = 1360, F11 = 386).
- Every `<select>/<case>` in every content file is evaluated live against the head unit's own profile
  (model, I-Step, equipment codes). That is why an F06-coded EVO hides or shows the wrong things.
  The fix is to **evaluate the conditions offline for your car** and bake the result in.
- Category 7: `167` = left-hand drive, `176` = right-hand drive.
- 2D hotspots (`<dyngfx>`) cannot jump into a page that is split over several TOC entries, or into a
  page that is in no TOC. They work when they point to the chapter TOC (`.mml`). 3D hotspots do not
  have this limit.
- The menu has no table of contents: Overview tiles → TOC files → pages, plus picture search,
  keyword index and animations.

Details, function addresses in `HmiMain3D`, and the full test log (Norwegian): [docs/FINDINGS_no.md](docs/FINDINGS_no.md).

## Requirements

- PC with Windows PowerShell, Python 3.11+ (standard library only), OpenSSH client.
- Ethernet/SSH access to the head unit (`root@169.254.199.99`, jacinto; the scripts use Qnet to reach
  `hu-omap`). Old algorithms are needed: `-o HostKeyAlgorithms=+ssh-rsa -o MACs=+hmac-sha1`.
- F10/F11/F18 manual data (project `44062343_f10-f11-f18`) from your own psdzdata IBAD files.
- About 50 MB free on the head unit's RAM disk `/ramdisk/mm` for bench tests (it has ~44 MB; the
  scripts clean up first).

## Folder layout

The scripts default to `%USERPROFILE%\Desktop\IBA_Research`. Put `tools\`, `evo\` and `profiles\` there.

| Path | What |
|---|---|
| `tools/bmw_iba_extractor_v12.py`, `bmw_iba_converter_v10/11.py`, `bmw_iba_builder_v11/12/13.py` | Base: extract the F10/F11 manual from IBAD data, convert to the ID5/ID6 format and build the base ISO (v1.3) |
| `tools/prefilter.py`, `bmw_iba_builder_v15/18/19*.py` | Offline condition evaluation, 3D hotspots, hotspot fixes, fixed car profile (v1.9f) |
| `tools/prepare_id6.py`, `bmw_iba_builder_v20/21.py` | Merge the ID6 infotainment chapters from the head unit's own manual (v2.0/v2.1) |
| `tools/elfmap.py`, `adis.py` | Reverse-engineering helpers for `HmiMain3D` (ARM ELF) |
| `evo/evo_iba.ps1` + `iba_tool.sh` | Bench test in RAM: upload ISO, mount, start inflator, switch link. `-Restore` switches back |
| `evo/hent_id6.ps1`, `hent_bilder.ps1` | Read the ID6 manual and images from the head unit (read only) |
| `evo/evo_permanent.ps1` | Permanent install: `-Status`, `-Backup`, `-Install`, `-Swap`, `-Rollback` |
| `profiles/F11_530d_2010_equipment.tsv` | Example equipment profile (category, code, EVO value, value for the car) |

## Workflow

1. **Base ISO (v1.3).** Build it with the base tools from your F10/F11 IBAD data
   (`extractor_v12` → `converter_v10` → `converter_v11` → `builder_v11` → `builder_v12` → `builder_v13`).
   These stages come from the first phase of the project; read each script's `--help`.
2. **Read the head unit's profile.** `bmw_iba_builder_v18.py` builds a test ISO with a *PROFIL-TEST*
   page that shows JA/nei for every equipment code used. Load it with `evo\evo_iba.ps1` (head unit in
   English, then switch to your language), photograph the page.
3. **Make your car profile.** Copy `profiles/F11_530d_2010_equipment.tsv`, fill in column `EVO` from
   the probe and set `forslag_F11` (JA/nei) for your car's equipment (FA/SA codes). Empty = keep the
   EVO value.
4. **Build v1.9f** (car part) and test on the bench:
   `python tools\bmw_iba_builder_v19f.py --input <v1.3 iso> --profile <your tsv> --out F11_Builder_v19f`
   (add `--any-source` if your v1.3 ISO is not byte-identical to the reference). The ISO is written as
   `F11_TEST_iba_text_v19.iso` – rename it to `..._v19f.iso`.
5. **Fetch the ID6 manual** (read only): `evo\hent_id6.ps1`, then
   `python tools\prepare_id6.py docs --f11-iso F11_Builder_v19f\F11_TEST_iba_text_v19f.iso`,
   then `evo\hent_bilder.ps1` and `python tools\prepare_id6.py images`.
6. **Build v2.1** and bench test:
   `python tools\bmw_iba_builder_v21.py --input <v1.3 iso> --profile <your tsv> --out F11_Builder_v21`
   (rename the output to `..._v21.iso`), then
   `evo\evo_iba.ps1 -Iso F11_Builder_v21\F11_TEST_iba_text_v21.iso`. Optional: `-BootTest` mounts it
   exactly like the boot script (`mount -t udf`).
7. **Install permanently** when everything is verified:
   1. `evo\evo_permanent.ps1 -Backup` – downloads the original ISO (~1.3 GB) to `Backup_original\` with SHA256.
   2. `evo\evo_permanent.ps1 -Install` – opens `/mnt/data` read-write, uploads your ISO as
      `iba_text.iso.new`, downloads it again to verify, closes `/mnt/data`.
   3. The original ISO is mounted and cannot be renamed ("Resource busy"), so put the HMI on the RAM
      copy first: `evo\evo_iba.ps1 -Iso ...v21.iso`, then `evo\evo_permanent.ps1 -Swap` (re-verifies
      `.new`, stops the original inflator, unmounts it, renames `iba_text.iso` → `.orig` and
      `.new` → `iba_text.iso`, remounts `/mnt/data` read-only).
   4. Power-cycle. The head unit now loads your manual by itself at every boot.

### Rollback
`evo\evo_permanent.ps1 -Rollback` and power-cycle. The original stays on the head unit as
`iba_text.iso.orig` and on the PC in `Backup_original\`.

Every script asks before it writes anything, and states what it changes.

**Other cars:** `tools/hotspot_retarget_v19d.json` was generated for this car's profile. With another
profile, build v1.9 first and regenerate it: `python tools\gen_retarget.py <v19 iso> tools\hotspot_retarget_v19d.json hotspots.tsv`.

## Not done / known limits
- A true F10/F11 3D model does not exist in the firmware; the F06 model is shown with F06 hotspot
  coordinates. The F31 model can be shown only if a link is created before `HmiMain3D` starts
  (boot-time change, not included).
- Animations: BMW never made any for F10/F11; the ID6 ones are not added.
- Android Auto is not in the ID6 manual (2018 data).
- Only Norwegian, F11 Touring and one head unit tested.

## Credits
Research, testing and car: **Haug530D**. Analysis, scripts and documentation were developed with the
help of Claude (Anthropic). Thanks to the Norwegian *Bimmers* forum.

## License
Code and documentation: MIT (see [LICENSE](LICENSE)). BMW, the BMW manuals, images and firmware are
property of BMW AG and are **not** covered by this license and not included.
