Adding relation data to the roms system will be done automatically if they are provided on the same key as set in the config. For example, if we were to add a project with tasks to the system like in the following example, both projects and tasks will be stored separately in their respective "ModelStoreage". What this mean is. 

    roms.use('project').add([
        {id: 1 , name: 'project_1', tasks: [
            {id: 1, name: task_1},
            {id: 2, name: task_2}
        ]},
        {id 2, name: 'project_2', tasks:[]}
    ]);

