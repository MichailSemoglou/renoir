# Changelog

All notable changes to the renoir project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.11.2] - 2026-12-01

### Fixed

- **Artist pigment reference colors**: Titanium White now uses the Golden
  Heavy Body Acrylic PW6 display value `#FAFAF8`, and Venetian Red uses the
  Williamsburg Italian Rosso Veneto PR102 oil-paint display value `#874639`.
  Pure-white queries now return Titanium White.
- **Artist pigment chronology and descriptions**: Phthalo Green Yellow Shade
  uses the documented 1959 market-introduction year for PG36. Weld Lake uses
  consistent title casing, Verdigris describes darkening and browning, and
  Mummy Brown describes its historical human and animal origins without
  sensationalized phrasing.

## [3.11.1] - 2026-11-29

### Fixed

- **Artist pigment reference colors**: Cadmium Red Light now uses the
  Jackson's Professional Oil Paint PR108 display value, Cobalt Violet the
  Winsor & Newton PV14 display value, and Cobalt Teal the Golden PG50 display
  value. Lamp Black and Mars Black now use their respective Winsor & Newton
  display values instead of the Licorice and Lamp Black values previously
  assigned to them.
- **Artist pigment chronology and descriptions**: Naples Yellow uses c. 1500
  BCE for early lead-antimonate colorant use, with its date basis documented in
  `README.md`. Phthalo Blue, Cobalt Violet, Cobalt Teal, Lamp Black,
  Mars Black, and Caput Mortuum descriptions now match their encoded colors
  and documented working properties.
- **Curriculum documentation**: the tutorial index lists all 18 notebooks,
  including the Delta-E backend comparison.
- **Source distribution contents**: local-only Zenodo staging files are
  excluded from wheels and source archives.

## [3.11.0] - 2026-11-25

### Added

- **Thirty-seven pigments** in `renoir/data/colors/artist_pigments.json`,
  reaching the 100-entry target. Old Master colors and historic whites and
  greens: Lead-Tin Yellow Type I and Type II (null, c. 1300), Massicot
  (PY46, c. -3000), Minium (PR105, c. -500), Chalk (PW18, c. -40000),
  Gypsum (PW25, c. -3000), Lithopone (PW5, 1874), Scheele's Green (PG22,
  1775), Cobalt Green (PG19, 1780), and Chrome Green (null, c. 1820).
  Nineteenth-century and early modern additions: Zinc Yellow (PY36,
  c. 1850), Chrome Orange (PO21, 1809), Cerulean Blue Chromium (PB36,
  c. 1900), Manganese Violet (PV16, 1868), and Ultramarine Violet (PV15,
  c. 1875).
- **Natural dyes, lakes, and non-Western pigments**: Indian Yellow (NY20,
  c. 1400, discontinued 1908), Gamboge (NY24, c. 1600), Kermes (NR3,
  c. -1500), Brazilwood Lake (NR24, c. 1300), Dragon's Blood (NR31,
  c. 100), Tyrian Purple (NV1, c. -1500), Han Blue (null, c. -800), Han
  Purple (null, c. -800), Maya Blue (null, c. 300, discontinued 1600), and
  Chinese Ink (null, c. -700).
- **Earths and modern bookends**: Cassel Earth (NBr8, c. 1600), Asphaltum
  (NBk6, c. 1600), Caput Mortuum (PR102, c. 1600), Strontium Yellow
  (PY32, c. 1861, last catalogued 1896), Phthalo Turquoise (PB16, 1939),
  Phthalo Green Yellow Shade (PG36, 1938), Nickel Titanate Yellow (PY53,
  1963), Perylene Maroon (PR179, 1957), Perinone Orange (PO43, 1953),
  Pyrrole Red (PR254, 1983), Bismuth Yellow (PY184, 1985), and YInMn Blue
  (PB86, 2009).
- **Public dataset documentation** in `README.md`: field semantics, dating
  and null conventions, discontinuation caveats, representative-swatch
  limitations, and a separate CC-BY 4.0 dataset license.
- **Full value-level coverage** of the expanded dataset in
  `tests/test_artist_pigments.py`: the regression maps now lock the
  designation, introduction date, and reference color of all 100 entries,
  with an explicit hex-uniqueness check.

### Changed

- **Color naming and provenance results** from the 100-entry vocabulary.
  In reproducible samples of 6,000 colors (seed 2026), the closest name
  changes for 30.6% of a uniform sRGB sample and 28.6% of a mid-tone sample
  (64-191 per channel); near-tie rates move from 25.1% to 27.9% and from
  32.6% to 33.5%, respectively. These changes reflect finer vocabulary
  coverage rather than a new naming algorithm. Lead-Tin Yellow Type I and
  Type II carry null designations and are therefore excluded from
  `closest_pigment()` matching, while remaining available to `name()` and
  `historical_pigment_probability()`.
