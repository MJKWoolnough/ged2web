# ged2web
--
Ged2Web converts a GEDCOM file into a SPA webpage that can be simply added to any existing website

## Usage

The flags in full, are:

```
  -H    create full HTML file
  -i string
        gedcom file (default "-")
  -m    just create gecom module
  -o string
        output file (default "-")
```

## Example

A normal example of usage, to generate a full HTML SPA from a gedcom file, would be done with the following command:

```bash
./ged2web -i myFamily.ged -o familytree.html -H
```

