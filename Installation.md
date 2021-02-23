To install this library, run:

    $ npm install roms

Then import it to your project:

    const roms = new Roms();
_Until a future fix, multiple instances of roms might lead to unexpected behavior._

To get started with roms you first need to create a model, we make a "Project" model as an example.

    export class Project extends Model {
    }

Until we will support decorators, a "ModelConfig" needs to be made along side the model:

    export const ProjectModelConfig = {
        name: 'project',
        model: Project
    } 
_Look in the relation section how to add relations to the model config._

Finally we have to add the ModelConfig to the Roms instance.

    roms.addModelConfigs([ProjectModelConfig])

Now we can access the Project Rom like:

    roms.use('project');
