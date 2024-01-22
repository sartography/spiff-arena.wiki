# Data Stores

1. Allow BPMN Architects to define custom data models that can be shared across process instances
1. ClientA wants to deploy a website that will find a recipe based on selected ingredients, or allow the user to add an ingredient
   1. Not adding an ingredients table to the backend
   1. A Service Task could be used (postgres to to custom recipe backend)
   1. Or a Data Store could be added with reads and writes modeled in the diagram
1. There can be many types of Data Stores, each handle the structure and persistence of the stored data
1. Data Stores are implemented in the backend and must be registered with SpiffWorkflow
1. When a Data Store is added to a process model, the type of Data Store and its identifier is defined
1. To/From arrows are then drawn which cause data to be put it/taken from task data
1. They work a lot like data objects, main difference is the data persists outside of the process instance

## Current Data Stores

### JSONDataStore

1. Allows storing any valid JSON blob
1. The entire blob is read/written when accessed
1. Very flexible but not optimal for large datasets
1. Stored in the backend's database, one row per instance

### JSONFileDataStore

1. Allows storing any valid JSON blob
1. The entire blob is read/written when accessed
1. Very flexible but not optimal for large datasets
1. Stored in a file that is committed to git along with process models
1. Good for small static global data that should be included in PRs/promoted to other environments