- **CPS availability windows** from the new entries and their verified
  dates. In 1,200 mid-tone colors (seed 7), flag counts from the 63-entry
  to 100-entry vocabularies change from 56 to 75 at 1200, 56 to 65 at 1500,
  55 to 64 at 1700, 19 to 25 at 1850, and 5 to 11 at 1950. The counts
  reflect new close matches, corrected introduction dates, and documented
  discontinuation years; they are descriptive teaching outputs, not
  authentication evidence.
- **Reproducible source data**: `ArtistAnalyzer` pins WikiArt downloads to an
  immutable upstream revision, and curriculum sampling uses fixed random seeds.
- **Curriculum visualization design** across all 18 notebooks and
  `ColorVisualizer`: a consistent visual style, clearer labels and charts, and
  deterministic capstone PNG export. Source colors and analytical results are
  unchanged.

### Fixed

- **Curriculum execution and exports**: each chart appears once in inline
  backends, single-cluster DBSCAN evaluations report unavailable silhouette
  scores, and temporal lessons explain when WikiArt lacks date metadata.
  Dataset selection avoids decoding skipped artworks without reducing the
  sampling targets.
- **Source distribution contents**: all 18 curriculum notebooks remain in the
  archive, while Jupyter checkpoint copies are excluded.

## [3.10.2] - 2026-11-01

### Added

- **Seven pigments** in `renoir/data/colors/artist_pigments.json`:
  Egyptian Blue (PB31, -3200), Orpiment (PY39, -1500), Realgar (PY39,
  -1500), Charcoal Black (PBk8, -40000), Weld lake (NY2, -1000), Mummy
  Brown (null, 1550, discontinued 1964), and Bistre (NBr11, 1300).
  These extend coverage to the first synthetic pigment, the natural
  arsenic sulfides, a natural yellow lake, and two historical browns,
  ahead of the Zenodo dataset deposit.
- **Full value-level coverage** in `tests/test_artist_pigments.py`: the
  regression maps now lock the designation, introduction date, and
  reference color of all 63 entries, not only the externally verified
  subset, and the discontinuation years are checked both ways (present
  where expected, absent everywhere else).

### Fixed

- **Lemon Yellow** re-identified from PY3 (1910) to PY31 (barium
  chromate, c. 1820): PY3 is documented as a 1928 Hoechst development,
  while barium chromate is the original lemon yellow of the
  nineteenth-century palette (Colour Index Third Edition, per the
  Color of Art Pigment Database). The reference color `#FFF44F` is
  unchanged.
- **Date corrections** in `renoir/data/colors/artist_pigments.json`:
  Carmine is 1523 (documented cochineal shipments; Tenochtitlan fell
  in August 1521, so 1520 predates any possible arrival), Dioxazine
  Purple is 1952 (marketed; 1928 was the Hoechst synthesis), Cobalt
  Teal is 1930 (the documented origin of cobalt titanate green spinel,
  PG50, per Casadio et al. 2012), and Chromium Oxide Green is c. 1840
  (the earlier 1838 belongs to viridian, PG18; the anhydrous oxide is
  catalogued from c. 1840 and identified in paintings of 1845-1850,
  per Kühn 1969).
- **Sphinx rendering** of the `ColorAnalyzer.calculate_color_complexity()`
  and `ColorNamer.name()` docstrings: added the blank lines required
  before their bullet lists, so both API entries render correctly in
  the online documentation.

## [3.10.1] - 2026-10-16

### Fixed

- **Phthalo Green description** no longer duplicates Phthalo Blue's;
  it now reads "Intense, transparent green with a blue cast".

## [3.10.0] - 2026-10-06

### Added

- **Seven pigments** in `renoir/data/colors/artist_pigments.json`:
  Lead White (PW1, -400; author-assigned reference color `#F6F4ED`,
  labeled as such in the deposit documentation), Emerald Green (PG21,
  1814, `#50C878`), Chrome Yellow (PY34, 1809, `#FFA700`), Azurite
  (PB30, -3000), Smalt (PB32, 1500), Verdigris (PG20, -300), and
  Malachite (PG39, -3000). These close the systematic gaps for
  pre-1800 whites and the nineteenth-century palette, and add the
  medieval and Renaissance backbone of the European easel tradition.
- **Dataset schema validation** in `tests/test_artist_pigments.py`:
  every entry in `artist_pigments.json` is checked against the
  documented field semantics (required fields, hex/rgb consistency,
  closed family vocabulary, Color Index name format) and round-tripped
  through the naming pipeline, so malformed entries fail the build.
  Value-level regression checks lock every externally verified
  designation, date, and reference color, so a corrected value cannot
  regress silently.

