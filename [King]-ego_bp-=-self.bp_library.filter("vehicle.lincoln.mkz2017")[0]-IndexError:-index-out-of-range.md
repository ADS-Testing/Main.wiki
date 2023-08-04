# Context
```Shell
$ bash run_generation_transfuser.sh
```

# Error
```Shell
Traceback (most recent call last):
  File "generate_scenarios.py", line 634, in <module>
    main(args)
  File "generate_scenarios.py", line 465, in main
    engine.run()
  File "generate_scenarios.py", line 129, in run
    cost_dict, num_oob_per_t = self.unroll_simulation()
  File "generate_scenarios.py", line 344, in unroll_simulation
    town=self.town,
  File "/home/ubuntu/king/proxy_simulator/renderer.py", line 449, in initialize_carla_state
    ego_bp = self.bp_library.filter("vehicle.lincoln.mkz2017")[0]
IndexError: index out of range
```

# Solution
In Carla 0.9.14 version, the vehicle name "vehicle.lincoln.mkz2017" was changed to "vehicle.lincoln.mkz_2017". You need to modify the line 449 in "king/proxy_simulator/renderer.py" as follows:

Before modification:
```python
ego_bp = self.bp_library.filter("vehicle.lincoln.mkz2017")[0]
```

After modification:
```python
ego_bp = self.bp_library.filter("vehicle.lincoln.mkz_2017")[0]
```