# AIF_Gen_Sim Manual

This project converts digitized isotherm CSV files into AIF files. The workflow is implemented in [AIF_Gen_Sim.ipynb](AIF_Gen_Sim.ipynb) and is driven by a plain-text list of figure folders in [input.txt](input.txt).

## What the code does

The notebook scans each folder listed in `input.txt`, finds CSV files whose names start with `Figure_` and end with `.csv`, parses metadata and adsorption/desorption tables from each file, and writes an `.aif` file into a matching subfolder under `aif_output/`.

For the sample data in this workspace, the following mapping is used:

- Input CSV: [Figure_1a_Mat/Figure_1a_Mat-name_Adsorbate_298K.csv](Figure_1a_Mat/Figure_1a_Mat-name_Adsorbate_298K.csv)
- Output AIF: [aif_output/Figure_1a_Mat/Figure_1a_Mat-name_Adsorbate_298K.aif](aif_output/Figure_1a_Mat/Figure_1a_Mat-name_Adsorbate_298K.aif)

## Prerequisites

The notebook uses standard Python plus these packages:

- `pandas`
- `numpy`

It also uses the local filesystem layout shown in this workspace:

- `input.txt` at the project root
- one or more figure folders named like `Figure_*`
- a generated `aif_output/` directory

## Input file format

`input.txt` contains one folder name per line. Each entry should be a folder that exists in the project root, for example:

```text
Figure_1a_Mat
Figure_2b_SomeOtherSample
```

The notebook joins each line with the current working directory, so the folders are expected to be sibling directories of the notebook, not arbitrary absolute paths.

## CSV file format expected by the code

Each source CSV is expected to be a row-oriented text table with this general structure:

1. Metadata key/value rows at the top.
2. A row containing `Adsorption`.
3. A row containing the adsorption column labels, including pressure and loading units.
4. Numeric adsorption rows.
5. Optionally, a row containing `Desorption`.
6. If present, a desorption header row and numeric desorption rows.

The parser looks for the literal markers `Adsorption` and `Desorption` anywhere in the CSV. Everything above `Adsorption` is treated as metadata, and the rows below are treated as data blocks.

### Example layout

```text
_exptl_digitizer,Digitizer name,
digitization date,02/07/2024,
digitization software,WebPlotDigitizer_v4.6.0,
_citation_source,"Source, journal, year, etc.",
_citation_doi,doixyz,
source_Fig_no,6b,
conversion of loading, y-axis converted from mol/kg to mmol/g; x-axis converted from kPa to bar,
_exptl_p0,,

,,
Adsorption,,
pressure [bar],loading [mmol/g],
0.01,0.02
...
```

## File naming rules

The filename is not just a label; the notebook extracts semantic fields from it by splitting on underscores.

### Source CSV naming

Only files that satisfy both conditions are processed:

- filename starts with `Figure_`
- filename ends with `.csv`

The current sample file name is `Figure_1a_Mat-name_Adsorbate_298K.csv`.

### Expected token structure

The notebook assumes the basename has this underscore-delimited structure:

```text
Figure_<figure-id>_<material-id>_<adsorptive>_<temperature>K.csv
```

For the sample file:

- `Figure` is the prefix
- `1a` is the figure identifier
- `Mat-name` is the material identifier
- `Adsorbate` is the adsorptive
- `298K` is the temperature token

### Output AIF naming

The output file uses the same basename with the extension changed from `.csv` to `.aif`, and it is written under:

```text
aif_output/<figure-folder>/<same-basename>.aif
```

So the sample becomes:

```text
aif_output/Figure_1a_Mat/Figure_1a_Mat-name_Adsorbate_298K.aif
```

## Assumptions made by the code

The conversion logic makes several strong assumptions about the inputs:

- The CSV uses the first two columns for metadata and data values.
- Metadata rows appear before the `Adsorption` marker.
- The row immediately after `Adsorption` contains the pressure/loading column labels.
- Numeric adsorption data begins two rows after the `Adsorption` marker.
- If `Desorption` exists, its numeric data begins one row after the `Desorption` marker.
- Pressure and loading values are stored in the first two columns of the data blocks.
- The units row contains strings formatted like `pressure [bar]` and `loading [mmol/g]`.
- The basename tokens are in the exact underscore order the notebook expects.
- Temperature is always interpreted as Kelvin and written as `298`, `273`, etc. after stripping the trailing `K` from the filename token.
- Sample mass units are written as grams (`g`) regardless of the source file.

### Pressure handling

The code treats `_exptl_p0` specially:

- If `_exptl_p0` is present and non-empty, the written AIF stores normalized pressure values multiplied by `p0`, and also writes the `_adsorp_p0` / `_desorp_p0` columns.
- If `_exptl_p0` is blank, pressure values are written as they appear in the CSV.

## Output features

Each generated AIF file includes:

- a `data_<basename>` block header
- a human-readable comment header with digitization details
- AIF metadata fields such as:
  - `_exptl_digitizer`
  - `_citation_doi`
  - `_citation_source`
  - `_exptl_adsorptive`
  - `_exptl_temperature`
  - `_exptl_p0` when present
  - `_sample_id`
  - `_sample_material_id`
  - unit declarations for temperature, pressure, mass, and loading
- an adsorption loop
- an optional desorption loop when desorption data exists

The code also creates the target directory structure automatically if it does not already exist.

## How to run the notebook

1. Open [AIF_Gen_Sim.ipynb](AIF_Gen_Sim.ipynb).
2. Make sure `input.txt` lists the figure folders you want to process.
3. Confirm each listed folder contains CSV files whose names begin with `Figure_`.
4. Run the notebook cells from top to bottom.
5. Check the generated files in `aif_output/<figure-folder>/`.

The notebook prints progress messages while it runs, including the folder being processed, each CSV filename, the detected adsorption/desorption markers, and the final output path.

## How to add a new dataset

1. Create a new folder named after the figure group, following the existing pattern.
2. Put the digitized CSV file in that folder.
3. Ensure the filename matches the underscore-based naming convention described above.
4. Add the folder name to `input.txt` on its own line.
5. Run the notebook again.

## Common failure modes

- If `input.txt` is missing, the notebook exits immediately.
- If a folder listed in `input.txt` does not exist, it is skipped.
- If a CSV file does not contain `Adsorption`, the notebook raises an error.
- If the filename does not have the expected underscore-separated tokens, metadata extraction may fail or produce incorrect values.
- If the units row is not placed immediately after `Adsorption`, the unit parser may read the wrong row.
- If the CSV does not keep data in the first two columns, parsing will fail or produce empty arrays.

## Practical notes

The sample file in this workspace shows a no-desorption case with `_exptl_p0` left blank. In that case, the output writes adsorption pressure and loading directly from the CSV values and omits a desorption loop.

If you want to extend the notebook for a different digitization template, the most important place to check is the assumption that the file name encodes the adsorptive, temperature, and material identifier in fixed underscore positions.
