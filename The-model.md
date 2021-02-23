Besides making changes to the roms via the update and remove functions described [earlier](https://github.com/JGdijk/roms/wiki/Add---Update---Remove), you can also use the **update** and **remove** functions directly on the retrieved model.

   
    roms.use('project').find(1).subscribe((project) => {
        this.project = project;
    }
 
    // to update
    this.project.update({name: 'new_name');

    // or to remove
    this.project.remove();