# LCZgenerator (OpenFOAM Case Builder)

This tool generates a fully OpenFOAM-ready LCZ case folder:
- `0/`, `constant/`, `system/`
- regions: `air`, `buildings`, `ground`
- geometry + `topoSetDict` + static files (fvSolution, fvSchemes, etc...)

## Run the app (Linux)
Download the Linux binary from the GitHub Releases page (recommended), then:

```bash
chmod +x LCZCaseBuilder
./LCZCaseBuilder

## Run the OpenFOAM Case (in the good folder)

chmod +x run
./run