### Changed

- **CPS flag semantics** in `ColorAnalyzer.colour_provenance_score()`:
  a color is now flagged as potentially anachronistic when every pigment
  it closely matches (CIEDE2000 <= 5.0) was unavailable at the stated
  year. The previous rule thresholded the best-match softmax
  probability, which tracked colorimetric distance rather than
  availability: an all-modern palette scored at 1700 produced no flags.
  The aggregate score is unchanged.

### Fixed

- **Color Index designations** in `renoir/data/colors/artist_pigments.json`,
  verified against Colour Index conventions and conservation sources:
  Carmine is NR4 (cochineal; PR83 is alizarin), Naples Yellow is PY41
  (lead antimonate; PY42 is synthetic hydrated iron oxide), Indigo is
  NB1 (natural indigo; PB60 is synthetic indanthrone), Venetian Red and
  Indian Red are PR102 (natural red iron oxide; PR101 is synthetic),
  Vandyke Brown is NBr8 (genuine Van Dyke brown), Sap Green is NG2 (the
  buckthorn lake), Sepia is NBr9 (cuttlefish ink), and Hansa Yellow is
  PY1 (the original 1909 arylide; PY97 is a later generation). Olive
  Green and Permanent Green Light carry null `ci_name` as mixtures
  without a catalogued identifier.
- **Introduction and discontinuation dates**: Ultramarine Blue is dated
  by natural ultramarine (600; the synthetic form of 1826 is chemically
  identical and indistinguishable by color), Carmine is 1520 (cochineal
  reached Europe in the 1520s), Cadmium Orange is 1907 (first artist
  sales), Sap Green is 1600, Sepia is 1780 (adoption as an artists'
  pigment), Olive Green is 1900 (a convenience mixture), Terre Verte is
  -100 (classical antiquity), Transparent Red Oxide is 1980
  (transparent iron oxides are modern synthetics), and Manganese Blue's
  `year_discontinued` is 1990.
- **Reference colors**: Quinacridone Red changed from `#8E3A59` (shared
  with Quinacridone Magenta) to `#EF3753`, the Winsor & Newton Artists'
  Oil Colour swatch, and Titanium White from `#FFFFFF` (author-chosen)
  to `#E4E4E4`, the named-color-list value. Every entry now has a
  distinct reference color; pure-white queries in the naming pipeline
  return Lead White.
- **Chromium Oxide Green description** no longer calls the synthetic
  oxide a natural earth green.
- Entries with null `ci_name` (Hooker's Green, Payne's Grey, Olive
  Green, Permanent Green Light) are excluded from
  `ColorNamer.closest_pigment()` matching; `name()` and
  `historical_pigment_probability()` still consider them.

## [3.9.0] - 2026-09-10

### Added

- **Oklab delta-E backend** in `renoir/color/_colorimetry.py`: pure-NumPy
  sRGB to Oklab transform (Ottosson, 2020) with `srgb_to_oklab()`,
  `srgb_to_oklab_tuple()`, and `oklab_distance()`, plus a
  `DeltaEStrategy` registry resolved via `get_delta_e_strategy()`.
  Registered strategies: `"cie2000"` (CIEDE2000 in CIELAB), `"oklab"`
  (Euclidean distance in Oklab), and `"cam16"` (below).
- **CAM16-UCS delta-E backend** (Li et al., 2017) as the `"cam16"`
  strategy, backed by the optional `colour-science` dependency (new
  `cam16` extra: `pip install 'renoir-wikiart[cam16]'`).
  `srgb_to_cam16ucs()` exposes the CAM16 viewing conditions via optional
  `L_A` and `surround` parameters.
- **`distance_metric` parameter** on
  `ColorAnalyzer.palette_earth_movers_distance()` and
  `ColorAnalyzer.calculate_color_complexity()`, defaulting to
  `"cie2000"` for unchanged behavior. CCI normalizes perceptual spread
  by the metric's black-to-white distance (100 for CIEDE2000, 1 for
  Oklab) so scores remain comparable across backends.
- **Notebook 18** `examples/color_analysis/18_delta_e_backend_comparison.ipynb`:
  side-by-side PEMD and CCI results under CIEDE2000 and Oklab on
  art-historical palettes.
- **Match confidence for color naming** in `renoir/color/namer.py`:
  `ColorNamer.name(..., return_metadata=True)` and
  `ColorNamer.translate()` results now include a `confidence` dictionary
  with a tier (exact/high/medium/low/none, banded by CIEDE2000 distance),
  a 0-100 score on the same exponential scale as
  `historical_pigment_probability`, the delta-E of the match, and an
  ambiguity flag that names the runner-up on a near-tie. The module also
  exports `PIGMENT_MATCH_GUIDANCE`, a plain-language note stating that
  names are colorimetric approximations, not material guarantees.
