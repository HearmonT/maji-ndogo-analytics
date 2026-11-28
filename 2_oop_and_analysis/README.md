# Data That Defends Itself: Hardening Maji Ndogo's Farm Survey into a Production-Ready Pipeline

## The Business Problem

Maji Ndogo's agricultural survey is scaling from a 5,654-record pilot toward a national registry targeting one million fields, and the initial prototype could not survive multi-engineer development or production load. Three concrete risks threatened Ministry operations:

1. **Silent data corruption:** Every field record lived as a loose Python dictionary. Nothing stopped a malfunctioning sensor from writing a `Pollution_level` of `7.5` or `7,000` on a `0–1` scale, quietly skewing regional averages and misdirecting public budgets.
2. **Lookup degradation at scale:** Checking fields sequentially from index zero works on 5,654 rows, but linear scans degrade directly with dataset size—leaving field inspectors waiting on lookups once the registry scales toward a million plots.
3. **Fragmented, unclean decision data on a deadline:** Survey records sat split across four raw SQLite tables with swapped export columns (`Crop_type` and `Annual_yield`), inverted elevation signs, and misspelled crop names (`teaa`, `wheatn`, `cassaval`) while the Minister required a defensible highland planting recommendation by Friday morning.

This engagement replaced throwaway scripts with validated domain objects, scalable search and ranking algorithms, and a reproducible SQL-to-Pandas pipeline that a five-engineer team can safely extend.

## The Tech Stack

Ordered by architectural weight for maintainability, data integrity, and scalable querying:

* **Object-Oriented Python (Encapsulation, Inheritance, Polymorphism, ABCs):** Replaces raw dictionaries with a self-validating `Field` base class (`@property` guard), crop-specific pricing subclasses (`TeaField`, `CoffeeField`, `WheatField`), an `AbstractCropField` interface contract, a centralized `build_field()` factory, and a polymorphic `FieldRegistry` aggregator.
* **Core Algorithms & Complexity Analysis:** Recursive merge sort ($O(n \log n)$), binary search ($O(\log n)$ comparisons vs. $O(n)$ linear scans), and functional `filter`/`map` pipelines with `lambda` expressions for dynamic pollution flagging and harvest projection.
* **Pandas & SQLAlchemy (SQLite):** Consolidates four normalized survey tables (`geographic_features`, `weather_features`, `soil_and_crop_features`, `farm_management_features`) into a single 5,654 × 18 analytical DataFrame for deterministic cleaning, grouped aggregation, and multi-condition filtering.
* **Engineering Standards & Git Workflow:** PEP 8 naming, PEP 257 docstrings across all classes and methods, `.gitignore` enforcement excluding raw `.db` files, and scoped atomic commits.

## The Deliverable

### 1. Ranking and Lookups Built for Scale
A lineaar scan over 5,654 fields requires up to 5,654 checks—and up to one million after national expansion. Sorting once with recursive merge sort ($O(n \log n)$) ranks top harvests (`[2.2088, 1.2776, 1.0699]`) and enables binary search to locate Field `30629` (`Annual_yield = 1.0699`) by halving the search space in ~13 comparisons today and ~20 comparisons at one million records.

![Recursive merge sort and binary search scaling across survey records](images/01-binary-search-merge-sort.png)

### 2. Self-Validating Objects That Reject Bad Data at Entry
Encapsulating `pollution_level` behind a `@property` setter forces every write through range validation `[0, 1]`. Passing an impossible reading of `7.5` raises `ValueError: Pollution level must be between 0 and 1.` immediately at instantiation—treating loud failure at the boundary as a protection against silent average distortion.

![Field property setter rejecting out-of-range pollution value](images/02-field-pollution-guard.png)

### 3. Enforced Class Contracts and Crop-Specific Pricing
`AbstractCropField(ABC)` raises a `TypeError` if any developer attempts to instantiate an incomplete crop class without implementing `crop_name()`. Concrete subclasses (`TeaField` at $1,180/ton, `CoffeeField` at $2,400/ton, `WheatField` at $320/ton) inherit yield calculation cleanly and price harvests independently—such as Field `39924` projecting `$2,607.80` in tea revenue.

![Abstract base class enforcement and subclass revenue calculation](images/03-abc-and-subclasses.png)

### 4. Polymorphic Aggregation Across All 5,654 Survey Records
Passing raw survey dictionaries through `build_field()` into `FieldRegistry` excludes unpriced crops cleanly and aggregates all 2,840 priced fields through one uniform interface—producing `6,103.59` tonnes of projected yield and `$6,412,228.00` in projected revenue with zero `if/elif` type checks inside the registry.

![FieldRegistry aggregating 2,840 priced fields across 5,654 records](images/04-registry-aggregation.png)

### 5. Traceable Highland Planting Recommendation
Joining all four SQLite tables on `Field_ID`, reversing swapped export columns, taking absolute elevations, and correcting crop typos establishes a single auditable dataset. Grouped analysis confirms **tea** leads all crops in above-average `Standard_yield` plots (averaging `775.21m` elevation and `1,534.51mm` rainfall, aligned with top-fertility `Silt` at `0.653` and `Volcanic` soil at `0.649`), while `find_good_conditions()` narrows 5,654 records down to the exact **14 priority plots** satisfying all four criteria simultaneously (`Crop_type == 'tea'`, yield above tea's own mean, `12°C–15°C` inclusive average temperature, and `Pollution_level < 0.0001`).

![Pandas pipeline identifying tea and isolating 14 priority highland plots](images/05-tea-recommendation-pipeline.png)

### 6. Disciplined Git History
Work was shipped in scoped, descriptive commits with `.gitignore` blocking raw `.db` databases and cache directories from version control.

![Scoped Git commit history via git log --oneline](images/06-git-commit-history.png)

## The "So What?"

* **Multi-engineer safety by default:** Replacing dictionaries with `@property`-validated classes, ABC contracts, and a polymorphic `FieldRegistry` prevents corrupt sensor data from distorting `$6.41M` in projected revenue across 2,840 priced fields.
* **Built to absorb 175× growth:** Moving from $O(n)$ scans to $O(n \log n)$ sorting and logarithmic halving cuts worst-case lookup comparisons from 1,000,000 down to ~20 at national scale.
* **A decision the Minister can audit:** Every step from four raw SQLite tables to the **tea** recommendation and its exact **14 clean, high-yield highland plots** is reproducible in code—zero manual spreadsheets, zero guesswork.
