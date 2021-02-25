When querying a model that has relations, you can choose to use the **with()** function to specifically tell roms to add that relation to the models. The benefit of querying relations this way is that roms, if you query it as an observable, will update the relation data just as it would do the "main models" data if needed and trigger the observable. 

    roms.use('project').with('tasks').get().subscribe(...);

In this example, the observable will trigger if either something project related is changed, or any of its tasks. Because roms is immutable, if any of a projects tasks are changed, the project itself will also "change". 

If you don't use the with function you can still access the projects tasks by its key "project.tasks". For each relation a getter is set as default which when called will provide you with the relations data. Everytime this getter is called it will provide you with a new set of data which is always statically acquired and will never update.

Another benefit of using the with() function is that it accepts a callback as second parameter, in this callback you can add all the available statements. This makes it so you can chain relations, but also add where statements or order by statements. When data changes, roms will use all those statements to decide if an observable needs to be triggered or not.

    roms.use('project')
        .with('tasks', (callback) => {
             callback.where(...)
             callback.with(...)
             callback.orderBy(...)
        })
        .get().subscribe(...)

This enables you to make very complex statements, and its data will automatically be updated.