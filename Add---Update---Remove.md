To **add** items use the **add()** function:

    roms.use('project').add([
        {id: 1 , name: 'project_1'},
        {id: 2 , name: 'project_2'}
    ]);


To **update** items use the **update()** function:

    ords.use('project').update({name: 'updated_name'}, [ids]);

To **remove** items use the **remove()** function:

    ords.use('project').remove([ids]);


_*see the statement section how to combine the update and remove functions with the "QueryBuilder"._

