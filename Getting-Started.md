## Getting Started

Rsyn was tested in Ubuntu 16.04.2 LST and compiled with g++ 5.4.0.
```sh
$ git clone https://github.com/rsyn/rsyn-x.git
$ cd rsyn-x/x/bin/
$ sudo ../../rsyn/script/install-libs.sh
$ make all 
$ make rgui 
```
[Bash script to install Rsyn dependencies](https://github.com/rsyn/rsyn-x/blob/master/rsyn/script/install-libs.sh)

#### Opening a design in Rsyn Graphics User Interface:
 * File -> Run Script (Ctrl+R)
 * Go to *rsyn-x/x/demo/simple* directory
 * Open simple.rsyn file
 * Rsyn GUI shows the simple circuit

###### Tip: 
* Selecting a cell: *shift+left click*
* Moving a cell: Keep *shift key* pressed ->  *left click* on a cell -> *move the mouse*

#### Running with command-line mode:	
  * GUI is not available in command-line mode

```sh
$ make rscript script=../demo/simple/simple.rsyn
```