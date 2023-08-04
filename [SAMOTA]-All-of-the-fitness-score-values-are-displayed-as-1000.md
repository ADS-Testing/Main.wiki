# Context
Checking output in `/implementation/runner/output/temp` directory

# Error
All of the fitness score is displayed like following manner.
```text
2023-08-04 10:07:31,933 Started
2023-08-04 10:10:27,825 [1, 1, 0, 1, 0, 1, 1, 1, 0, 0, 4, 0, 2, 1, 1, 0]:1000,1000,1000,1000,1000,1000
```

# Solution
By referring to this [code](https://github.com/ADS-Testing/SAMOTA/blob/main/implementation/runner/runner.py#L196), we can resolve the error by adding Results folder.

```bash
mkdir {PATH_OF_REPOSITORY}/SAMOTA/implementation/runner/Results
```

# Intended outcome
```text
08-04-2023 10:27:10 | Location(x=30.869696, y=-128.483841, z=0.242859)>DfC:0.0000,DfV:8.90,DfP:10.41,DfM:19.76,DT:35.13
08-04-2023 10:27:11 | Location(x=30.869696, y=-128.483841, z=0.177575)>DfC:0.0000,DfV:8.90,DfP:10.41,DfM:19.76,DT:35.13
08-04-2023 10:27:12 | Location(x=30.869696, y=-128.483841, z=0.090848)>DfC:0.0000,DfV:8.90,DfP:10.42,DfM:19.76,DT:35.13
```

