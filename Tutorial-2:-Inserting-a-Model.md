In the [previous tutorial][prev-tutorial], we learned how to make a simple Revolve manager in Python.
Now we will see how to insert a model into a world.
A model can be any object - a sphere, a block, a cylinder, but also any 3D mesh that we define in [STL][stl-wiki] or [Collada][dae-wiki] format.
Let's start easy and use a simple sphere.

Gazebo uses *SDFormat*, an XML file format, for defining environments and models.
The [SDF specification][sdf-spec] defines all the XML elements for describing world and models.
You can accurately describe all aspects of a model using SDF, whether the model is a simple chassis with wheels or a humanoid robot.

There are a few important elements of SDF that should be noted:
* `<world>`: The world element encapsulates an entire world description including: models, scene, physics, joints, and plugins;
* `<model>`: The model element defines a complete robot or any other physical object;
* `<actor>`: A special kind of model which can have a scripted motion. This includes both global waypoint type animations and skeleton animations;
* `<light>`: The light element describes a light source.


For example, if we want to insert a simple sphere, this is the SDF that we need to inject into the simulation:
```xml
<sdf version="1.5">
   <model name="sphere">
      <pose>1 0 0 0 0 0</pose>
      <link name="link">
         <pose>0 0 .5 0 0 0</pose>
         <collision name="collision">
            <geometry>
               <sphere><radius>0.5</radius></sphere>
            </geometry>
         </collision>
         <visual name="visual">
            <geometry>
               <sphere><radius>0.5</radius></sphere>
            </geometry>
         </visual>
      </link>
   </model>
</sdf>
```

## Step 1: Inserting a model

Presuming you are writing within Revolve project
1. Withing the project root create an empty file `tutorial2.py`.
2. Make sure it is executable:
    ```bash
    sudo chmod +x tutorial2.py
    ```
3. Open the file with a text editor, add the following piece of code to the script, and save it:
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
    
        world = await World.create()
        if world:
            print("Connected to the simulator world.")
    
        sdf_model = """
        <sdf version ='1.5'>
            <model name ='sphere'>
                <pose>1 0 0 0 0 0</pose>
                <link name ='link'>
                    <pose>0 0 .5 0 0 0</pose>
                    <collision name ='collision'>
                        <geometry>
                            <sphere>
                                <radius>0.5</radius>
                            </sphere>
                        </geometry>
                    </collision>
                    <visual name ='visual'>
                        <geometry>
                            <sphere>
                                <radius>0.5</radius>
                            </sphere>
                        </geometry>
                    </visual>
                </link>
            </model>
        </sdf>"""

        await world.insert_model(sdf_model)
        await world.pause(True)
    
        while True:
            await asyncio.sleep(10.0)
    
    
    def main():
        loop = asyncio.get_event_loop()
        loop.run_until_complete(run())
    
    
    if __name__ == "__main__":
        main()
    
    ```

4. Create Python virtual environment:
    ```bash
    virtualenv .venv
    source .venv/bin/activate
    (.venv) pip install -r requirements.txt
    ```
**NOTE**: When the virtual environment is activated, you will see `(.venv)` designation appearing on the active line within your terminal window.
Revolve works within this environment in order to keep your installed Python isolated from unexpected changes.
Otherwise, if you feel proficient enough, you can install Revolve as part of your system.
For now, we will show examples from the virtual environment.

5. Run the script:
    ```bash
    (.venv) ./revolve.py --simulator-cmd=gazebo --manager ./tutorial2.py
    ```

The output should be:
![](images/gazebo-sphere.png?raw=true) 

## Step 2: Inserting a model programatically

1. Replace the raw SDF code with:
    ```python
    #!/usr/bin/env python3
    import asyncio
    import os
    import sys
    
    here = os.path.dirname(os.path.abspath(__file__))
    rvpath = os.path.abspath(os.path.join(here, '..', 'revolve'))
    sys.path.append(os.path.dirname(os.path.abspath(__file__)))
    
    from pyrevolve.gazebo.manage import WorldManager as World
    from pyrevolve.sdfbuilder import Model, Link, SDF
    from pyrevolve.sdfbuilder.math import Vector3
    
    
    async def run():
    
        world = await World.create()
        if world:
            print("Connected to the simulator world.")
        
        model = Model(
                name='sdf_model',
                static=True,
        )
        model.set_position(position=Vector3(0, 0, 1))
        link = Link('sdf_link')
        link.make_sphere(
                mass=10e10,
                radius=0.5,
        )
        link.make_color(0.7, 0.2, 0.0, 1.0)
        
        model.add_element(link)
        sdf_model = SDF(elements=[model])
        
        await world.insert_model(sdf_model)
        await world.pause(True)
        
        while True:
            await asyncio.sleep(10.0)
    
    
    def main():
        loop = asyncio.get_event_loop()
        loop.run_until_complete(run())
    
    
    if __name__ == "__main__":
        main()
    
    ```

The output should be:
![](images/gazebo-sphere-python.png?raw=true)
## CPP version (from gazebo plugin)

If you want to insert it from a plugin, robot or world controller or any other, this is the code that you need.

```c++
sdf::SDF sphereSDF;
sphereSDF.SetFromString(
        "<sdf version ='1.5'>\
            <model name ='sphere'>\
              <pose>1 0 0 0 0 0</pose>\
              <link name ='link'>\
                <pose>0 0 .5 0 0 0</pose>\
                <collision name ='collision'>\
                  <geometry>\
                    <sphere><radius>0.5</radius></sphere>\
                  </geometry>\
                </collision>\
                <visual name ='visual'>\
                  <geometry>\
                    <sphere><radius>0.5</radius></sphere>\
                  </geometry>\
                </visual>\
              </link>\
            </model>\
          </sdf>");
// Demonstrate using a custom model name.
sdf::ElementPtr model = sphereSDF.Root()->GetElement("model");
model->GetAttribute("name")->SetFromString("unique_sphere");
robot_model->GetWorld()->InsertModelSDF(sphereSDF);
```

---
*See next: [Tutorial 3: Inserting a Robot][next-tutorial]*

---

[prev-tutorial]: ./Tutorial-1%3A-Making-Your-First-Script
[next-tutorial]: ./Tutorial-3%3A-Inserting-a-Robot
[sdf-spec]:      http://sdformat.org/spec
[stl-wiki]:      https://en.wikipedia.org/wiki/STL_%28file_format%29
[dae-wiki]:      https://en.wikipedia.org/wiki/COLLADA
