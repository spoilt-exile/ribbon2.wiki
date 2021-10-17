## General

IO module designed to import plain text files from fs. After importing it's content module removes file.

**Id**: `import-plain`  
**Type**: `IMPORT`,  
**Protocol**: `plain`  
**Module class**: `tk.freaxsoftware.ribbon2.io.importer.plain.PlainImporter`  

## Configuration

Following config params required for this IO module:
* `plainFolderPath` - path to folder with files to import;
* `plainFileMask` - mask to designate files to import;
* `generalDirectory` - directory to import messages;
* `generalTimeout` - timeout in minutes between import runs;
