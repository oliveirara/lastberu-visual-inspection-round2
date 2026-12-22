# LaStBeRu: visual inspection, round 2

Marked cutouts of the 697 candidate duplicate groups found by `Duplicate_Finder.py` (20″) on LaStBeRu v1.1 (33,813 systems, `slcomp-dev` commit `b986e26`). In this version only records within 1″ of each other are joined automatically, plus the 108 groups of round 1.

| Table | Groups | Content |
|---|---:|---|
| [`tab_1_pairs.csv`](tab_1_pairs.csv) | 506 | two systems |
| [`tab_2_multiple.csv`](tab_2_multiple.csv) | 28 | three or more systems |
| [`tab_3_arcs.csv`](tab_3_arcs.csv) | 163 | with images or arcs of the MasterLens |

The images are in `cutouts_697/group_NNNN.jpg`, one per `Group` of the tables. The circles 1, 2, 3… are the systems listed under the same numbers in `JNAMEs`. The white cross is the mean of their positions (`Mean_RA`, `Mean_DEC`). Each image shows the first survey with full colour among HSC, DES, DESI Legacy and SDSS, from the [Legacy Surveys viewer](https://www.legacysurvey.org/viewer), or Pan-STARRS for the two groups outside them (438 and 681). Groups 571 and 578 have a single band in every survey.

The list comes from our own run of the script and is to be confirmed with the run of William Ramirez.

## Earlier list (57 groups, superseded)

`cutouts/` and `visual_inspection_round2_57_groups.csv` belong to the previous v1.1 (30,741 systems, commit `b4cf48b`), which still joined records with other automatic rules. They stay here because the first spreadsheet links to them.
