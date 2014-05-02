## Pre-requisites
The parser requires numpy, while the plot scripts require numpy and matplotlib. Instructions for installing these can be found online, but here's one way to install it for Ubuntu 12.04:

1. Ensure Python is at least 2.7 and [pip](http://www.pip-installer.org/en/latest/installing.html) is installed.

2. Perform:
   ```
   sudo aptitude install libfreetype6-dev libpng12-dev gfortran
   sudo pip install virtualenv
   sudo pip install ipython
   sudo pip install numpy matplotlib
   ```

3. You may also need to perform `sudo easy_install -U distribute`.

## Parsing the logs
Ensure the logs are structured on your local machine as: `*/results/<system>/<slaves>`. For example, `*/results/giraph/32` or `*/results/graphlab/128`. This is automatically done if you use `*/ec2/uw-ec2.py get-logs` ([Grabbint the Results](benchmarking-on-ec2#grabbing-the-results)).

To parse all available data, perform:
```bash
cd */results/plots/
./gen-all.sh
```
This will generate the data for the worker machines (data_time.py, data_mem.py, data_net.py) and the data for the master (data_mem_master.py, data_net_master.py). These data files are used by the plot script.

**Note**: The parser only parses results for 16, 32, 64, and 128 machines by default. To change this, modify `MACHINES` in `*/results/plots/constants.py`. You may also need to modify `GRAPHS`, depending on what datasets you use.

## Plotting the data
Simply use `*/results/plots/plot.py` for regular plotting or `*/results/plots/plot-with-cuts.py` for plots with a cut y-axis. Use `--help` to get the available options.

**Note**: Like the parser, this is also specialized for our results on 16, 32, 64, and 128 m1.xlarge machines for the LJ, OR, AR, TW, and UK graphs (see [here](data-and-paper)). This also relies on `MACHINES` and `GRAPHS` in `*/results/plots/constants.py`.