# GUI

By the command `cp_GUI.py` you can start CompoundPye's main GUI, which allows you to comfortably

* create and edit circuits of sensors and neurons  

* load ommatidial maps or manually arrange positions of sensors

* set parameters for simulations and run single simulations

* create templates to run simulations with varying parameters  
  (currently only suited to vary stimulus speed, for tuning curves)

## Tabs

Modifiable aspects are grouped under different tabs.
<IMAGE>

### System

In the system tab you can configure parameters regarding the outline of the simulation, i.e. the `time step dt` for every update step, and the total time to be simulated. Both will heavily **affect the run time** of your simulation, since the number of update steps will be  
![](http://mathurl.com/gms4pco.png).
  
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

The ciruict tab is basically an editor in which you can 

* add neurons,

* edit a neurons properties (click on neuron's name),

* add a neurons connections,

* remove neurons.

Since insects' compound eyes are retinotopic and columnar structured, the editor tries to capture just that: 

* If you add a neuron in the tab `cells in column`, you are actually adding a neuron type, that shows up in every column. CompoundPye will create one column per sensor (can be added in the sensor tab, see next section). Only columnar neurons can receive direct input from a sensor. If you want a neuron to receive direct input from the column's sensor, click on its `connections` button, and check the box `receive input from column's sensor` in the pop-up.  
A columnar neuron can have connections to itself or other neurons within the same column, or to neurons in direct vicinity of this column (neighbouring columns or neurons between this and a neighbouring column).

* You can add neurons in the tab `cells connecting neighbouring columns`. These are considered to be between neighbouring columns. This might not make much sense in a anatomical way (I think neurons are considered to be strictly within one column, and only their axons/dendrites stretch to neighbouring columns), but comes in very handy for the algorithm creating the complete network: for each neuron you add here, there will be one copy for each neighbourhood connection (an edge between two columns, in a graph theoretical way; more on neighbourhood in next section).
<IMAGE FOR ILLUSTRATION NEEDED!>

* The last category are `tangential cells`. Here, instead of neuron types of which multiple copies may exist, every neuron will be present only once (or once per eye/neighbourhood cluster). Connections thus work a bit different, and are described on a [separate page](ConnectionsOfTangentialCells) (or rather, will be described as soon as I find the time!).  
These cells can e.g. receive input from the same neuron type of all columns, or provide input to all neurons of a certain type in all columns.  

### Sensors

This tab provides an editor to modify sensor properties. You can add sensors, specify their position and properties and so on.  
Sensors can form a 'neighbourhood connection', determining which sensors are considered to be neighbours. Neurons in one column will form connections with neurons in other columns only if they are considered neighbouring columns.

#### Ommatidial map

Instead of specifying sensors manually, you can also hit the button `create photoreceptors using ommatidial map`. This will automatically fill the editor with photoreceptors with position and properties based on work by [Geurten et al. (2014)](#bibliography). Currently only the ommatidial map of *Drosophila melanogaster* is available.  
You can choose to include photoreceptors of one or both eyes. If you include both eyes, tangential cells (in the circuit tab) will be created twice, i.e. once for each eye.

### Output

In the output tab, you can specify where to store the produced output files, and of which neurons and sensors you want to store data.


# Bibliography

* Geurten BRH, Jähde P, Corthals K, Göpfert MC. [Saccadic body turns in walking *Drosophila*](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC4205811/). *Frontiers in Behavioral Neuroscience*. 2014;8:365. doi:10.3389/fnbeh.2014.00365.