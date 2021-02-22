To **add** items use the **add()** function:

    roms.use('project').add([
        {id: 1 , name: 'project_1'},
        {id: 2 , name: 'project_2'}
    ]);


To **update** items use the **update()** function:

    ords.use('project').update({name: 'all the same'}, [ids]); //gives all the projects the same name, or only changes the names for the id(s) given

_*see the statement section how to combine the update function with the "QueryBuilder"._

To **remove** items use the **remove()** function:

    ords.use('project').remove([ids]); // removes all the projects, or removes the ids given
_*see the statement section how to combine the remove function with the "QueryBuilder"._

