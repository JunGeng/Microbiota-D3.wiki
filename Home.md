Documentations for the Microbiota-D3 project.

## Guidelines

#### General guidelines for Microbiota modeling pipeline on GitHub

- Two levels of biomass object equations: one master biomass and several macro-molecular pool reactions
- Energy cost is considered only in the master biomass equation
- Put scripts under `code` directory, and data files under `data` directory in the repo
- Keep identical subfolders (biomass, media) in `code` and `data` folders
- Update file/code changes to the README files in `code` and `data` folders
- Store data files in `tsv` format whenever possible

#### Code development and implementation plan:

- If possible, try to be compatible with both RAVEN and Cobrapy 
- If not possible, support Cobrapy only
- Arrange code as script files for specific tasks (e.g. addBiomassEqns)
- Access files using relative path
- Biomass module
    - Assign the generated metabolic network into Cytosol compartment [c]
    - Generate biomass equations for each species, based on Biomass component templates
    - Add exchange/transport reactions according to the specific defined medium
    - Run simulation and gap-filling


## To do:
- Provide template biomass components with MetaCyc met ids
- Convert metabolites in the four template models into MetaCyc ids
