Welcome to the CourtCounter wiki!

Listing important learning for using ViewModel:

View Model doesnt persist the data.
ViewModels hold transient data used in the UI but they don’t persist data. Once the associated UI Controller (fragment/activity) is destroyed or the process is stopped, the ViewModel and all the contained data gets marked for garbage collection.

For Data Persistence, make use of local database, Shared Preferences, and/or the cloud.

For more info Read this blog:
https://medium.com/androiddevelopers/viewmodels-persistence-onsaveinstancestate-restoring-ui-state-and-loaders-fc7cc4a6c090