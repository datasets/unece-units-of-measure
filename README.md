<a className="gh-badge" href="https://datahub.io/core/unece-units-of-measure"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

There is an official trade code for the light year, B57, just as there is for the kilogram and the dozen. Unit codes, names, categories, symbols and conversion factors from UNECE Recommendation 20, Revision 17 (2021).

This is a frozen snapshot and is no longer updated automatically: it is generated from a committed copy of UNECE Recommendation 20 (Revision 17, 2021), so a new revision needs a manual download.

## Data

The CSV is generated from the workbook’s `Annex II & Annex III` sheet. It preserves all status markers, including `D` and `X`, rather than filtering entries by status. Consult the recommendation before treating a listed code as current.

## Preparation

* `data/levels.csv` is the companion table explaining the main file’s `LevelAndCategory` values.
* The generator reads the committed 2021 workbook and retains names, descriptions, categories, symbols, conversion factors and status markers. A successful manual refresh must pass the shared data gate before the generated CSVs are committed.

## Usage via Jitpack
Jitpack is a service that packages github repositories on-the-fly when you request an archive for the first time and the caches the result.

### JVM / Android
The package can be used as a compile-time dependency for JVM / Andriod projects through https://jitpack.io. 
1. Add the https://jitpack.io repository to your build (Maven, Gradle, ...)
2. Add the dependency `com.github.datasets:unece-units-of-measure:<name-of-the-tag>` \
Example: `com.github.datasets:unece-units-of-measure:rec20_Rev13e_2017`

See the [jitpack documentation](https://jitpack.io/docs/) for further details.

### Zip download
Because .jar files are in essence just normal .zip files, it is perfectly possible to use the jitpack artifact as a zip file source for non-JVM usage. 

URL pattern: ht<span>tps:</span>//jitpack.io/com/github/datasets/unece-units-of-measure/&lt;name-of-the-tag&gt;/unece-units-of-measure-&lt;name-of-the-tag&gt;.jar \
URL example: https://jitpack.io/com/github/datasets/unece-units-of-measure/rec20_Rev13e_2017/unece-units-of-measure-rec20_Rev13e_2017.jar

## License

All data is licensed under the [ODC Public Domain Dedication and Licence (PDDL)](http://opendatacommons.org/licenses/pddl/1-0/).
