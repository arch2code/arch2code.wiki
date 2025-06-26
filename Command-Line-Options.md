# Introduction
Arch2code is run in multiple modes. 
1. New Project Creation
1. Database creation
1. File creation
1. File processing

# Common options
## --db <dbfile>
This provides path to SQLite database file for either creation or use. It is recommended that
the database file is at the root of the workspace
## --readonly
May be abbreviated to `-r` will open the file in read only mode. This option should be used 
for any file creation or File processing modes

# New Project Creation
## --newProject
This option will take you through step by step process to create a new project
This should be run at the root directory of the project

# Database Creation
The database creation must have the `--db` option set.
## --yaml <projectFile>
This is the path to the
[Project File](Yaml-Project-File), which is the basis of the project definition


# File Creation
File creation mode must have `--db` and `-readonly` flags specified
## --newModule
This is used to create any necessary file shells for the project
## --overwrite
This option will force overwrite existing files - use with care. Without this option
only missing files will be created.
# File Processing
All file creation operations must have `--db` and `-readonly` flags specified
## --instances <instanceList>
A list of instances in the design to be used for generation. If omitted, all instance are used.
## --file <filename>
This is used to specify file to be operated on by the generators
## --systemc
May be abbreviated to `-sc`. This option must be specified for SystemC file processing and triggers the use of SystemC template configuration

## --systemVerilogGenerator
May be abbreviated to `-sv`. This option must be specified for System Verilog file processing and triggers the use of System Verilog template configuration

## --docgen
### --docout
Specify the document output file
### --instance
Specify the instance to document, if omitted defaults to the top level
### --depth
Specify the depth to document, 1=instance block definition and contained instances, but no details of contained instances 

