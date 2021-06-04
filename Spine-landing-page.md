A draft for our landing page at http://www.spine-model.org/

***


*  [Spine Toolbox](https://github.com/Spine-project/Spine-Toolbox) is an open source software to manage data, scenarios and workflows for modelling and simulation ([Documentation](https://spine-toolbox.readthedocs.io/en/latest/?badge=latest)). You can have your local workflow, but work as a team through version control and SQL databases.
*  [SpineOpt](https://github.com/Spine-project/SpineOpt.jl) is a Julia-based open source energy system modelling framework capable of planning and scheduling energy and power systems with high level of temporal, spatial and technological adaptability ([Documentation](https://spine-project.github.io/SpineOpt.jl/latest/index.html)).
*  [SpineInterface.jl](https://github.com/Spine-project/SpineInterface.jl) allows to rapidly build optimization models for the Julia JuMP environment using Spine Toolbox as the data, scenario and workflow management tool ([Documentation](https://spine-project.github.io/SpineInterface.jl/latest/index.html)).

**Spine capabilities**

1. Maintain repeatable workflows to supply data to different modelling tools

2. Tools to transform data, data structures, and data formats

3. Create scenarios from alternative values and parallelize the execution

4. Include operational detail in investment planning

5. Highly flexible temporal and stochastic structures

6. Detailed modelling of different energy vectors including power flows, heat transfers, gas pipelines, river systems as well as energy conversion units



**Modelling workflow packages** include 





*  [Spine Toolbox](https://github.com/Spine-project/Spine-Toolbox) is a Python interface to manage data and modelling workflow and acts as a front-end to the other packages
*  [Spine Database API](https://github.com/Spine-project/Spine-Database-API) is a python API for low-level access to the SQL based Spine databases that use entity-attribute-value with classes and relationships. It can be used to code more complex data manipulations and tool links.
*  [Spine Items](https://github.com/Spine-project/spine-items) provides the basic tools needed in the Spine Toolbox workflow (import, export, scenario formation, etc). Users can include their own tools and build new plug-ins.
*  [Spine Engine](https://github.com/Spine-project/spine-engine) separates the execution of workflows into separate entity that parallelizes execution and allows remote execution.

**Energy system modelling packages** include 

*  [SpineOpt.jl](https://github.com/Spine-project/SpineOpt.jl) is an energy systems model with diverse capabilities and substantial adaptability. It allows sector specific modelling inside a single model with a highly adaptable temporal and stochastic structure.
*  [SpineInterface.jl](https://github.com/Spine-project/SpineInterface.jl) translates Spine Toolbox databases into Julia data structures for optimized access/interaction.
*  [SpinePeriods.jl](https://github.com/Spine-project/SpinePeriods.jl) selects representative periods for SpineOpt and other models.

***

Spine project (2017-2021), that has developed the original versions of all the software, has received funding from the European Union's Horizon 2020 research and innovation programme under grant agreement Nr. 774629.