- **Test coverage expansion** (85% to 88% overall; 326 to 395 tests): fallback-path tests
  for the pure-NumPy colorimetry branches in
  `tests/test_colorimetry_fallback.py` (pinned to the canonical Sharma
  CIEDE2000 reference pair), `tests/test_logging.py` for the notebook
  logging helper (100%), CLI branch tests for `_load_image` errors
  and `extract --format css -o`, and `tests/test_properties.py` with
  Hypothesis property tests for color invariants (hex round-trip, Lab
  bounds, delta-E metric axioms, CCI bounds, PEMD self-distance, DSP
  WCAG AA guarantee on noise images, and honest single-colour palette
  reporting on solid images). New dev dependency: `hypothesis>=6.0`.
- **CI**: new `test-with-cam16` job in `tests.yml` runs the suite with
  the `cam16` extra installed, so both the accelerated and fallback
  colorimetry paths are covered on every push.
- **Tests** in `tests/test_colorimetry.py`: Oklab reference values,
  distance properties, strategy registry, and metric-parameter
  regression tests.

## [3.8.0] - 2026-07-29

### Added

- **Structured logging helper** `renoir.setup_notebook_logging()`: attaches a
  `StreamHandler` to the `renoir` logger namespace so progress messages
  appear in Jupyter notebooks without extra configuration. The handler is
  idempotent; calling the function multiple times does not add duplicates.
  Exported from `renoir.__init__` and implemented in `renoir/logging.py`.
- **Progress callback** on long-running methods:
  `ArtistAnalyzer._extract_work_palettes`, `ArtistAnalyzer.artist_color_signature`,
  `ArtistAnalyzer.analyze_works_color_signature`, and
  `ColorNamer.historical_pigment_probability` now accept an optional
  `progress_callback: Callable[[int, int], None]` parameter. The callback
  is invoked as `callback(completed, total)` after each item, enabling
  integration with `tqdm`, `rich`, or custom progress reporters.
- **CLI with subcommands** in `renoir/cli.py`, using `click` as an
  optional `cli` extra. Four subcommands:
  - `renoir artist <slug>` — metadata and genre/style distributions
  - `renoir extract <image>` — dominant-color palette as JSON or CSS
  - `renoir name <color>` — perceptually accurate color naming via CIEDE2000
  - `renoir prompt <image>` — GenAI prompt from image palette
    Stdout is machine-readable; progress writes to stderr. Install with
    `pip install renoir-wikiart[cli]`.
- **DSP palette extraction** in `renoir/color/dsp.py` — Distinctness-First
  Palette Selection, a constrained greedy algorithm that maximises perceptual
  distinctness (minimum pairwise ΔE₂₀₀₀) and guarantees at least one WCAG
  AA-compliant contrast pair. Available via
  `ColorExtractor.extract_dominant_colors(method="dsp")` and the CLI
  `--method dsp` flag. Includes semantic role assignment (Surface,
  On-Surface, Primary, Secondary, Accent) for design-token schemas.
- **Shared colorimetry module** `renoir/color/_colorimetry.py`: consolidated
  six duplicated implementations of `srgb_to_lab`, `delta_e2000`,
  `relative_luminance`, `wcag_contrast`, `hex_to_rgb`, and
  `rgb_to_hex` into a single source of truth. `dsp.py`, `namer.py`,
  `analysis.py`, and `extraction.py` now import from this module.
- **DSP refactor**: `_select_from_candidates` split into five single-purpose
  functions (`_greedy_expand_palette`, `_relax_and_retry`,
  `_apply_wcag_replacement`, `_palette_has_aa_pair`, `_intra_min_de`).
  Zero nested closures remain.
- **Progress callback tests**: `historical_pigment_probability` and
  `analyze_works_color_signature` now have unit tests verifying that
  `progress_callback` is invoked and that the final call reports
  `completed == total`.

### Fixed

- **WCAG contrast gamma threshold**: `ColorAnalyzer.calculate_contrast_ratio`
  used an sRGB linearisation threshold of `0.03928` (an approximation)
  instead of the correct IEC 61966-2-1 value of `0.04045`. This could
  produce different contrast ratios from the same input as the DSP module
  and is now unified via `_colorimetry.py`.

## [3.7.0] - 2026-07-28

### Added

