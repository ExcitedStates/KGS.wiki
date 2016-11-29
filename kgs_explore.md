`kgs_explore` takes a prepared structure file (see [How to prepare KGS input](https://github.com/ExcitedStates/KGS/wiki/KGS-input#how-to-prepare-a-pdb-file-as-input-for-kgs)) and performs random sampling around it. 

# Example

```bash
wget https://files.rcsb.org/view/2B6G.pdb   # Download VTS1/Sam domain
kgs_prepare.py 2B6G.pdb                     # Check integrity and add hbond constraints
mkdir output                                # KGS can't figure out how to create a directory yet
kgs_explore --initial 2B6G.kgs.pdb          # Perform random exploration 
pymol output/2B6G.kgs_new_*.pdb             # Open generated files in pymol
```

# Related publications
* Fonseca, R., van den Bedem, H. & Bernauer, J. KGSrna: Probing RNA native conformational ensembles with structural constraints. (2016) J. Comput. Biol.
* Pachov, D.V., Fonseca, R., Arnol, D., Bernauer, J. & van den Bedem, H.  Coupled motions in β2AR:Gαs conformational ensembles. (2016) J. Chem. Theory Comput. 
* Pachov, D. V. & van den Bedem, H. Nullspace sampling with holonomic constraints reveals molecular mechanisms of protein Gαs. PLoS Comput. Biol.  11:e1004361 (2015)
* Fonseca, R., van den Bedem, H. & Bernauer, J. Efficient 3D kinematics-based sampling for nucleic acids. RECOMB (2015)
* Fonseca, R., Pachov, D. V., Bernauer, J. & van den Bedem, H. Characterizing RNA ensembles from NMR data with kinematic models. Nucl. Acids Res. 42:9562-9572 (2014)