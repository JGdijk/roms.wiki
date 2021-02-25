Roms enables you to retrieve its data statically as well as an observable. The data returned will always be models of the class provided in the "ModelConfig".

For example, to retrieve a specific "project" as an observable we have to subscribe to the **find()** function:
    
    roms.use('project').find(1).subscribe((project) => { // further code here});

To retrieve a specific "project" statically you can use the static variant **findStatic()**

    const project = roms.use('project').findStatic(1);

When using the observable way the observable will be triggered every time a change was made concerning the retrieved data / query.

The following functions are available (they all have their static variant):

    .find(id)
    .findMany([ids])
    .get()
    .first([ids])

Depending on the function you use, if the query couldn't find any matching data, it will either return NULL or an empty array []