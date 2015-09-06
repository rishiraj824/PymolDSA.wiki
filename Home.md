Project ProtPlot

1. The original Files are already known. They basically connect to the mySQL database using the connector mySQLdb and supports a menu driven program to traverse and search the database and finally to display the results.

2. In the 'fetch and render' commit is a file named 'fetch.py'. This script must be run when the user selects any pdb file from the database or adds his own database entry.
Fetch.py downloads the file from the url and names it as per choice. Further it launches pymol and renders the given pdb file.

3. In the 'Function modules'commit, the file named 'menu.py' controls the call to all the modules that are responsible for displaying the information about the protein from pdb. Some modules need to be updated. But that will be updated later.

4. In the 'Menu for Protein Functions' commit, menu-func.py is the menu for calling the protein functions. However, it does not call any function at the moment. Join menu-func.py and menu.py to get the desired program.
This final joined function must be appended to the main program as soon as the program renders the pdb in PyMol.  

 