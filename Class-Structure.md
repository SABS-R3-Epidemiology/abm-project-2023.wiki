## Class 1

## Minicell 
**Location:** `abm-project-2023/abm_model/minicell.py`

The Minicell class ...............


### Methods
`update(dt)`: changes the status of each person into the minicell coherently with the model
                **inputs**: dt: the time lenght of the step to update
                **output**: None

`write_csv(path)`: upload the hystory on the file path.csv
                inputs: path: the path of the file where the hystory is being transcribed
                output: None

`handle(event)`: update the evets that are to be handled at the end of the time step
                inputs: event: the event to handle
                output: None