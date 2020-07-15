Feature preview: https://dev.serratus.io/Data

## Features

- [x] parameterize accession in URL (ex. https://dev.serratus.io/Data?accession=ERR2756788)
- [x] search field
- [x] links to SRA, Trace, BAM
- [x] basic family coverage heatmap
- [x] D3.js visualizations (ex. https://dev.serratus.io/heatmap?accession=ERR2756788)
    - [x] split by family row
    - [x] color legend
    - [x] expand family entries
    - [x] add external links (non-AMR)
    - [x] add external links (AMR)
    - [x] add score, pctid
    - [x] add other summary metadata
- [ ] normalize by # aligned reads (`cvg * min(aln, 1000)`)

## UI/UX

- [ ] search field: enter to submit
- [ ] organize information (table format?)

## Development

- [x] integrate D3 into React page
    - many methods: https://gist.github.com/alexcjohnson/a4b714eee8afd2123ee00cb5b3278a5f
- [ ] search: use `setAccession` hook instead of redirect
    - low priority, as it works fine right now - just could be better optimized for React

## D3

- [ ] dynamically compute text width

---

7.7.2020 mockup by [@ababaian](https://github.com/ababaian)

![Mockup](img/Serratus_report_page.png)
