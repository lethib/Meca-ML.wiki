# Meca-ML - GitLab repository explanations

This GitLab repository is devided into 4 main folders which will have their own explanations. This repository contains only **python scripts**, **jupyter notebooks** and **lammps input files**. As output files are often heavy-weight, it is useless to push them on this repository.

The concerned folders are the following ones: 
- [avg_yy_strain-vs-separation](#avgyystrain-vs-separation)
- [fy-vs-i_atoms](#fy-vs-iatoms)
- [pot-comparaison](#pot-comparaison)
- [pyy-vs-ly](#pyy-vs-ly)

Each folder contains a **jupyter notebook** that explains in more details the `python` scripts.

## avg_yy_strain-vs-separation

This folder contains the scripts to plot the average yy strain versus separation for a crack. Ploting this graph was the first idea that we had to identify the parameters that we have to study. We defined a little box at the tip of the virtual crack zone and the idea was to observe the results of the strain with the box elongation. Read the [`code_explanation.ipynb`](https://github.com/lethib/Meca-ML/blob/main/avg_yy_strain-vs-separation/code_explanation.ipynb) notebook for further explanations.

## fy-vs-i_atoms

This folder contains the scripts to plot fy values versus the atoms id. It was mainly used to watch the force values repartition between all the atoms (see if we have an homogeneous repartition or not). Read the [`code_explanation.ipynb`](https://github.com/lethib/Meca-ML/blob/main/fy-vs-i_atoms/code_explanation.ipynb) notebook for further explanations.

## pot-comparaison

This folder is mainly about the section 4 of the [report](https://github.com/lethib/Meca-ML/blob/main/rapport_V1.pdf). We compare 3 different potentials with their mechanical constants. Each potential has its own folder that contains **lammps input files** to run a simple molecular dynamic simulation which is a relaxation. 

The `data.py` and `graph.py` files are used to compare the atomic energy versus the atomic volume of each potentials. Everything is detailed in the `comparaison.ipynb` notebook (in French).

The [calc_elastic_const](https://github.com/lethib/Meca-ML/tree/main/pot-comparaison/calc_elastic_const) folder contains scripts that must be used to calculate those mechanical constants. So to calculate them for each potential, it is necessary to put the `dump.file` (the LAMMPS output file) inside the [calc_elastic_const](https://github.com/lethib/Meca-ML/tree/main/pot-comparaison/calc_elastic_const) folder. *It might be necessary to modify the `.mod` file for each potential.*

**The Machine-Learning Potential must be initiazed (`kim init ...`) for each tests ! So the `displace.mod` file must be modify.**

Finally, the `run-elastic-kim.sh` is the script file with the correct LAMMPS command to run the Machine-Learning Potential on the **dahu** cluster. 

## pyy-vs-ly

This folder contains the scripts to plot pyy (average pressure along the y axis) values versus ly (box elongation along the y axis) values. Read the [`code_explanation.ipynb`](https://github.com/lethib/Meca-ML/blob/main/pyy-vs-ly/code_explanation.ipynb) notebook for further explanations.
