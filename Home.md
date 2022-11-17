# Welcome to the NUCPLOT Installation For Dummies (Mac)!
_Steps adapted from Nicholas Luscombe & Roman Laskowski **[README](https://github.com/Bofill-De-Ros-Lab/NUCPLOT-Installation-For-Dummies/blob/main/README_Xavi)** file_

## INSTALLATION OF PROGRAMS
### Preliminary steps
1. Download the code from [https://www.ebi.ac.uk/thornton-srv/software/NUCPLOT/](https://www.ebi.ac.uk/thornton-srv/software/NUCPLOT/)
2. Unzip **hbplus.tar.gz**, and put them in your desired location in my case `"~/Users/bofillderosf/Desktop/programs/hbplus"`
3. Unzip **nucplot.tar.gz**, and put them in your desired location in my case `"~/Users/bofillderosf/Desktop/programs/nucplot"`

### Compiling the programs
4. Compiling HBPLUS `cd ~/Desktop/programs/hbplus/`
5. Compiling HBPLUS `make`
6. `cd ../`
7. Compiling NUCPLOT `cc -o nucplot nucplot.c -lm`
8. Compiling NUCPLOT `cc -o hbadd hbadd.c -lm`

### Het Group Dictionary
9. Download from [https://files.wwpdb.org/pub/pdb/data/monomers/components.cif](https://files.wwpdb.org/pub/pdb/data/monomers/components.cif) **components.cif**
10. Place **components.cif** inside `"~/Users/bofillderosf/Desktop/programs/nucplot"` folder

### Assignment of aliases/logical names
11. Create **.bashrc** (I didn't have it) using `touch ~/.bashrc`
12. Create **.cshrc** (I didn't have it) using `touch ~/.cshrc`
13. Check the newly created files using `ls -lha` to see the hidden files
14. Edit **.bashrc** using `nano ~/.bashrc`
15. Paste the following:
```
# NUCPLOT
# -------
export nucdir='/Users/bofillderosf/Desktop/programs/nucplot'
alias  nucplot=$nucdir'/nucplot.scr'
alias  nuconly=$nucdir'/nuconly.scr'

# HBPLUS
# ------
export hbdir='/Users/bofillderosf/Desktop/programs/hbplus'
alias  hbplus=$hbdir'/hbplus'
```
16. Save using **^O WriteOut** `control+O` and `return`, then exit using **^X Exit** `control+X`
17. Edit **.cshrc** using `nano ~/.cshrc`
18. Paste the following:
```
# NUCPLOT
# -------
set nucdir = '/Users/bofillderosf/Desktop/programs/nucplot'
setenv nucdir '/Users/bofillderosf/Desktop/programs/nucplot'
alias nucplot $nucdir'/nucplot.scr'

# HBPLUS
# ------
set hbdir = '/Users/bofillderosf/Desktop/programs/hbplus'
setenv hbdir '/Users/bofillderosf/Desktop/programs/hbplus'
alias hbplus $hbdir'/hbplus'
```
19. Save using **^O WriteOut** `control+O` and `return`, then exit using **^X Exit** `control+X`
20. After editing the **.bashrc** and **.cshrc** files set it up using `source .bashrc`

## RUNNING NUCPLOT
### Running NUCPLOT
* Run `nucplot [pdb filename]` for example `nucplot ~/Desktop/programs/data/7yyn.pdb`
* Output 1: `nucplot.ps` (will be found in home directory)
* Output 2: `7yyn.bond` (will be found in home directory) is a text file containing a list of interactions shown on the plot, where 7yyn is the PDB code.
* Learn more about the settings in the **[README](https://github.com/Bofill-De-Ros-Lab/NUCPLOT-Installation-For-Dummies/blob/main/README_Xavi)** file
* Also: [http://www.csb.yale.edu/userguides/graphics/nucplot/contents.html](http://www.csb.yale.edu/userguides/graphics/nucplot/contents.html)