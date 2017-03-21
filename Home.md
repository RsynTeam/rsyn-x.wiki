## **Welcome to the rsyn-x wiki!**



### Running Incremental Timing-driven Placement flow

- Required rsyn-x project. Please go to [README](https://github.com/rsyn/rsyn-x/blob/master/README.md) for download instructions of Rsyn project.

- create a *rsyn-example* directory
```sh
$ mkdir rsyn-example
```
- Please download the [example benchmark](https://drive.google.com/open?id=0BzgTjpJW4arsVThUaUY4dHlDSVk) into rsyn-example directory.
- extract it.  
```sh
$ cd <pathExample>/rsyn-example/
$ tar xvf rsyn-example.tar.bz2
```
- go to the bin directory of the rsyn-x project downloaded as shown in [README](https://github.com/rsyn/rsyn-x/blob/master/README.md).

#### Running in command-line mode:
     ```sh
      $ cd <pathToRsyn>/rsyn-x/x/bin
      $ make all
      $ make rscript script=<path>/rsyn-example/superblue18-long.rsyn 
      ```
#### Running with GUI enabled
      ```sh
      $ cd <pathToRsyn>/rsyn-x/x/bin
      $ make all
      $ make rgui
      ```
 - File -> Run Script (or ctrl+r)
 - Go to the rsyn-example directory
 - Open superblue-18.rsyn script