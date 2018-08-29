**Revolve** is a wrapper for Gazebo, a multi-purpose robotics simulator.
It was designed with an idea of simplifying the process of running the experiments related to the Triangle of Life project.
Here, we will learn how to write a script that runs Gazebo.
Now, let's make our first script!

## Step 1: Writing the script
1. Withing the project root create an empty file `tutorial1.py`.
2. Open the file with a text editor.
3. Add this piece of a code to the script and save it:
```python
import os
import sys

here = os.path.dirname(os.path.abspath(__file__))
rvpath = os.path.abspath(os.path.join(here, '..', 'revolve'))
sys.path.append(os.path.dirname(os.path.abspath(__file__)))

if __name__ == "__main__":
    print (rvpath)
```
4. Create Python virtual environment:
```bash
virtualenv .venv
source .venv/bin/activate
(venv) pip install -r requirements.txt
```
**NOTE**: When the virtual environment is activated, you will see `(venv)` designation appearing on the active line within your terminal window.
Revolve works within this environment in order to keep your installed Python isolated from unexpected changes.
Otherwise, if you feel proficient enough, you can install Revolve as part of your system.
For now, we will show examples from the virtual environment.

5. Run the script:
```bash
(venv) python tutorial1.py
```

You should get an output like this
> /Users/<user_name>/projects/revolve-simulator/revolve

This means that `rvpath` points to the `revolve` absolute directory path with usage of `os.path.abspath(os.path.join(here, '..', 'revolve'))` command.
Why is this important?
Well, in the next step we will import Revolve-specific parts.
It will search for the Revolve classes within the search paths that we set, so it is important to know where our script is positioned.

## Step 2: Introducing the Revolve library
1. Let's introduce a Revolve class to our project. Replace the following code:
```python
if __name__ == "__main__":
    print (rvpath)
```
with:
```python
from revolve.util import Supervisor

if __name__ == "__main__":

    supervisor = Supervisor(
        manager_cmd=None,
        world_file="worlds/gait-learning.world",
        gazebo_cmd="gazebo",
        gazebo_args=["--verbose"],
        plugins_dir_path=os.path.join(rvpath, 'build', 'lib'),
        models_dir_path=os.path.join(rvpath, 'models')
    )
```

## Step 3: Make it work
1. Add the following code after initialisation of the `Supervisor` class:
```python

    ret = supervisor.launch_gazebo()
    sys.exit(ret)
```