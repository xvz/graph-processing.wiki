**Under construction...**

<br/>
<br/>
<br/>
The systems can all be tested locally in a pseudo-distributed environment.

## First Time Setup
1. Grab the tar balls of each system's source code from ...?

2. Check out this repo to the same directory and force an overwrite of untracked files:
  ```bash
  git init
  git remote add origin http://git@github.com/xvz/graph-processing
  git fetch --all
  git reset --hard origin/master
  ```

  Also, add to .git/config:
  ```
  [branch "master"]
    remote = origin
    merge = refs/heads/master
  ```
3. Ensure your `~/.bashrc` contains:

4. Modify `*/benchmark/common/get-dirs.sh` so that `DIR_PREFIX` contains the absolute path to `*/`. As an example, this may be `/home/young/cs848`.

5. Modify `*/benchmark/common/get-configs.sh` to correct JVM Xmx values, so that Giraph and GPS do not run out of memory.

6. Run `*/benchmark/local-init.sh`.

7. Compile each system using `*/benchmark/<system>/recompile-<system>.sh`. (Also see [Recompiling Systems](benchmarking-on-ec2#recompiling-systems-optional))

## Initialization
1. Run `*/benchmark/local-init.sh`. Note that this will wipe HDFS and Hadoop logs.

2. Upload datasets...

## Running Tests
Use the individual scripts in `*/benchmark/<system>/<alg>.sh` to run specific algorithms. Note that you must be in the same directory as the scripts. I.e., `cd */benchmark/<system>` before running `./<alg>.sh`.

To parse the results, use `*/benchmark/parser/batch-parser.py <system> <time-log-files> --master`. For example, `./batch-parser.py 0 ../giraph/logs/*time.txt --master` to parse Giraph's logs.

**Note**: "Total net I/O" reported by the parser is invalid for local testing, as all communication is via loopback and not Ethernet. However, the logs do track loopback I/O ("lo"), so look at that instead.