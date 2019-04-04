Here we will learn how the process of adding a robot into a Gazebo world works.

## Step 1: Loading a Robot
1. Withing the project root create an empty file `tutorial3.py`.
2. Make sure it is executable:
    ```bash
    sudo chmod +x tutorial3.py
    ```
3. Open the file with a text editor, add this piece of code to the script and save it
    ```python
    #!/usr/bin/env python3
    import os
    import sys
    import asyncio

    # Add `..` folder in search path
    current_dir = os.path.dirname(os.path.abspath(__file__))
    newpath = os.path.join(current_dir, '..', '..')
    sys.path.append(newpath)
    
    from pygazebo.pygazebo import DisconnectError

    from pyrevolve import revolve_bot
    from pyrevolve import parser
    from pyrevolve.SDF.math import Vector3
    from pyrevolve.tol.manage import World


    async def run():
        """
        The main coroutine, which is started below.
        """
        # Parse command line / file input arguments
        settings = parser.parse_args()

        # Load a robot from yaml
        robot = revolve_bot.RevolveBot()
        robot.load_file("experiments/examples/yaml/spider.yaml")

        # Connect to the simulator and pause
        world = await World.create(settings)
        await world.pause(True)

        # Insert the robot in the simulator
        insert_future = await world.insert_robot(robot, Vector3(0, 0, 0.05))
        robot_manager = await insert_future

        # Resume simulation
        await world.pause(False)

        # Start a run loop to do some stuff
        while True:
            # Print robot fitness every second
            print("Robot fitness is {fitness}".format(
                fitness=robot_manager.fitness()))
            await asyncio.sleep(1.0)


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
            print("Got CtrlC, shutting down.")


    if __name__ == '__main__':
        main()
    ```

**NOTE**: When the virtual environment is activated, you will see `(.venv)` designation appearing on the active line within your terminal window.
Revolve works within this environment in order to keep your installed Python isolated from unexpected changes.
Otherwise, if you feel proficient enough, you can install Revolve as part of your system.
For now, we will show examples from the virtual environment.

5. Run the script:
    ```bash
    (.venv) ./revolve.py --simulator-cmd=gazebo --manager ./tutorial3.py
    ```

You should get an output like this:

![](images/revolve-robot.png?raw=true)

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
    [gazebo] Model `gen__1` inserted, world now contains 2 models.
    ```
