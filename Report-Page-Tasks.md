Feature preview: https://dev.serratus.io/Data

## Features

- [x] parameterize accession in URL (ex. https://dev.serratus.io/Data?accession=ERR2756788)
- [x] search field
- [x] links to SRA, Trace, BAM
- [x] basic family coverage heatmap
- [ ] expand families to accessions

## UI/UX

- [ ] D3.js visualizations (preview: https://bl.ocks.org/victorlin/dddf963110ef2db578db010cd5b6243d)
    - [x] split by family row
    - [ ] color legend
    - [ ] expand family entries
- [ ] search field: enter to submit
- [ ] organize information (table format?)

## Development

- [ ] modularize React components (otherwise `Data.js` will grow very large)
- [ ] search: use `setAccession` hook instead of redirect

---

7.7.2020 mockup by [@ababaian](https://github.com/ababaian)

![Mockup](img/Serratus_report_page.png)
