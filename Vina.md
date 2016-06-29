## Vina 
* Handles --out and --log parameters by default
* Multiple ligands per receptor is supported. Filename of ligands are not required to follow the format ligand_xx.pdbqt. If it is uploaded under ligand then it will be considered as one. based on [Vina Bash Script](http://vina.scripps.edu/vina_screen_local.sh)

### Output directory structure (inside VinaOutput_xx.zip)
- ` output/ligand_name/out.pdbqt`
- ` output/ligand_name/log.txt`
            

## Vina_split
* Zips all produced files