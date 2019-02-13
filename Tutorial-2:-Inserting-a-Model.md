# Inserting a simple sphere

For example, if we want to insert a simple sphere, this is a simple SDF that we need to inject into the simulation:
```xml
<sdf version ='1.5'>
<model name ='sphere'>
    <pose>1 0 0 0 0 0</pose>
    <link name ='link'>
    <pose>0 0 .5 0 0 0</pose>
    <collision name ='collision'>
        <geometry>
        <sphere><radius>0.5</radius></sphere>
        </geometry>
    </collision>
    <visual name ='visual'>
        <geometry>
        <sphere><radius>0.5</radius></sphere>
        </geometry>
    </visual>
    </link>
</model>
</sdf>
```

## Python version (from manager)

If you want to insert it from the manager, this is the code that you need.
A note of caution, this needs to run inside your main coroutine

```python
conf = parser.parse_args()

conf.output_directory = "output"
conf.restore_directory = "restore"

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
world = await World.create(conf)

await world.insert_model(
        sdf=sdf_model,
)
```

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
*See next: [Tutorial 3: Inserting a Robot][tutorial-3]*

---

[tutorial-3]: ./https://github.com/ci-group/revolve/wiki/Tutorial-3%3A-Inserting-a-Robot
