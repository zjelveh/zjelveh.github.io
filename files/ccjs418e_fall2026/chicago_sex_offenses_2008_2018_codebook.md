# Codebook: Chicago Sexual Offenses and Offenses Involving Children, 2008–2018

**File:** `chicago_sex_offenses_2008_2018.csv` · 57,510 rows · 10 columns

```python
import pandas as pd

url = 'https://raw.githubusercontent.com/zjelveh/zjelveh.github.io/refs/heads/master/files/ccjs418e_fall2026/chicago_sex_offenses_2008_2018.csv'
offenses = pd.read_csv(filepath_or_buffer=url)
```

**One row represents one reported crime incident** in Chicago from 2008 through 2018 in four police categories: `CRIM SEXUAL ASSAULT`, `CRIMINAL SEXUAL ASSAULT`, `SEX OFFENSE`, and `OFFENSE INVOLVING CHILDREN`. Each year has 4,935 to 5,756 rows.

**Source:** City of Chicago Data Portal, [Crimes – 2001 to Present](https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-Present/ijzp-q8t2), downloaded December 3, 2026. The file keeps 10 of the portal's 22 columns and leaves out addresses. The city notes that classifications come from preliminary information and can change after investigation.

## Columns

| Column | Meaning | Example |
|---|---|---|
| `date` | When the incident occurred | `2013-01-02 22:00:00` |
| `year` | Year of `date` | `2013` |
| `iucr` | Illinois Uniform Crime Reporting code | `266` |
| `primary_type` | Offense category | `CRIM SEXUAL ASSAULT` |
| `description` | Offense within the category | `PREDATORY` |
| `location_description` | Type of place | `RESIDENCE` |
| `arrest` | `True` if an arrest was made | `False` |
| `domestic` | `True` if the incident was domestic-related | `False` |
| `district` | Police district | `6` |
| `community_area` | Community area, 1–77; `0` means unknown | `44` |

`date` loads as text; convert it with `pd.to_datetime()`. `iucr` loads as a number, so the city's code `0266` appears as `266`.

## Things to Know

- **Criminal sexual assault has two names.** `CRIM SEXUAL ASSAULT` and `CRIMINAL SEXUAL ASSAULT` both appear in every year, so keep both with `.isin()`.
- **Some descriptions have two spellings**, such as `AGGRAVATED: HANDGUN` and `AGGRAVATED - HANDGUN`. Run `value_counts()` on `description` and include both versions.
- **The file has no victim ages.** Child victims show up in two ways: `PREDATORY` criminal sexual assault, which means a victim under 13, and sexual assault of a child by a family member, which is filed under `OFFENSE INVOLVING CHILDREN`. Count them together. In 2017, predatory cases fell from 202 to 139 while family-member cases rose from 267 to 312, and the combined count barely changed, so some cases appear to have moved from one label to the other.

  ```python
  child = ['PREDATORY', 'AGG SEX ASSLT OF CHILD FAM MBR', 'SEX ASSLT OF CHILD BY FAM MBR',
           'AGGRAVATED SEXUAL ASSAULT OF CHILD BY FAMILY MEMBER', 'SEXUAL ASSAULT OF CHILD BY FAMILY MEMBER']
  child_cases = offenses[offenses['description'].isin(values=child)]
  ```

- **`OFFENSE INVOLVING CHILDREN` also includes** child abuse, endangerment, and abduction. Filter on `description` to keep the offenses you want.
- **12% of incidents are dated the 1st of the month**, many because the exact date is unknown. Counts by year are not affected.
