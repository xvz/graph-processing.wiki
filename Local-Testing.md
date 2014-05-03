**Under construction...**

<br/>
<br/>
<br/>
The systems can all be tested locally in a pseudo-distributed environment. Note that no memory/network data will be collected (todo: change?).

## Compiling Systems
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

4. Modify `*/benchmark/common/get-dirs.sh` so that `DIR_PREFIX` contains the absolute path to `*/`. As an example, this may be `/home/young/cs848`.

5. Create `*/benchmark/common/get-hosts.sh` containing
  ```bash
  #!/bin/bash
  hostname=$(hostname)
  name=hostname
  machines=0
  ```

5. Recompile the systems (see [Recompiling Systems](benchmarking-on-ec2#recompiling-systems-optional)).

## Initialization
Initialization will have to be done manually (todo: add init-local.sh?)

2. Ensure your `~/.bashrc` contains:

3. Run `start-all.sh` to start Hadoop.

4. Upload datasets...

## Running tests
Use the individual scripts in `*/benchmark/<system>/<alg>.sh` to run specific algorithms. Note that you must be in the same directory as the scripts. I.e., `cd */benchmark/<system>` before running `./<alg>.sh`.