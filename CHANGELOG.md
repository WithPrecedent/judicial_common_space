# Changelog

All notable changes to this project will be documented in this file.

<!-- insertion marker -->

## Unreleased

## 0.1.1 - 2026-12-19

* Compared Boyd's score of a judge appointed to a district court more than
  once with the judge's last appointment, which is the one Boyd scores
  (James Allred's of 1949 and John Feikens's of 1970), instead of the first,
  and gave that appointment the published score with `--use-published`
* Corrected the README's explanations of James Allred's, John Nalbandian's,
  and Carl McGowan's published scores and of what `--senators date` changes,
  and updated its counts

## 0.1.0 - 2026-10-22

* Computed the Judicial Common Space score of every appointment of a federal
  judge who served since 1953 (the first year of Epstein et al.'s study),
  from the Federal Judicial Center's
  Biographical Directory, Voteview's DW-NOMINATE scores, the dates of
  senators' service, and the Martin-Quinn scores
* Saved the scores in a spreadsheet with both of the center's numbers for
  each judge (`nid` and `jid`)
* Checked the scores against the published JCS scores of circuit judges and
  justices and Christina Boyd's scores of district judges
* Added the `judicial-common-space` command
* Found the home states of circuit judges whose careers show none from their
  duty stations in Wikipedia's articles on the courts of appeals, and added
  the `duty_station` column
* Added `--use-published`, which uses Epstein et al.'s or Boyd's score where
  it differs from the computed one by more than 0.05 (`--published-threshold`),
  and the `computed_jcs` and `jcs_source` columns
* Explained every score that differs from the published ones by more than
  0.05 in the README
* Removed private names from the modules' documentation
* Added citations to Boyd, Epstein et al., and Giles et al. and a
  `CITATION.cff`
