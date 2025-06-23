# Overview
The yaml project file is the top level definition of the project. It references the data schema as well as other configuration information for the project. The project file can be included in higher level project files. In this case, only the `projectFiles:` key is parsed


## projectName: 
The project name is used in multiple places in the project

## projectFiles:
The projectFiles are a list of the regular yaml files that are parsed to generate the database. Note that lower level yaml files can add attitional yaml files to be parsed
relative path names are resolved based on location of project file (this includes sub projects)

## addressControl: 
The addressControl file contains all the information to resolve all the addresses 

## topInstance: 
This key indicates the top level block of the design

## dirs: 
This is list of locations that can be referenced as base path in fileMap section. The only required key is root.
An additional key a2c is automatically created and is the path to the arch2code directory structure. A path can be started with `$<key>` to perform path substitution
```yaml
dirs:
  root: ../..    # project root directory relative to project file - required  
  base: $root/includes  
  model: $root/model
```
## Template configuration
There is a per generated language mapping file that defines how sections->generator templates are handled. These config files are used to link generated sections to the python. 
The set of template configuration files are optional. These should only be used if you need to
override the default settings. The main reason to override is if you
have added your own custom template files
### docConfig:
Optional key to specify the document template config. Default value is `$a2c/pro/config/docConfig.yaml`
### cppConfig: 
Optional key to specify the SystemC template config. Default value is `$a2c/pro/config/cppConfig.yaml`
### svConfig:
Optional key to specify the System Verilog template config. Default value is `$a2c/pro/config/svConfig.yaml`

## fileGeneration:
The fileGeneration section provides information about project directory structure to simplify the maintenance of the project. This allows generation of files for new blocks. Note that directory structure will mirror 
architecture hierarchy.
### template: 
This is the path to template for file generation, typically this is
`$a2c/templates/fileGen/fileGen.py`

### topModuleDir: 
This allows for special case for the top most block as top is special case in the hierarchy define sub directory where top file goes (optional, defaults to top)
### fileMap:
fileMap provides information for how to create all the appropriate implementation files. The fileMap section 
contains a set of keys, one per file type. The keys correspond to different file types understood by the fileGen 
process. Valid keys are as follows
| key | Ext | Mode | Description   |
| ------ | -- | -- | ------------- |
| blockBase  | hdr,src   | block | C++ interface base classes for a block | 
| block      | hdr,src   | block | C++ block implementation shell | 
| rtlModule  | sv        | block | RTL block implementation shell | 
| vlSvWrap   | sv,hdr    | block | Verilator wrapper | 
| vlSvWrap   | svVariant | block | Verilator varient wrapper | 
| tandem     | hdr,src   | block | a2cPro Tandem wrappers | 
| tbConfig   | src       | block | C++ standalone testbench configuration | 
| testBench  | hdr,src   | block | C++ testbench implementation shell | 
| tbExternal | hdr,src   | block | C++ testbench interface wrappers | 
| include    | hdr,src   | context | C++ include files | 
| includeFW  | hdr,src   | context |  C++ Firmware include files | 
| package    | sv        | context | RTL include files | 

Each key contains a list of parameters that drive the
file generation. File names generated `[basePath]\[objectPath]\[objectName][name].[ext]`
#### mode:
Generation has 2 modes, `block` and `context`.

Block mode creates a file per design block. The design block name becomes the `objectName` part of the filename.
The `objectPath` reflects the block heirarchy
In block mode the `cond:` depend on the block definition.

Context mode creates a file per yaml file. The yaml file name becomes the `objectName` part of the filename.
The `objectPath` reflects the yaml heirarchy
In context mode the `cond:` field depend on yaml file data.
Context mode is typically used for includes/packages

#### name:
This is part of the file after the object name.

#### basePath:
This is the path to the file based on the `dirs:` section

#### ext:
This contains a set of keys appropriate for the various file extensions generated as per table above

#### fileCopyrightStatement:
This is a copyright statement that is added to all generated files. This should conform to whatever your 
project or company requires

### fileMap Example
```yaml
fileGeneration:
  template: $a2c/templates/fileGen/fileGen.py
  topModuleDir: top   
  fileMap:
    blockBase: 
      name: "_base" 
      ext: {hdr: "h"} 
      cond: {hasMdl: true} #if the block has the attribute hasMdl: true then generate the block
      mode: block 
      basePath: base 
      desc: "Module Base class header file"
    block: 
      name: ""
      ext: {hdr: "h", src: "cpp"}
      cond: {hasMdl: true}
      mode: block
      basePath: model
      desc: "Model implementation file"
    include: 
      name : "Includes"
      ext: {hdr: "h", src: "cpp"}
      cond: {smartInclude: true} # only add includes based on dependency
      mode: context
      basePath: model
      desc: "yaml based include file"
   # standard copyright statement to be added to all generated files - change to suite your company
  fileCopyrightStatement: "copyright the arch2code project contributors, see https://github.com/arch2code/arch2code/src/main/LICENSE"

```
# Address generation
The arch2code provides the capability to manage all the addresses used in the system. The address generation is defined by the addressControl file specified in the project file 