- **Automated test suite expansion**: 295 tests (up from 255), 90% code coverage.
  New `tests/conftest.py` with shared fixtures, `tests/test_color_harmony.py`
  (26 tests for harmony detection), and expanded coverage in `test_color_analysis.py`,
  `test_color_visualization.py`, `test_analyzer.py`, and `test_prompt.py`.
- **`tests/helpers.py`**: shared `make_solid_image` utility extracted from
  `test_analyzer.py`, removing the duplicate `_make_image` function.
- **Integration test opt-in**: `pytest_collection_modifyitems` hook in
  `tests/conftest.py` skips integration tests by default and enables them when
  `RUN_INTEGRATION=1` is set or `-m integration` is passed. The previous
  hardcoded `-m "not integration"` in `addopts` did not honor the environment
  variable.
- **Regression test** for `create_artist_overview` on dateless works (the default
  WikiArt dataset shape).
- **Regression test** `test_signature_without_sklearn`: verifies that
  `analyze_works_color_signature` completes without error when sklearn is absent.
- **Regression test** `test_export_palette_css_prefix_with_newline`: verifies
  that a `prefix` ending with a newline character is rejected.

### Fixed

- `create_artist_overview` no longer crashes with `TypeError` when works lack a
  `date` key. The `date_range` ternary now guards both index accesses.
- `compare_palettes([], [])` no longer crashes with `KeyError`. Returns a neutral
  zero-diff dictionary instead.
- `palette_to_prompt_keywords([])` no longer crashes with `ZeroDivisionError`.
  Returns `[]` for empty input, matching sibling methods.
- `extract_artist_works` no longer raises `KeyError` on datasets without an
  `"artist"` feature column. Uses `dataset.features.get("artist")` with a `None`
  guard, matching `list_artists`.
- `analyze_color_temperature_distribution` now returns a neutral dictionary for
  empty input instead of raising `ZeroDivisionError`.
- `Dict[str, any]` type annotations corrected to `Dict[str, Any]` in
  `analysis.py` and `namer.py` (4 locations).
- `compare_artists_genres` display guard changed from `elif show` to `if show`
  so saving no longer suppresses display.
- `ColorNamer.name()` now raises `ValueError` (not `RuntimeError`) when no match
  is found, consistent with `closest_pigment()`.
- Narrowed broad `except Exception` blocks in `analyzer.py` (4 locations) and
  `extraction.py` to specific exception types.
- Removed 9 unused imports and 1 unused variable across 6 source files.
- Fixed README parameter name mismatch (`n` to `n_variations`).
- `_finalize_figure` in `visualization.py` and all save-path branches in
  `analyzer.py` (4 locations) now call `fig.savefig(...)` instead of
  `plt.savefig(...)`, preventing the wrong figure from being saved when another
  matplotlib figure is active.
- `_aggregate_palette` no longer raises `ImportError` when sklearn is absent;
  falls back to returning deduplicated unique colors.
- `_extract_work_palettes` no longer raises `ImportError` when sklearn is absent;
  `ConvergenceWarning` is imported conditionally and the filter is skipped when
  the class is unavailable.
- `export_palette_css` uses `re.fullmatch` instead of `re.match` to validate the
  `prefix` parameter, so strings ending with a newline are correctly rejected
  rather than passing the `$` anchor.
- `plot_named_palette` return type corrected from `Figure` to `Optional[Figure]`
  to match the `ImportError` path that returns `None`.
- `plot_cross_vocabulary_naming` now merges caller-provided `vocabulary_labels`
  over a full copy of the defaults instead of replacing them entirely, ensuring
  every vocabulary has a label before the later lookups.
- `PromptGenerator.generate()` empty-colors guard moved before the lazy
  `_get_namer()` and `_get_analyzer()` calls, avoiding unnecessary vocabulary
  loading on empty input.
- `detect_analogous_harmony` docstring note corrected: wrap-around colors (e.g.,
  350° and 10°) are detected correctly when adjacent after sorting; the actual
  limitation only occurs when intervening hues break the group anchor.
- `quick_analysis` docstring examples updated to doctest style, removing stale
  stdout-style terminal output from an earlier print-based implementation.

### Changed

- **`ColorNamer` thread safety**: `closest_pigment`, `translate`, and
  `historical_pigment_probability` now use temporary `ColorNamer` instances
  instead of mutating and restoring `self.vocabulary`. The class docstring
  documents the thread-safety contract.
- **`extract_artist_works` refactored** to use a single loop with a match
  predicate, eliminating duplicated branching between HuggingFace and
  simple-list code paths.
- **`analyzer.py` helpers extracted**: `_validate_artist_name`,
  `_validate_works_list`, `_count_field`, `_check_viz_or_warn`, and
  `_plot_distribution` replace repeated validation, guard, and plotting blocks.
