# LaStBeRu: visual inspection, round 2

Marked images of the 697 cases of round 2 of the visual inspection of LaStBeRu v1.1. A case is two or more systems close to each other, which may be the same lens system. The inspectors look at the images and answer in a shared Google Sheet. No case of round 2 is joined before that.

The current images are in [`cutouts_delta20/`](cutouts_delta20): `case_NNNN.jpg`, with the number of the column `Case` in the sheet.

## How to read an image

| Mark | Meaning |
|---|---|
| Circles 1, 2, 3… | The systems of the case, with the same numbers as in the sheet |
| White dots | The arcs of a cluster, joined by its name in the MasterLens. They are one system, with its circle at one arc |
| White cross | The mean position of the systems: the position of the new system, if the case is joined |

The title gives the case, the survey, the width of the image and the number of systems. North is up and east is left.

## Where the cases come from

1. Records within 1″ of each other are one system. The arcs with the same cluster name in the MasterLens are also one system. This gives 32,288 systems.
2. `Duplicate_Finder.py`, by William Ramirez, finds the systems close to each other, with 20″ in both steps. A single system has a δ of 20″, so two of them are up to 40″ apart.
3. The cases already inspected in round 1 are marked in the sheet: 78 of the 697.

## Images

Each image shows the first survey with full colour among HSC, DES, DESI Legacy and SDSS, from the [Legacy Surveys viewer](https://www.legacysurvey.org/viewer). Case 381 is outside them and uses Pan-STARRS.

## Older files

These belong to earlier lists and are no longer used. The case numbers are different.

- `cutouts_683/`: 683 cases
- `cutouts_689/`: 689 cases
- `cutouts_final/`: 687 cases
- `cutouts_697/`, `tab_1_pairs.csv`, `tab_2_multiple.csv`, `tab_3_arcs.csv`: 697 groups
- `cutouts/`, `visual_inspection_round2_57_groups.csv`: 57 groups
