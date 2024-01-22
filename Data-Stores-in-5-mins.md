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

### JSON Data Store

1. Allows storing any valid JSON blob
1. The entire blob is read/written when accessed
1. Very flexible but not optimal for large datasets
1. Stored in the backend's database, one row per instance

### JSON File Data Store

1. Allows storing any valid JSON blob
1. The entire blob is read/written when accessed
1. Very flexible but not optimal for large datasets
1. Stored in a file that is committed to git along with process models
1. Good for small static global data that should be included in PRs/promoted to other environments

### Keyed-Key-Value (KKV) Data Store

1. Allows storing any valid JSON blob
1. Each blob is segmented by two levels of keys
   1. An example use case, could be used to manage car lots for a large nationwide dealership
   1. Top level key is the car lot id
   1. Second level keys could be "inventory", "employees", "weekly-deals", etc
1. Data is lazy loaded via a function pointer placed in task data
1. A subset of data is read/written when accessed
1. Stored in the backend's database, one row per instance/top level key/secondary key
1. Good for larger datasets

### Type Ahead Data Store

1. Requires a structured JSON blob that details records to be used by the Type Ahead Widget
1. Allows records to be indexed with different search terms (Dan, dan@, Mr. Funk, His Funkness -> Dan Funk)
1. Is write-only from within BPMN diagrams
1. Requires the entire data to be loaded in one shot
1. Stored in the backend's database, one row per instance/search term
1. Good only if you are using the Type Ahead Widget