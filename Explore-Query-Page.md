End goal: query for a set of accessions and show summary visualization, with links to individual summary report pages.

## Feature iteration 1

Example website endpoints:

- `/explore?family=Coronaviridae`
- `/explore?accession=EU82727.1`

Web page will simply show a list of SRA accession IDs with links to summary report pages. Example:

- [ERR2756788](https://dev.serratus.io/data?accession=ERR2756788)
- [SRR7287110](https://dev.serratus.io/data?accession=SRR7287110)

We can start with top 10 results, then add pagination.

### Tasks

1. Craft SQL queries that reflect actual queries. Example:
    ```sql
    select *
    where family=Coronaviridae
    order by score
    limit 10
    ```
2. Add database endpoints for above queries with same parameter. Example:
    ```cs
    Task<ActionResult<Run>> GetRuns(string family)
    ```
3. Call database endpoint from webpage and render results.

## Feature iteration 2

TBD
