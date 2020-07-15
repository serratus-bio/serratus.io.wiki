Feature preview: https://dev.serratus.io/data

## Features

- [x] parameterize accession in URL (ex. https://dev.serratus.io/data?accession=ERR2756788)
- [x] search field
- [x] links to SRA, Trace, BAM
- [x] basic family coverage heatmap
- [x] D3.js visualizations
- [ ] add option to download summary (`.summary`, `.json` ?)
- [ ] normalize by # aligned reads (`cvg * min(aln, 1000)`)

## UI/UX

- [ ] search field: enter to submit

## Development

- [x] integrate D3 into React page
    - many methods: https://gist.github.com/alexcjohnson/a4b714eee8afd2123ee00cb5b3278a5f
- [ ] search: use `setAccession` hook instead of redirect
    - low priority, as it works fine right now - just could be better optimized for React

## D3

- [x] split by family row
- [x] color legend
- [x] expand family entries
- [x] add external links (non-AMR)
- [x] add external links (AMR)
- [x] add score, pctid
- [x] add other summary metadata
- [ ] dynamically compute text width
- [ ] NCBI Taxonomy Browser -> "taxa"
- [ ] add button to load more accessions
- [ ] show name of accession entries

---

7.7.2020 mockup by [@ababaian](https://github.com/ababaian)

![Mockup](img/Serratus_report_page.png)
