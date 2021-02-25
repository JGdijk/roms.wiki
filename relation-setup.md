Probably the strongest feature of roms are relations. You set the relations up in the "ModelConfig". As an example lets say next to the project model we made earlier, we will add a task model as well. A project has many tasks.

first we add the task model and config:

    export class Task extends Model {
    }

    export const TaskModelConfig = {
        name: 'task',
        model: Task
    }

Next we have to add the relation to the project model.

    export class Project extends Model {

        tasks: Task[]

    }

    export const TaskModelConfig = {
        name: 'project',
        model: Project,
        relations: [
            {key: 'tasks', relation: new HasManyRelation('task')}
        ]
    }

When adding relations, the key will determine on which key of the model the relation will be put. So in this case Project.tasks will be used for the projects task relation.

We then add both configs to the roms instance to finish the setup:

    const roms = new Roms();
    roms.addModelConfigs([
        TaskModelConfig,
        ProjectModelConfig
    ]);

Currently roms support hasMany and hasOne relations. The constructor of both classes expect the name of the corresponding name of the model as given in its ModelConfig.