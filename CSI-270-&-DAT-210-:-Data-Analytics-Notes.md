# Pandas
In order to use Pandas library, you will need to `import pandas as pd` and `import numpy as np`
## Create
* DataFrame
  - Empty: `df = pd.DataFrame()`
  - From Dictionary:
    - `d = {'col1': ["a", "b"], 'col2': ["c", "d"]}`
    - `df = pd.DataFrame(data=d)`
```
    col1   col2
0      a      c
1      b      d
```
* ..
  - With empty columns
    - `df = pd.DataFrame(columns=['col1', 'col2', 'col3'])`

## Add
* Add New Column
  - Empty: `df['new_col'] = 0`
  - Based on formula: `df['new_col'] = np.concatenate(df['col1'], df['col2'])`
## Remove
* Remove Column
  - By name: `df.drop(['col1', 'col2'])`
  - By index: `df.drop(df.columns[i], axis=1)`