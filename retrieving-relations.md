When querying a model that has relations, you can choose to use the with() function to specifically tell roms to add that relation to the models. The benefit of querying relations this way is that roms, if you query it as an observable, will update the relation data just as it would do the "main models" data if needed and trigger the observable. 

    roms.use('project').with('tasks').get().subscribe(...);

In this example, the observable will trigger if either something project related is changed, or any of its tasks. Because roms is immutable, if any of a projects tasks are changed, the project itself will also "change". 

If you don't use the with function you can still access the projects tasks by its key "project.tasks". For each relation a getter is set as default which when called will provide you with the relations data. Everytime this getter is called it will provide you with a new set of data which is always statically acquired and will never update.


