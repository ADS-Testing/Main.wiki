# Context
```Shell
$ bash run_generation.sh 
```

# Error
```Shell
ModuleNotFoundError: No module named 'agents.navigation.global_route_planner_dao'
```

# Solution
```Shell
Downgrade to an older version of carla(0.9.11-)
or
Replace GlobalRoutePlannerDAO to GlobalRoutePlanner
```