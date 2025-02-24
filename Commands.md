Contains documentation on all of the commands in CPM
## version
Logs the current version of cpm
#### Usage
```
cpm version
```
## init
Initializes a new C/C++ project
#### Usage
```
cpm init [language]
```
#### Arguments
- `language`: what language the project is based in
- - `c`
- - `cpp`
- - `c++` (alias for cpp)
#### Prompts
- `Project Name`: What the name of your project is
- `Project Structure`: The structure of your project
- - `executable`: for creating executables
- - `simple`: no fancy structure, just a file in the current directory
- `Git Support`: Create files for supporting git in a repository
## fpair
Create a header-source file pair in project
#### Usage
```
cpm fpair [sub-command] [file names]
```
#### Arguments
- `sub-command`: what sub-command of fpair to use
- - `create`: creates a new fpair
- - `remove`: removes existing fpair
- `file names`: names of files
#### Flags
- `--hpp`: use `.hpp` for header files instead of `.h`
- - Note: `remove` sub-command automatically deletes `.h` and `.hpp` files with matching names
## class
Create a header-source file pair with a class (C++ ONLY)
Any pre-existing header/source files with the same names will be overwritten
#### Usage
```
cpm class [names]
```
#### Arguments
- `names`: the names for the files (auto capitalization will be performed for class names)
#### Flags
- `-p=[parent file name]`: specify parent class file to inherit from
- - `--private`: inherit private aspects of parent class
- - `--protected`: inherit protected aspects of parent class
- - Note: this will automatically change all `private` aspects in the parent class to `protected` unless protected already exists within the parent class
- `--singleton`: create singletons
- `--interface`: create interface
- - First argument is treated as class to be created
- - Following arguments are treated as functions to add to interface
- `--hpp`: use `.hpp` for header files instead of `.h`
## struct
Create a header-source file pair with a struct
Any pre-existing header/source files with the same names will be overwritten
#### Usage
```
cpm struct [names]
```
#### Arguments
- `names`: the names for the files (auto capitalization will be performed for struct names)
#### Flags
- `-p=[parent file name]`: specify parent struct file to inherit from
- `--hpp`: use `.hpp` for header files instead of `.h`
## config
Edit configuration variables to customize experience
#### Usage
```
cpm config [sub-command] [key] {value}
```
#### Arguments
- `sub-command`: what sub-command of config to use
- - `set`: set the value of a `key` to `value`
- - - `value` argument is required
- - `remove`: remove `key` from config
- - - `value` argument is not required
#### Config Variables
- logger
- - `color_success`
- - `color_error`
- - `color_warn`
- - `color_theme`
- - `color_count`
- - `color_prompt`
- - `color_execute`
- other
- - `default_structure`: default structure in `create` command
## help
Contains / has links to information sources for CPM
#### Usage
```
cpm help
```