- **`visualization.py` helpers extracted**: `_draw_palette_strip`,
  `_finalize_figure`, `_draw_candidate_panel`, and `_draw_cross_vocab_cell`
  replace 6 swatch-drawing loops, 12 save/show/return blocks, and two large
  inline rendering sections.
- **`analysis.py`**: `_largest_remainder` moved from an inner function in
  `palette_earth_movers_distance` to module level.
- **`prompt.py`**: `_build_opener`, `_describe_complexity`, and
  `_apply_model_suffixes` extracted from `generate()`.
- **`check_visualization_support`** in `__init__.py` now delegates to the
  `visualization.py` version when matplotlib is available, eliminating the
  duplicate implementation.
- `analyze_temporal_distribution` now calls `_parse_year` instead of duplicating
  the date-parsing logic.
- Plot methods return `return None` (explicit) instead of bare `return` on
  empty-data paths.
- `plot_named_palette` brightness calculation now uses the
  `_calculate_brightness` helper instead of an inline integer-arithmetic formula.
- Docstring notes added for known limitations: hue wrap-around in
  `detect_analogous_harmony`, false-positive risk in `detect_tetradic_harmony`,
  and O(n^3) growth in `palette_earth_movers_distance`.
- Minimum Pillow version raised from `>=8.0.0` to `>=10.3.0` to exclude
  versions with known CVEs.

## [3.6.0] - 2026-07-10

### Added

- **`ArtistAnalyzer.load_dataset()`** — public accessor for the lazily loaded
  WikiArt dataset.
- **`ArtistAnalyzer.list_artists()`** — list artist names available in the
  WikiArt dataset, with an optional limit.
- **Optional `show` parameter on all plotting methods** in `ColorVisualizer`
  and `ArtistAnalyzer`; methods now return a `matplotlib.figure.Figure`.
- **`ColorAnalyzer.color_provenance_score()`** — American-spelling alias for
  `colour_provenance_score()`.
- **`ColorNamer` is now exported at the top-level `renoir` package**.

### Fixed

- `examples/basic_usage.py` no longer tries to iterate genres as a dict or
  call a non-existent `list_artists()` method.
- `examples/visualization_examples.py` correctly labels the style chart as a
  bar chart.
- `docs/wikiart_cheatsheet.md` documents the public `load_dataset()` method.

## [3.5.0] - 2026-07-03

### Added

- **`ArtistAnalyzer.artist_color_signature()`** — high-level API to compute an
  artist's color signature directly from a WikiArt artist name, with temporal
  or random sampling of works and an optional per-period breakdown.
- **`ArtistAnalyzer.analyze_works_color_signature()`** — lower-level signature
  computation over an arbitrary list of works.
- Internal `_sample_works()` / `_aggregate_palette()` helpers supporting the
  new color signature API.

### Fixed

- Temporal sampling could undershoot the requested `limit` when an early
  decade had fewer candidate works than its allotted quota. Shortfalls are
  now redistributed across decades that still have unselected candidates.

## [3.4.1] - 2026-06-26

### Added

- **`ColorVisualizer.plot_historical_pigment_probability()`** — publication-quality panel figure
  for HPP output: color swatch, Color Index name, year of introduction, probability bar, and
  availability badge per candidate pigment.
- **`ColorVisualizer.plot_pemd_comparison()`** — visualizes Palette Earth Mover's Distance for
  one or more palette pairs as proportional color strips with PEMD values annotated between them.
- **`ColorVisualizer.plot_cross_vocabulary_naming()`** — comparative figure displaying color name
  translations across multiple vocabularies (Munsell, ISCC-NBS, historical pigment names, etc.).
- `historical_pigment_probability()` results now include `year_introduced` and `year_discontinued`
  fields per candidate pigment.

### Fixed

- **Brightness calculation in `plot_palette()`** — ITU-R BT.601 luma formula was accidentally
  divided by 1000 due to a line-wrap artifact, producing incorrect text contrast on dark swatches.
  Resolved by delegating to the new shared `_calculate_brightness()` helper.

### Removed

- `verify_installation.py` script and its CI job removed; coverage is provided by the test suite.

## [3.4.0] - 2026-04-21

### Added

- **PromptGenerator module** (`renoir/color/prompt.py`) — Generate descriptive color prompts for
  generative AI workflows from extracted palettes
- **`translate()` / `translate_all_vocabularies()`** methods in `ColorNamer` — Cross-vocabulary
  color name translation (artist ↔ resene ↔ natural ↔ xkcd)
- **Palette Earth Mover's Distance** (`ColorAnalyzer.palette_earth_movers_distance()`) — Optimal-
  transport perceptual distance between palettes using CIEDE2000 as ground metric
