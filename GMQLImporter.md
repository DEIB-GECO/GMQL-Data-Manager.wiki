GMQLImporter is the tool we use in the GMQL project to systematically import datasets from publicly available databanks towards its integration for GMQL querying. To handle any type of data source, the process of importation has been abstracted into a general structure that can fit potentially any dataset available and import it as a GDM dataset into GMQL. GMQLImporter receives a configuration file with the needed information to perform the import. The tool uses a database where records the configuration files used when running and allows easy control of changes in the GMQL repository. 

The overall process is divided in 4 main parts:
1. __Initialization__

  GMQLImporter reads its configuration file, gets the sources and datasets that are going to be imported and it registers them into the database. This process is general for any source.
  
2. [__Download__](https://github.com/DEIB-GECO/GMQL-Importer/wiki/Download)

  In this step the connection to the source’s server is carried out, allowing the download of
the files that compose the desired dataset. The download has to ensure only needed files are downloaded, in short, not to download the same file 2 times when updating the local copy of the data and to know which files are outdated or the ones that are no longer used in the source’s datasets. For this management, the source should provide ideally with file size, file last modification date and the file’s hash but even with one of those attributes the updating process could be done.
Download procedure depends more in the source than the dataset itself, therefore different download methods can be implemented for different sources.

3. __Transform__

  Transformation in this context means to modify the data to be queried seamlessly not caring about the source’s differences, an important step for the correct transformation is done at metadata level, where the metadata names have to be standardized by modifying them if needed. Following this logic, the metadata from different sources could be used equally when the real attribute represented by it is the same or can be related. GMQLImporter gives the general tools for the correct transformation of the region data and their metadata. First ensures the genomic data and their metadata are in a GDM compatible format therefore performs if needed modification of the original sources’ files into GDM format. Once the NGS data and metadata are GDM friendly the transformation process checks for the region data to fulfill the dataset schema and the metadata to be revised and modified if needed for importing it. The transformation into GDM depends in the source’s original files thus different transformation to GDM methods can be implemented, while the checking for schema file, and standardization of metadata or region data are done always for GDM files. The transformation process is divided then in the step to transform into GDM and after the standardization of the files.
  
4. __Load__

  This is the final step of the overall process, and it uses the interface from GMQLRepository to import data into GMQL to be queried. This part always loads GDM data files into GMQLRepository, and therefore is generic for every source or dataset.