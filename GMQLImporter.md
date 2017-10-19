GMQLImporter is the tool we use in the GMQL project to systematically import datasets from publicly available databanks towards its integration for GMQL querying. To handle any type of data source, the process of importation has been abstracted into a general structure that can fit potentially any dataset available and import it as a GDM dataset into GMQL. GMQLImporter receives a configuration file with the needed information to perform the import. The tool uses a database where records the configuration files used when running and allows easy control of changes in the GMQL repository. 

The overall process is divided in 4 main parts:
1. [__Initialization__](https://github.com/DEIB-GECO/GMQL-Importer/wiki/Initialization)

2. [__Download__](https://github.com/DEIB-GECO/GMQL-Importer/wiki/Download)

3. [__Transform__](https://github.com/DEIB-GECO/GMQL-Importer/wiki/Transform)
  
4. [__Load__](https://github.com/DEIB-GECO/GMQL-Importer/wiki/Load)