- **Color Complexity Index** (`ColorAnalyzer.calculate_color_complexity()`) — Information-theoretic
  measure combining hue entropy, perceptual spread, proportion evenness, and harmony
- **Historical Pigment Probability** (`ColorNamer.historical_pigment_probability()`) — Bayesian
  estimation of which historical pigments could produce a color at a given date; all 49 pigments
  in `artist_pigments.json` carry `year_introduced` fields
- **Color Provenance Score** (`ColorAnalyzer.colour_provenance_score()`) — Weighted pigment-
  probability score per palette with anachronism flagging

### Fixed

- `_validate_export_filename` rewritten to use path-component inspection instead of
  `os.path.commonpath`, resolving false-positive rejections for `/tmp/` and other
  out-of-cwd export paths (Windows drive-letter compatibility included)
- Restored `np.random.RandomState` (MT19937) for reproducible pixel sampling in
  `extract_dominant_colors`, matching the documented `random_state` contract

### Changed

- Test coverage raised from 77 % to 85 % with 27 new parametrized test cases covering
  validation edge-cases, grayscale/all-black images, named-palette visualizations,
  temperature-distribution charts, and save-path branches

## [3.3.1] - 2025-11-30

### Added

- **6 New Educational Notebooks** (Lessons 12-17): Advanced ML and capstone project
  - 12_art_movement_classification.ipynb - Movement classification with SHAP explainability
  - 13_palette_generation_vae.ipynb - Variational Autoencoder palette generation
  - 14_artist_color_dna.ipynb - Artist similarity and color DNA embeddings
  - 15_clustering_anomaly_detection.ipynb - Unsupervised learning for art analysis
  - 16_temporal_artist_evolution.ipynb - Tracking artist palette evolution over time
  - 17_capstone_project.ipynb - Complete AI-powered art analysis platform

### Changed

- Display artwork titles in notebooks using format "Title (Artist)" for better context
- Updated curriculum from 11 to 17 lessons

### Fixed

- Removed extraneous emoticons from example scripts and notebooks for cleaner output
- Kept only functional indicators (checkmarks) where appropriate

## [3.3.0] - 2025-11-27

### Added

- **ColorNamer module** (`renoir/color/namer.py`) - Evocative color naming with perceptual matching
  - CIEDE2000 color difference algorithm for human-like color perception
  - 4 naming vocabularies: artist pigments, Resene, Werner's Nomenclature, XKCD
  - 336+ color names across all vocabularies
  - Color Index (CI) name support for professional pigment identification
  - Methods: `name()`, `name_palette()`, `closest_pigment()`, `get_vocabulary_info()`
  - Lazy loading and Lab conversion caching for performance
- Color vocabulary JSON data files in `renoir/data/colors/`:
  - `artist_pigments.json` - 49 traditional artist pigments with CI names (PB29, PBr7, etc.)
  - `resene.json` - 102 Resene interior design paint colors
  - `werner.json` - 65 Werner's Nomenclature of Colors (18th century naturalist vocabulary)
  - `xkcd.json` - 120+ crowdsourced color names from XKCD color survey
- ColorVisualizer integration:
  - `show_names` and `vocabulary` parameters for `plot_palette()` method
  - New `plot_named_palette()` method for dedicated color naming visualization
- New Jupyter notebook: `11_color_naming.ipynb` - Complete tutorial on color naming features
- Demo script: `examples/color_naming_demo.py`
- Technical documentation: `docs/COLOR_NAMING_IMPLEMENTATION.md`
- Comprehensive test suite: `tests/test_color_namer.py` (45+ unit tests)
- MANIFEST.in for proper package data inclusion

### Changed

- Updated curriculum from 10 to 11 lessons in README.md
- Added ColorNamer to module exports in `renoir/color/__init__.py`
- Updated `setup.py` and `pyproject.toml` with package_data for JSON files

## [3.0.3] - 2025-11-20

### Added

- New comprehensive Jupyter notebook: "Artist Color Signature Analysis" (04_artist_color_signature.ipynb)
  - Demonstrates color signature extraction from artist portfolios
  - Statistical analysis of color usage patterns
  - Multi-artist comparison visualizations
  - HSV color space visualization
  - Educational exercises for computational color theory

### Fixed

- Artist field type checking in extract_artist_works to handle non-string values in dataset
- Prevents AttributeError when WikiArt dataset contains integer values in artist field

## [3.0.2] - 2025-11-11

### Fixed

- Critical syntax error in `rgb_to_hls` color conversion (incorrect variable names)
- Missing `hsl_to_rgb` method in ColorAnalyzer class
- Invalid `pyproject.toml` license format (now uses correct TOML table syntax)
- Code formatting inconsistencies across all modules
- Test suite failures (adjusted color temperature test expectations, removed invalid validation tests)
- CI/CD pipeline configuration (removed non-existent dependency check)

