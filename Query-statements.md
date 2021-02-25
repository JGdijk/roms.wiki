To specify what data you want to query, you can use the different where statements. On of the strenghs of roms is that it will always check those where statements after each mutation of its data.

The first two statements are the **where()** and **orWhere()** functions. For example, to find all the projects with the name 'project_1', we would write:

    roms.use('project').where('name', '===', 'project_1').get().subscribe(...)

And to find all the projects with the name 'project_1' OR 'project_2':

    roms.use('project').where('name', '===', 'project_1').orWhere('name', '=', 'project_2').get().subscribe(...)

The available operators for those functions are **'==', '===', '!=', '!==', '<', '>', '<=' '>='**.

If you use the operator '=', or don't provide one at all (thus only have two parameters), the statement defaults to '==='.

    roms.use('project').where('name', 'project_1').get().subscribe(...) // equals the first example

Both of these functions also accept a callback function as the first parameter in which you can bundle further statements.
 
    roms.use('project')
        .where((callback) => {
            // further bundled statements here
        })
        .orWhere(callback) => {
            // further bundled statements here
        })
        .get().subscribe(...)




For example, if we were looking for all projects with the name 'project_1', then we use the where() function:

    

The following statements are available:

    .where('key', 'operator', 'value') 
    .orWhere('key', 'operator', 'value')

    

    .whereBetween('key', 'low', 'high')
    .whereNotBetween('key', 'low', 'high')
    .whereIn('key', [values])
    .whereNotIn('key', [values])
    .whereExists('key')
    .whereNotExists('key')
    .whereEmpty('key')
    .whereNotEmpty('key')
    



    