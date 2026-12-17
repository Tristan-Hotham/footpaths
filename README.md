# The footpath capital of Britain

## Which figures to use

The article and [interactive map](https://maps.tristanhotham.com/footpaths/) describe the October 2026 study. Here, data/lad.json and results preserve the original map and figures. Download [the revised inputs and runnable code in one ZIP](Footpath-Capital-revised.zip) or use the [Zenodo archive](https://doi.org/10.5281/zenodo.23736297). The [original illustration](original-results/footpath_capital_of_britain.png) accompanies the original findings. Inside the ZIP, original-results holds the earlier tables and results holds the rerun. The earlier Buckinghamshire section file is excluded.

| Measure | October study | Revised calculation |
| --- | ---: | ---: |
| Input sections | 537,075 | 537,146 |
| Duplicates removed | 4,233 | 4,234 |
| Miles in England and Wales | 139,408.7 | 139,411.7 |
| Miles per square mile | 2.396 | 2.396 |
| Leader per square mile | Rossendale | Rossendale |

Only the Buckinghamshire input changed. I replaced its 8,980 sections with 9,051 from the Rowmaps file dated 23 November 2026. The earlier extract had only a partial notice. The change affects measured mileage in Buckinghamshire and Milton Keynes. Two more districts change rank per resident. No top-ten list in summary.json changes.

## Recreating the calculation

Use Python with pandas, GeoPandas, pyogrio, Shapely and pyproj. Run python analysis.py in the extracted folder. This reads data/raw and regenerates results and the two map files under data. To reproduce the October totals use the original-results tables as a reference. Those totals cannot be rebuilt exactly from this revised input.

I retained the Devon measurements. All 10,227 match the 14 July 2025 file preserved on 4 November 2025 by the Internet Archive. The other 147 authorities matched the comparison downloads. For all 149 authorities I checked type, mileage, order and both coordinates of the midpoint of the two ends to within 0.00005 degrees. A measurement match cannot establish that entire upstream files were identical.

## Credits and reuse

See data/authority_credits.csv for the supplying councils, full notices, edition dates, links and SHA-256 checksums of the uncompressed comparison files. Retain the relevant notices with every copy. Each CSV names the Open Government Licence. Its version is unspecified in the CSV. The register distinguishes the landing page terms, including differences for Gateshead, Sandwell, Swindon and Staffordshire. Check those separately before taking route geometry from a council.

Credit each supplying authority via Barry Cornelius, Rowmaps. Contains Ordnance Survey data © Crown copyright and database right 2025 and 2026 as specified for each authority. Pass on the attribution requirements in any sublicence and require further sublicences to do the same. The routes are indicative. The definitive map is held by each council.

The OpenStreetMap comparison and combined database are subject to ODbL 1.0. Credit © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), via the ohsome API. Preserve the separate council conditions. ONS boundaries and estimates contain public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). The MIT licence applies to original software only.

[Article](https://blog.tristanhotham.com/2026/10/28/footpaths/) · [All editions](https://doi.org/10.5281/zenodo.23736297) · [ODbL](https://opendatacommons.org/licenses/odbl/1-0/)

Tristan Hotham, independent researcher. The original study used assistance from Claude (Anthropic) in drafting, coding and preparing data. The input checks and revised calculation used assistance from OpenAI Codex.
