Here we will learn how the process of adding a robot into a Gazebo world works.

## Step 1: Writing the script
1. Withing the project root create an empty file `tutorial3.py`.
2. Open the file with a text editor.
3. Add this piece of a code to the script and save it:
    ```python
    import os
    import sys

    here = os.path.dirname(os.path.abspath(__file__))
    rvpath = os.path.abspath(os.path.join(here, '..', 'revolve'))
    sys.path.append(os.path.dirname(os.path.abspath(__file__)))

    from revolve.util import Supervisor

    if __name__ == "__main__":
        supervisor = Supervisor(
                manager_cmd=os.path.join(here, "single_robot_manager.py"),
                world_file="worlds/gait-learning.world",
                gazebo_cmd="gazebo",
                gazebo_args=["--verbose"],
                plugins_dir_path=os.path.join(rvpath, 'build', 'lib'),
                models_dir_path=os.path.join(rvpath, 'models')
        )

        ret = supervisor.launch()
        sys.exit(ret)
    ```
    You noticed it is the same script as before except for one line!?
    We changed the name of Manager script to make it clear.
    All of the future experiments can be done with a separate Manager script where you define a behaviour of the experimental process.
    OK, let's make the Manager script now!

4. Withing the project root create an empty file `single_robot_manager.py`.
5. Make sure it is executable:
    ```bash
    sudo chmod +x single_robot_manager.py
    ```
6. Open the file with a text editor, add this piece of a code to the script and save it
    ```bash
    #!/usr/bin/env python2
    
    import os
    import sys

    sys.path.append(os.path.join(os.path.dirname(os.path.abspath(__file__)), '..'))

    from pygazebo.pygazebo import DisconnectError
    from trollius.py33_exceptions import ConnectionResetError

    import trollius
    from trollius import From

    from revolve.tol.manage import World
    from revolve.tol.config import parser

    from sdfbuilder import Pose
    from sdfbuilder.math import Vector3

    from revolve.convert.yaml import yaml_to_robot
    from revolve.angle import Tree
    from revolve.util import wait_for

    from revolve.logging import logger


    @trollius.coroutine
    def run():
        # Parse command line / file input arguments
        conf = parser.parse_args()

        conf.output_directory = "output"
        conf.restore_directory = "restore"
        with open("models/robot_26.yaml", 'r') as yamlfile:
            bot_yaml = yamlfile.read()

        # Create the world, this connects to the Gazebo world
        world = yield From(World.create(conf))

        # These are useful when working with YAML
        body_spec = world.builder.body_builder.spec
        brain_spec = world.builder.brain_builder.spec

        # Create a robot from YAML
        protobot = yaml_to_robot(
                body_spec=body_spec,
                nn_spec=brain_spec,
                yaml=bot_yaml)

        # Create a revolve.angle `Tree` representation from the robot, which
        # is what is used in the world manager.
        robot_tree = Tree.from_body_brain(
                body=protobot.body,
                brain=protobot.brain,
                body_spec=body_spec)

        # Insert the robot into the world. `insert_robot` resolves when the insert
        # request is sent, the future it returns resolves when the robot insert
        # is actually confirmed and a robot manager object has been created
        pose = Pose(position=Vector3(0, 0, 0.05))
        future = yield From(world.insert_robot(
                tree=robot_tree,
                pose=pose,
        ))
        robot_manager = yield From(future)
        yield From(wait_for(world.pause(True)))

        # Start a run loop to do some stuff
        while True:
            # Print robot fitness every second
            print ("Robot fitness is {fitness}".format(
                    fitness=robot_manager.fitness()))
            yield From(trollius.sleep(1.0))
    

    def main():
        def handler(loop, context):
            exc = context['exception']
            if isinstance(exc, DisconnectError) \
                    or isinstance(exc, ConnectionResetError):
                print("Got disconnect / connection reset - shutting down.")
                sys.exit(0)
            raise context['exception']

        try:
            loop = trollius.get_event_loop()
            loop.set_exception_handler(handler)
            loop.run_until_complete(run())
        except KeyboardInterrupt:
            print("Got CtrlC, shutting down.")


    if __name__ == '__main__':
        main()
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
