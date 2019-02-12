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
    import os
    import sys
    
    here = os.path.dirname(os.path.abspath(__file__))
    rvpath = os.path.abspath(os.path.join(here, '..', 'revolve'))
    sys.path.append(os.path.dirname(os.path.abspath(__file__)))
    
    
    def run():
        print('Hello World from `{}`'.format(rvpath))
    
    
    def main():
        run()
    
    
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
    (venv) ./revolve.py --simulator-cmd=gazebo --manager ./tutorial1.py
    ```

The output should be:
> ...
> 
> [manager] Hello World from `<your_absolute_path>/revolve`
>
> ...

This means that `rvpath` points to the `revolve` absolute directory path with usage of `os.path.abspath(os.path.join(here, '..', 'revolve'))` command.
Why is this important?
Well, in the next step we will import Revolve-specific parts.
It will search for the Revolve classes within the search paths that we set, so it is important to know where our script is positioned.

## Step 2: Connecting to the simulator
The `revolve.py` tahes care of starting the simulator, but you can connect to it, insert and delete models from your script.
1. Let's introduce a Revolve class and connect our script to the simulator world. Insert the following code:
    ```python
    #!/usr/bin/env python3
    import asyncio
    import os
    import sys
    
    here = os.path.dirname(os.path.abspath(__file__))
    rvpath = os.path.abspath(os.path.join(here, '..', 'revolve'))
    sys.path.append(os.path.dirname(os.path.abspath(__file__)))
    
    from pyrevolve.gazebo.manage import WorldManager as World
    
    
    async def run():
        print('Hello World from `{}`'.format(rvpath))
    
        world = await World.create()
        if world:
            print("Connected to the simulator world.")
    
    
    def main():
        loop = asyncio.get_event_loop()
        loop.run_until_complete(run())
    
    
    if __name__ == "__main__":
        main()
    
    ```

2. Run the script:
    ```bash
    (venv) ./revolve.py --simulator-cmd=gazebo --manager ./tutorial1.py
    ```

The output should be:
> [manager] Hello World from `<your_absolute_path>/revolve`
>
> [manager] Connected to the simulator world.
>
> Program 'manager' exited normally
>
> Terminating processes...

What changed!? Well, several things:

  * Frst, we introduced `WorldManager`. It is a Python class that takes care of connecting to the simulator world and making changes during the simulation.
  * Second, you may noticed that we imported `asyncio` library, and that `def run():` now has a special prefix `async`. Also, `run()` is not called directly anymore, but through [Asyncio event loop](https://docs.python.org/3/library/asyncio-eventloop.html). This is because all communication with the simulator is done through asynchronous message passing. For Gazebo, there is no direct communication with Python, so we use [PyGazebo](https://github.com/ci-group/pygazebo) library to communicate. The implementation details are hidden within `WorldManager` class.
  * Third, we managed to connect to the Gazebo world. But that is not enough. We want to send some commands to the world, so this is what we will do in the next step.

## Step 3: Control the world
1. Now, we will add the code to pause the simulated world. Insert the following code:
    ```python
    #!/usr/bin/env python3
    import asyncio
    import os
    import sys
    
    here = os.path.dirname(os.path.abspath(__file__))
    rvpath = os.path.abspath(os.path.join(here, '..', 'revolve'))
    sys.path.append(os.path.dirname(os.path.abspath(__file__)))
    
    from pyrevolve.gazebo.manage import WorldManager as World
    
    
    async def run():
        print('Hello World from `{}`'.format(rvpath))
    
        world = await World.create()
        if world:
            print("Connected to the simulator world.")
    
        await world.pause(True)
    
        while True:
            await asyncio.sleep(10.0)
    
    
    def main():
        loop = asyncio.get_event_loop()
        loop.run_until_complete(run())
    
    
    if __name__ == "__main__":
        main()
    
    ```

2. Run the script:
    ```bash
    (venv) ./revolve.py --simulator-cmd=gazebo --manager ./tutorial1.py
    ```

The result of this command should be the same in the terminal as before. However, something changed. If you take a look at your Gazebo simulator, in the lower left corner you can see the button ![](images/play.png?raw=true) instead of ![](images/pause.png?raw=true). This means that the world is currently paused. 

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