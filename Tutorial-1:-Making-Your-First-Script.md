**Revolve** is a wrapper for Gazebo, a multi-purpose robotics simulator.
It was designed with an idea of simplifying the process of running the experiments related to the Triangle of Life project.
Here, we will learn how to write a script that runs Gazebo.
Now, let's make our first script!

## Step 1: Writing the script
Presuming you are writing within Revolve project
1. Withing the project root create an empty file `tutorial1.py`.
2. Make sure it is executable:
    ```bash
    sudo chmod +x tutorial1.py
    ```
3. Open the file with a text editor, add the following piece of code to the script, and save it:
    ```python
    #!/usr/bin/env python3
    import asyncio
    import os
    import sys
    import time
    
    here = os.path.dirname(os.path.abspath(__file__))
    rvpath = os.path.abspath(os.path.join(here, '..', 'revolve'))
    sys.path.append(os.path.dirname(os.path.abspath(__file__)))
    
    from pygazebo.pygazebo import DisconnectError
    
    from pyrevolve import parser
    from pyrevolve.gazebo.manage import WorldManager as World
    
    
    async def run():
        print('Hello World from `{}`'.format(rvpath))
        settings = parser.parse_args()
    
        world = await World.create()
        if world:
            print("Connected to the simulator world.")
    
        await world.pause(True)
    
        while True:
            await asyncio.sleep(10.0)
    
    def main():
        def handler(loop, context):
            exc = context['exception']
            if isinstance(exc, DisconnectError) \
                    or isinstance(exc, ConnectionResetError):
                print("Got disconnect / connection reset - shutting down.")
                sys.exit(0)
            raise context['exception']
    
        try:
            loop = asyncio.get_event_loop()
            loop.set_exception_handler(handler)
            loop.run_until_complete(run())
        except KeyboardInterrupt:
            print("Got Ctrl+C, shutting down.")
    
    
    if __name__ == "__main__":
        main()
    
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

2. Run the script:
    ```bash
    (venv) python tutorial1.py
    ```

## Step 3: Make it work
1. Add the following code after initialisation of the `Supervisor` class:
    ```python
    
        ret = supervisor.launch_gazebo()
        sys.exit(ret)
    ```

2. Run the script:
    ```bash
    (venv) python tutorial1.py
    ```

The result of this command should be:

![](images/gazebo-start.png?raw=true)

    ```
    Created Supervisor with:
            - manager command: None None
            - gazebo command: gazebo ['--verbose']
            - world file: worlds/gait-learning.world
            - gazebo plugin dir: /Users/milanjelisavcic/projects/revolve-simulator-upgraded/revolve/build/lib
            - gazebo models dir: /Users/milanjelisavcic/projects/revolve-simulator-upgraded/revolve/models
    Launching Gazebo...
    Gazebo multi-robot simulator, version 6.5.1
    Copyright (C) 2012-2015 Open Source Robotics Foundation.
    Released under the Apache 2 License.
    http://gazebosim.org

    Gazebo multi-robot simulator, version 6.5.1
    Copyright (C) 2012-2015 Open Source Robotics Foundation.
    Released under the Apache 2 License.
    http://gazebosim.org
    
    [Msg] transport::init() host:0
    [Msg] transport::init() hostlocalhost:11345
    [Msg] Waiting for master.
    [Msg] Connected to gazebo master @ http://127.0.0.1:11345
    [Msg] Publicized address: 192.168.1.47
    World plugin loaded.
    libpng warning: iCCP: known incorrect sRGB profile
    ```
## Final script

The final script should look as:
```python
#!/usr/bin/env python3
import asyncio
import os
import sys
import time

here = os.path.dirname(os.path.abspath(__file__))
rvpath = os.path.abspath(os.path.join(here, '..', 'revolve'))
sys.path.append(os.path.dirname(os.path.abspath(__file__)))

from pygazebo.pygazebo import DisconnectError

from pyrevolve import parser
from pyrevolve.gazebo.manage import WorldManager as World


async def run():
    print('Hello World from `{}`'.format(rvpath))
    settings = parser.parse_args()

    world = await World.create()
    if world:
        print("Connected to the simulator world.")

    await world.pause(True)

    while True:
        await asyncio.sleep(10.0)

def main():
    def handler(loop, context):
        exc = context['exception']
        if isinstance(exc, DisconnectError) \
                or isinstance(exc, ConnectionResetError):
            print("Got disconnect / connection reset - shutting down.")
            sys.exit(0)
        raise context['exception']

    try:
        loop = asyncio.get_event_loop()
        loop.set_exception_handler(handler)
        loop.run_until_complete(run())
    except KeyboardInterrupt:
        print("Got Ctrl+C, shutting down.")


if __name__ == "__main__":
    main()

```
You can find this example with other tutorial scripts within Revolve `experiments/examples` directory.