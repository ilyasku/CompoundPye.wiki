# GUI

By the command `cp_GUI.py` you can start CompoundPye's main GUI, which allows you to comfortably

* create and edit circuits of sensors and neurons  

* load ommatidial maps or manually arrange positions of sensors

* set parameters for simulations and run single simulations

* create templates to run simulations with varying parameters  
  (currently only suited to vary stimulus speed, for tuning curves)

## Tabs

Modifyable aspects are grouped under different tabs.
<IMAGE>

### System

In the system tab you can configure parameters regarding the outline of the simulation, i.e. the `time step dt` for every update step, and the total time to be simulated. Both will heavily **affect the run time** of your simulation, since the number of update steps will be 
![](http://mathurl.com/jvenc6q.png)
```
N = T_{sim}/dt.
```
So if you want to observe an effect that appears after 30s, make sure you do not set the simulation time to e.g. 1000s, or you might end up with a simulation that unneccessarily requires days.  

The other parameters regard **relaxation**. If `relaxation time` is greater than zero, and `calculation time` not set to `none`, a relaxation will be run ahead of the actual simulation. It is very similar to the simulation, but 

* uses static stimuli and surroundings,

* does not produce data stored on disk,

* might use a heavily simplified update algorithm, e.g. for calculation type `normal`.

All in all, it is only recommended to use relaxation if you think it will help get your circuit in a desired state without producing to much data filling your hard drive. Otherwise, I would recommend to just use a longer simulation time, and afterwards cut the data for analysis and plotting.

### Surroundings

This tab is all about what the agent gets to see. You can select to use a one- or two-dimensional `array` as surroundings, in which case you need to fill it with stimuli in the editor below where you can press `add stimulus` or modify previously added ones. Or you can select to use a video defining the surroundings, and specify a path to the video.  
I implemented the **one-dimensional** option very early, but ceased to use it later. Thus it is currently **not really supported**. CompoundPye is rather **designed to work with two-dimensional surroundings**. See the [Surroundings page]() for a sketch how the surroundings can be interpreted. 
   
Click on a stimulus' name to edit its properties. It can be created using a `pre-defined stimulus` function, an image, or by defining an array manually. You can set several properties like `size`, `starting point` and `velocity`. In the surroundings tab, you can for each added stimuli click the `showing/hidden` button to toggle its status. This way, you can keep stimuli in the editor, you don't have to remove it if you don't want to use it in your next simulation.

### Circuit

### Sensors

### Output
 