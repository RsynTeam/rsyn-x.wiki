### Running Incremental Timing-driven Placement flow at Rsyn

TDP flow algorithms and techniques details are better discussed at paper [Drive Strength Aware Cell Movement Techniques for Timing Driven Placement](https://doi.org/10.1145/2872334.2872359).

#### Downloading rsyn and example circuit

```sh
      $ git clone https://github.com/rsyn/rsyn-x.git
      $ cd rsyn-x/x/bin
      $ make all
      $ wget https://www.dropbox.com/s/1vkcbyqqnmvxydx/rsyn-example.tar.bz2
      $ tar xvf rsyn-example.tar.bz2
```

#### Running in command-line mode:
     ```sh
      $ ./rsyn-cmd -script superblue18-long.rsyn  
      ```
#### Running with GUI enabled
      ```sh
      $ ./rsyn-gui -gui iccad
      ```
 - File -> Run Script (or ctrl+r)
 - Go to the rsyn-example directory
 - Open superblue-18.rsyn script