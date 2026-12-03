# Codebook: Chicago Sexual Offenses and Offenses Involving Children, 2008–2018

**File:** `chicago_sex_offenses_2008_2018.csv` · 57,510 rows · 10 columns · 6 MB

```python
import pandas as pd

url = 'https://raw.githubusercontent.com/zjelveh/zjelveh.github.io/refs/heads/master/files/ccjs418e_fall2026/chicago_sex_offenses_2008_2018.csv'
offenses = pd.read_csv(filepath_or_buffer=url)
```

## About the Data

**One row represents one reported crime incident.** The file holds every incident dated January 1, 2008, through December 31, 2018, in four of the Chicago Police Department's offense categories: criminal sexual assault (under both of the names the city uses), sex offense, and offense involving children.

| Year | Rows | Year | Rows |
|---|---|---|---|
| 2008 | 5,756 | 2014 | 5,018 |
| 2009 | 5,362 | 2015 | 5,080 |
| 2010 | 5,204 | 2016 | 5,258 |
| 2011 | 5,088 | 2017 | 5,278 |
| 2012 | 4,935 | 2018 | 5,566 |
| 2013 | 4,965 | | |

- **Source:** City of Chicago Data Portal, [Crimes – 2001 to Present](https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-Present/ijzp-q8t2), published by the Chicago Police Department. Downloaded December 3, 2026.
- **What the city includes:** reported incidents of crime, drawn from the department's CLEAR records system. Addresses are rounded to the block to protect victims' privacy, and this file leaves addresses out.
- **The city's caution:** classifications come from preliminary information and can change after investigation. The department warns against treating the records as an exact measure of change over time. A comparison across years describes recorded incidents, which reflect both crime and reporting.

## How This File Was Prepared

- Selected incidents dated 2008 through 2018 whose `primary_type` is `CRIM SEXUAL ASSAULT`, `CRIMINAL SEXUAL ASSAULT`, `SEX OFFENSE`, or `OFFENSE INVOLVING CHILDREN`.
- Kept 10 of the portal's 22 columns. The portal's other columns include the case number, block address, beat, ward, FBI code, and map coordinates; the full records are on the portal.
- Stored `district` and `community_area` as whole numbers and wrote `0` in blank cells, as in the course's other Chicago file.
- Sorted rows by `date`.

## Columns

| Column | Type | Meaning | Example |
|---|---|---|---|
| `date` | text (date and time) | When the incident occurred; sometimes a best estimate | `2013-01-02 22:00:00` |
| `year` | number | Year of `date` | `2013` |
| `iucr` | number | Illinois Uniform Crime Reporting code, the most detailed offense code | `266` |
| `primary_type` | text | Offense category (4 categories, table below) | `CRIM SEXUAL ASSAULT` |
| `description` | text | The offense within the category | `PREDATORY` |
| `location_description` | text | Type of place | `RESIDENCE` |
| `arrest` | True/False | `True` if an arrest was made | `False` |
| `domestic` | True/False | `True` if the incident was domestic-related under the Illinois Domestic Violence Act | `False` |
| `district` | number | Police district (22 districts) | `6` |
| `community_area` | number | Community area, 1–77; `0` means unknown | `44` |

`date` loads as text. Convert it with `pd.to_datetime()`, then extract the year, month, or day of the month with `.dt.year`, `.dt.month`, or `.dt.day`.

`iucr` loads as a number, so the city's code `0266` appears as `266`.

## Offense Categories

| `primary_type` | Rows | Most common `description` values |
|---|---|---|
| `CRIM SEXUAL ASSAULT` | 15,148 | NON-AGGRAVATED, AGGRAVATED: OTHER, PREDATORY, AGGRAVATED: HANDGUN |
| `CRIMINAL SEXUAL ASSAULT` | 1,656 | NON-AGGRAVATED, PREDATORY, AGGRAVATED - OTHER, AGGRAVATED - HANDGUN |
| `SEX OFFENSE` | 12,720 | CRIMINAL SEXUAL ABUSE, PUBLIC INDECENCY, AGG CRIMINAL SEXUAL ABUSE, SEXUAL EXPLOITATION OF A CHILD |
| `OFFENSE INVOLVING CHILDREN` | 27,986 | CHILD ABUSE, OTHER OFFENSE, ENDANGERING LIFE/HEALTH CHILD, CHILD ABDUCTION, and sexual assault or abuse of a child by a family member |

The full list of IUCR codes, with the description of each, is on the [city portal](https://data.cityofchicago.org/d/c7ck-438e).

## Things to Know

- **Criminal sexual assault has two names.** Records use `CRIM SEXUAL ASSAULT` or `CRIMINAL SEXUAL ASSAULT`, and both names appear in every year. In 2013, for example, 1,247 rows use the first name and 114 use the second. To count sexual assaults across years, keep both:

  ```python
  offenses[offenses['primary_type'].isin(values=['CRIM SEXUAL ASSAULT', 'CRIMINAL SEXUAL ASSAULT'])]
  ```

- **Some descriptions have two spellings too.** The sexual assault descriptions appear in forms like `AGGRAVATED: HANDGUN` and `AGGRAVATED - HANDGUN`. `PREDATORY` and `NON-AGGRAVATED` are spelled the same under both names. The family-member offenses have a short and a long form:

  | Short form | Long form |
  |---|---|
  | `AGG SEX ASSLT OF CHILD FAM MBR` | `AGGRAVATED SEXUAL ASSAULT OF CHILD BY FAMILY MEMBER` |
  | `SEX ASSLT OF CHILD BY FAM MBR` | `SEXUAL ASSAULT OF CHILD BY FAMILY MEMBER` |
  | `AGG CRIM SEX ABUSE FAM MEMBER` | `AGGRAVATED CRIMINAL SEXUAL ABUSE BY FAMILY MEMBER` |
  | `CRIM SEX ABUSE BY FAM MEMBER` | `CRIMINAL SEXUAL ABUSE BY FAMILY MEMBER` |

- **The file has no victim ages.** Two kinds of records identify child victims. `PREDATORY` criminal sexual assault (IUCR `0266`) is the Illinois offense of predatory criminal sexual assault of a child, which requires a victim under 13. Sexual assault and abuse of a child by a family member are filed under `OFFENSE INVOLVING CHILDREN`, not under criminal sexual assault.
- **`OFFENSE INVOLVING CHILDREN` is broader than sexual offenses.** Most of its rows are child abuse, endangerment, or abduction. Filter on `description` to keep the offenses you want.
- **Unknown places.** 223 rows have `0` for `community_area`. Districts 31 (16 rows), 61 (210 rows), and 0 (3 rows) fall outside the 22 standard districts.
- **Rounded dates.** 12.4% of incidents are dated the 1st of the month and 9.7% are timed at exactly midnight, far more than other days and minutes. Many of these record an unknown date or time. Counts by year are not affected; counts by day of the month are.
- **Domestic and arrest shares.** 50.8% of incidents are marked domestic, and 18.8% have an arrest.
