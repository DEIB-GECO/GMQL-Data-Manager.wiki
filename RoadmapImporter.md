# RoadmapImporter
The RoadmapImporter modules (i.e., RoadmapDownloader, RoadmapTransformer) are the GMQL-Importer modules used to download and transform the [Roadmap Epigenomics Project](http://www.roadmapepigenomics.org/).

## Using the modules
The RoadmapDownloader modules can be used adding the following tag in the source section of the configuration XML:
```XML
<downloader>it.polimi.genomics.importer.RoadmapImporter.RoadmapDownloader</downloader>
```
The RoadmapTransformer modules can be used adding the following tag in the source section of the configuration XML:
```XML
<transformer>it.polimi.genomics.importer.RoadmapImporter.RoadmapTransformer</transformer>
```

## Google API
The RoadmapDownloader module requires using the Google Spreadsheet API to download some metadata. Before access to the services provided by the API, the application must authenticate itself using the OAuth2 protocol. In order to do so are required:
1. a .json file containing the information used to authenticate the application;
2. a directory where to store the credentials obtained after the authentication.
The file can be provided by using _client_secrets_path_ source parameter in the XML configuration file. 
For example, if the .json file containing the authentication information is _/home/user/GMQL-Importer/client_secrets.json_, in the source section of the configuration XML I should add the tags:
```XML
<parameter>
  <key>client_secrets_path</key>
  <value>/home/mologni/GMQL-Importer/client_secrets.json</value>
</parameter>
```
It's highly raccomanded to use the [.json file]( GMQL-Importer/client_secrets.json) provided in the project repository.
The directory to use to store credentials can be set in the source section of the configuration XML using the _credential_directory_ parameter.
For example, if you want to use the directory _/home/user/GMQL-Importer/.credentials/sheets.googleapis.com-GMQL-importer/_ to store the directory, you have to include in the source section of the configuration XML the tags:
```XML
<parameter>
  <key>credential_directory</key>
  <value>/home/mologni/GMQL-Importer/.credentials/sheets.googleapis.com-GMQL-importer/</value>
</parameter>
```
If you do not specify any .json using the _client_secrets_path_ source parameter the program will seach a file named _client_secrets.json_ in the [current working directory](https://en.wikipedia.org/wiki/Working_directory) of the program by default. If the file is not found, the authentication process fail since the API isn't able to identify the application that request access to its services.
If you do not specify any path where store the credentials using the _credential_directory_ parameter, the program will use the [current working directory](https://en.wikipedia.org/wiki/Working_directory) of the program by default. If the specified directory does not exist, the authentication process fails. If in the current store credentials directory are already present some directory, that credentials will be used. Else a login page is automatically opened in the default browser and the user should log in using a valid Google account. Credentials expire periodically and they are automatically replaced without the need to log in again with a Google account. The credentials are stored in a file called _StoredCredential_. If you are running the program in an environment devoided of any web browser, you cud use the [credentials]( GMQL-Importer/.credentials/sheets.googleapis.com-GMQL-importer/StoredCredential) provided in the repository.

