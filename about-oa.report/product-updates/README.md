---
description: >-
  This page lists notable changes to OA.Report as they’re released, newest
  first, including any change that affects your figures.
---

# Product updates

{% updates format="full" %}
{% update date="2026-12-08" tags="changed" %}
## More reliable Europe PMC updates, and faster data processing

More works in OA.Report now show their Europe PMC full text and license, and that information is less likely to drop out temporarily thanks to improving how Europe PMC is called. This should keep Europe PMC information more consistent with other sources and lets all data be processed faster.
{% endupdate %}

{% update date="2026-12-08" tags="changed" %}
## More reliable Crossref updates

Works now keep their Crossref data when Crossref is unavailable, which should reduce occurrences of works entering, leaving and re-entering reports.
{% endupdate %}

{% update date="2026-12-08" tags="changed" %}
## Newer OpenAlex data improves open access, license and author information

OA.Report now uses more recent OpenAlex data, including its improvements to Open Access locations, licenses, authors, affiliations, and record types. As a result, records are slightly more open on average, and journal article counts fall by about 1% because conference abstracts, data papers, and corrections are now categorized separately.
{% endupdate %}

{% update date="2026-12-08" tags="changed" %}
## OA.Report moves to upgraded infrastructure

OA.Report now runs on OA.Works' upgraded backend infrastructure provides stronger data protection, faster loading, and enables quicker delivery of data quality improvements and new features. For example, reports load 30% faster, and backups introduced after this year's data loss, which previously covered only OA.Report, now cover all our data.
{% endupdate %}

{% if visitor.claims.unsigned.org === "gates-foundation" %}
{% update date="2026-12-08" tags="changed,gates-foundation" %}
## Journal articles previously mischaracterized as preprints now corrected

The affected works are recent articles that OpenAlex previously listed as preprints. The 2026 preprint count falls by about 1% as a result, and those works now appear in Gates' journal article figures.
{% endupdate %}

{% update date="2026-12-08" tags="changed,gates-foundation" %}
## Some preprints show their journal article's date

Due to OpenAlex's merging of preprints and journal articles, and the way this appears in Unpaywall, some preprints take their journal article's publication date and data availability statement (DAS). This raises the 2025 preprint count by about 2%, and the share of preprints with a DAS across all years by 1.5%.
{% endupdate %}
{% endif %}

{% if visitor.claims.unsigned.org === "wellcome" %}
{% update date="2026-12-08" tags="changed,wellcome-trust" %}
## Wellcome Open Research articles now counted as journal articles

About 2,800 Wellcome Open Research articles, along with other journal articles that OpenAlex previously listed as preprints, move from Wellcome's preprint figures to journal article figures, so journal articles rise by about 3% in 2025 and about 1.5% in 2026. Across all years, the share of journal articles with a data availability statement rises by around 1%.
{% endupdate %}

{% update date="2026-12-07" tags="changed,wellcome-trust" %}
## Post publication check actions start from August 21, 2026

Actions for the post publication check now only include articles published on or after August 21, 2026, as requested by Wellcome. Previously, all articles published in 2026 were included. This reduces the list from around 1,000 to around 230 articles.
{% endupdate %}

{% update date="2026-11-18" tags="fixed,wellcome-trust" %}
## \~3400 false positives removed

Removed \~3400 works wrongly included in mid October. Works were included over the past ten years, and had little (<1%) to no impact on aggregate figures.
{% endupdate %}

{% update date="2026-11-17" tags="added,wellcome-trust" %}
## OA.Report fully configured to support post publication check

OA.Report has been fully configured to send and track actions for the post publication check.
{% endupdate %}

{% update date="2026-11-16" tags="wellcome-trust,added" %}
## 17,000 works re-added

Adding \~17,0000 works previously excluded due to concerns about high rates of false positives in Europe PMC data. This batch contains works we have high confidence are funded by Wellcome including based on Crossref metadata, mentions of Wellcome in acknowledgement statements, and excludes works where we can see the Grant ID Europe PMC provided is attributed to other funders in other sources.

This may cause other figures to vary for a few days while other processes catch up.
{% endupdate %}
{% endif %}

{% update date="2026-11-16" tags="changed" %}
## Explore breakdown tables can be sorted at larger sizes

<figure><img src="../../.gitbook/assets/CleanShot 2026-11-15 at 21.45.57.gif" alt=""><figcaption></figcaption></figure>

Explore breakdown tables (i.e., aggregate tables such as by subject, journal, or year; not article-level ones) of any size can now be sorted, up from the previous limit of 2,000 rows. The one exception is percentage columns in tables of over 40,000 rows, which currently only affects the largest author tables; however, switching to the Count view enables their sorting.

Rows with the same value now stay in the order of the previously selected sort.
{% endupdate %}

{% if visitor.claims.unsigned.org === "michael-j-fox-foundation" %}
{% update date="2026-11-04" tags="added,michael-j.-fox-foundation" %}
## Open Access preprint figure added to Insights

<figure><img src="../../.gitbook/assets/CleanShot 2026-11-15 at 21.42.29@2x.png" alt=""><figcaption></figcaption></figure>
{% endupdate %}
{% endif %}

{% update date="2026-11-04" tags="changed" %}
## Data availability statement figures account for review time

<figure><img src="../../.gitbook/assets/CleanShot 2026-10-28 at 19.53.43.gif" alt=""><figcaption></figcaption></figure>

Data availability statement (DAS) Insight card percentages now account for the roughly six months it takes to review DAS. For date ranges that include the last six months, figures are projected from earlier publications that have had time to be reviewed.

For example, in late October 2026, viewing 2026 gives a projection based on publications from January to April 2026.
{% endupdate %}

{% if visitor.claims.unsigned.org === "gates-foundation" %}
{% update date="2026-11-03" tags="fixed,gates-foundation" %}
## VeriXiv preprints deduplicated

150 VeriXiv preprints have been removed where a more recent version of the same preprint existed. Each VeriXiv preprint is now counted once.
{% endupdate %}
{% endif %}

{% if visitor.claims.unsigned.org === "michael-j-fox-foundation" %}
{% update date="2026-10-28" tags="changed,michael-j.-fox-foundation" %}
## Grant ID update

Grant ID information has been improved across all exported data: 233 new grant IDs were added, and 666 records now have a recognized grant ID, more than double the total. This increases policy coverage by approximately 50%.
{% endupdate %}
{% endif %}
{% endupdates %}

{% updates format="full" %}
{% update date="2026-10-06" tags="added,removed" %}
## Explore breakdown tables can be sorted by any column

<figure><img src="../../.gitbook/assets/CleanShot 2026-10-27 at 23.30.49.gif" alt=""><figcaption></figcaption></figure>

Breakdown tables in Explore (e.g., by journal, author, or year) can now be sorted by any column, for tables of up to 2,000 rows. Percentage columns sort by percentage or count, depending on which is displayed.

<figure><img src="../../.gitbook/assets/CleanShot 2026-10-27 at 23.32.22.gif" alt=""><figcaption></figcaption></figure>

A Reset sort button appears once a table has been sorted, and returns it to its default order (i.e., by publication count or by year).

## Columns removed from Explore breakdown tables

To declutter Explore tables and focus on accurate and up-to-date figures, data, code, and identifier columns have been removed. These include shared data and code, Open Data and Open Code, ORCIDs, RORs, and grant DOIs.
{% endupdate %}
{% endupdates %}