### Changed

- Marked dataset-dependent tests with `@pytest.mark.skip` to avoid 66GB download requirement in CI
- Updated test expectations to match actual implementation behavior
- Applied black formatting to entire codebase for consistency

## [3.0.1]

### Added

- Comprehensive error handling and input validation across all modules
- 85 new test functions covering all features (80%+ code coverage)
- Complete Jupyter notebook tutorials for color analysis
- Integration tests for full workflows
- CI/CD pipeline with GitHub Actions
- `verify_installation.py` script for installation verification
- Visualization methods in ArtistAnalyzer class
- Input validation for all public API methods

### Changed

- Improved error messages with helpful suggestions
- Enhanced docstrings with Raises sections
- Updated dependencies to include pandas>=1.3.0
- Refactored test suite for better coverage

### Fixed

- Documentation-code alignment issues (all README examples now work)
- Test suite now properly validates all advertised features
- Empty/invalid input handling across all methods
- Visualization method availability checking

## [3.0.0] - 2025-11-10

### Added

- Comprehensive color analysis capabilities
  - K-means clustering for palette extraction
  - Multi-space color analysis (RGB, HSV, HSL)
  - Statistical metrics (diversity, saturation, brightness, temperature)
  - 8 visualization types for color data
  - WCAG contrast ratio calculation
  - Complementary color detection
- Export capabilities (CSS variables, JSON)
- ColorExtractor class for palette extraction
- ColorAnalyzer class for statistical analysis
- ColorVisualizer class for publication-quality visualizations
- Three educational Jupyter notebooks
- Comprehensive documentation with examples

### Changed

- Improved pedagogical focus throughout documentation
- Enhanced API with consistent naming conventions
- Better integration with existing ArtistAnalyzer

## [2.0.0] - 2024-10-13

### Added

- Visualization capabilities with matplotlib/seaborn
- Genre and style distribution plotting
- Temporal analysis visualizations
- Artist comparison features
- Quick analysis convenience function

### Changed

- Refactored analyzer module for better organization
- Improved dataset loading with caching support
- Enhanced documentation with more examples

### Fixed

- Memory optimization for large artist collections
- Improved error messaging for missing artists

## [1.0.0] - 2024-10-01

### Added

- Initial release
- Basic artist work extraction from WikiArt
- Genre and style analysis
- Temporal distribution analysis
- Command-line interface
- MIT License
- Comprehensive README
- Basic test suite

### Infrastructure

- setuptools configuration
- requirements.txt with core dependencies
- Git repository initialization
- Basic documentation

---

## Upgrade Guide

### From 3.6.0 to 3.7.0

One breaking behavioral change: `ColorNamer.name()` now raises `ValueError`
instead of `RuntimeError` when no match is found. Callers catching
`RuntimeError` must update their exception handlers. Other behavioral
differences:

- `compare_palettes` and `palette_to_prompt_keywords` now return neutral values
  for empty input instead of raising exceptions.
- `ColorNamer` methods `closest_pigment`, `translate`, and
  `historical_pigment_probability` no longer mutate `self.vocabulary`. Instances
  are now safe to share across threads for read-only operations.
- Integration tests are deselected by default. Run them explicitly with
  `pytest -m integration` or set the `RUN_INTEGRATION=1` environment variable.

### From 3.3.x to 3.4.0

No breaking changes. New imports available:

- `from renoir.color import PromptGenerator`

New `ColorNamer` methods: `translate()`, `translate_all_vocabularies()`, `historical_pigment_probability()`

New `ColorAnalyzer` methods: `palette_earth_movers_distance()`, `calculate_color_complexity()`, `colour_provenance_score()`

### From 3.0.0 to 3.0.1

No breaking changes. All existing code will continue to work. New error handling may surface previously silent errors, which is intentional for better reliability.

### From 2.0.0 to 3.0.0

New color analysis features are additive. Existing code continues to work unchanged. To use new features:

```python
from renoir.color import ColorExtractor, ColorAnalyzer, ColorVisualizer
```

### From 1.0.0 to 2.0.0

Visualization features are optional. Install with `pip install 'renoir-wikiart[visualization]'` to enable plotting methods.

---

## Links

- [PyPI Package](https://pypi.org/project/renoir-wikiart/)
- [GitHub Repository](https://github.com/MichailSemoglou/renoir)
- [Documentation](https://renoir-wikiart.readthedocs.io)
- [Issue Tracker](https://github.com/MichailSemoglou/renoir/issues)
- [Zenodo DOI](https://doi.org/10.5281/zenodo.17355170)
