# Datasheet: PotatoCare v2 as used in this study

- Source: S. Islam, PotatoCare, Mendeley Data v2, doi:10.17632/7vm7xskfg4.2. Licence: CC BY 4.0.
- Images found: 3905. Unreadable or duplicate images removed: 46.
- Images used: 3859 in 3835 near-duplicate groups (pHash).
- Binary defect share: 79.1% defective.
- Missing data: no tabular fields; every image has one class label from its folder.
- Split: group-aware stratified 60/10/15/15 (train/val/calib/pool); 5 CV folds inside train+val.

## Raw classes (folder names) and their six-class mapping

| Raw folder | Images | Mapped to |
| --- | --- | --- |
| Black Scurf | 49 | Other Defect |
| Blackleg | 60 | Other Defect |
| Blackspot Bruising | 770 | Blackspot Bruising |
| Brown Rot | 105 | Other Defect |
| Common Scab | 60 | Common Scab |
| Dry Rot | 1355 | Dry Rot |
| Healthy Potatoes | 815 | Healthy |
| Miscellaneous | 74 | Other Defect |
| Pink Rot | 57 | Other Defect |
| Soft Rot | 560 | Soft Rot |

## Six classes by split

| class6             |   train |   val |   calib |   pool |   total |
|:-------------------|--------:|------:|--------:|-------:|--------:|
| Blackspot Bruising |     465 |    76 |     113 |    116 |     770 |
| Common Scab        |      25 |     5 |       9 |      8 |      47 |
| Dry Rot            |     814 |   132 |     200 |    201 |    1347 |
| Healthy            |     478 |    87 |     123 |    120 |     808 |
| Other Defect       |     199 |    33 |      51 |     46 |     329 |
| Soft Rot           |     333 |    57 |      84 |     84 |     558 |
| total              |    2314 |   390 |     580 |    575 |    3859 |

## Class balance (% of images)

| class6             |   proportion |
|:-------------------|-------------:|
| Dry Rot            |         34.9 |
| Healthy            |         20.9 |
| Blackspot Bruising |         20   |
| Soft Rot           |         14.5 |
| Other Defect       |          8.5 |
| Common Scab        |          1.2 |