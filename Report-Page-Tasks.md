Feature preview: https://dev.serratus.io/Data

## Features

- [x] parameterize accession in URL (ex. https://dev.serratus.io/Data?accession=ERR2756788)
- [x] search field
- [x] links to SRA, Trace, BAM
- [x] basic family coverage heatmap
- [ ] D3.js visualizations (preview: https://bl.ocks.org/victorlin/dddf963110ef2db578db010cd5b6243d)
    - [x] split by family row
    - [x] color legend
    - [x] expand family entries
    - [x] add external links (non-AMR)
    - [x] add external links (AMR)
    - [ ] add score, pctid
    - [ ] add other summary metadata
    - [ ] fix div placements

## UI/UX

- [ ] search field: enter to submit
- [ ] organize information (table format?)

## Development

- [ ] integrate D3 into React page
    - many methods: https://gist.github.com/alexcjohnson/a4b714eee8afd2123ee00cb5b3278a5f
    - might look different with `tailwind.css` styling - we can do something like `all: unset` (https://developer.mozilla.org/en-US/docs/Web/CSS/all)
- [ ] search: use `setAccession` hook instead of redirect
    - low priority, as it works fine right now - just could be better optimized for React

---

7.7.2020 mockup by [@ababaian](https://github.com/ababaian)

![Mockup](img/Serratus_report_page.png)
