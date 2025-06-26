# Overview
The generation of SystemC and System Verilog files is performed with templates.
A default set of templates is provided with Arch2Code. For many usecases these can be used as is.
Users can add additional templates as needed

# File level parameters
File level parameters for the generation is supplied via a comment in the file.
`// GENERATED_CODE_PARAM` is parsed by the tool chain with any options specified after.
It should be noted that the default shells provided should correctly prepopulate this.


## --block=<block>
This specifies block generation mode is used for any block specific files. The block name should be provided.
This option is common to System Verilog and SystemC.
## --context=<yaml>
For System Verilog modules and C++ includes the context reflects the source yaml file.
## --variant
Only valid for block mode. Allows the identification of varient
## --inst
Only valid for block mode. Allows specifying the instance name
## --importPackages
SystemVerilog only, this is a list that defines all packages to import. This allows specifying packages outside 
of Arch2Code managed packages
## --project
List of projects that this file belongs to if current project does not match ignore file
## --hierarchy
Generate in hierarchy mode. This is used mainly for build related files
## --scope
For hierarchy mode, identifies the scope eg top
## --mode
Allows specifying additional parameter for generator control

# Section parameters
The section drive the actual text generation.
Generated code is surrounded by
`// GENERATED_CODE_BEGIN <options>` and `// GENERATED_CODE_END`
comments. The options are as follows
## --template
This controls which template is used for generation and should match the mapping 
provided in the template configuration files (eg cppConfig.yaml)
## --section
Controls what section of a given template should be used for generation
## --noExternalComments
For multi target project do not put external blocks in comment. This is used to prevent 
source or destination comments (useful for tool tips) from changing when you 
compile different projects
## --handler
This defaults to generic, which should be fine for most use cases. Gernerally this should not be used.

## --fileMapKey
This is used to control the generation of includes/modules. It must match project file fileMap key plus _ and ext.
The blank templated files should set this up correctly.


         
