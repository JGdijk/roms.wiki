If you query the data as an observable, the observable will be triggered every time the concerning data was changed. In some cases however, you might want to have some more control over when roms triggers the observable. 

To stop roms triggering all its observables use the **hold()** function.

    roms.hold();

After all the updates are done that you want to "bundle", use the **continue()** function.

    roms.continue();

At the moment, all the updates that were made in the time of "holding" are bundled and executed in the order of "remove" -> "detach" -> "add" -> "attach" -> "update" regardless of the order the updates where made in. We are considering a more chronological execution of the actions made in "holding", but until this has been implemented be aware of this.