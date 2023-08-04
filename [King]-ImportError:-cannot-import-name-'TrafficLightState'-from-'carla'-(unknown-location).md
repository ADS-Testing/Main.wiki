# Context
```Shell
$ bash run_generation.sh 
```

# Error
```Shell
:carla_server/PythonAPI:carla_server/PythonAPI/carla:carla_server/PythonAPI/carla/dist/carla-0.9.12-py3.7-linux-x86_64.egg:/home/ubuntu/king/leaderboard:/home/ubuntu/king/scenario_runner
pygame 2.0.1 (SDL 2.0.14, Python 3.7.10)
Hello from the pygame community. https://www.pygame.org/contribute.html
Traceback (most recent call last):
  File "generate_scenarios.py", line 17, in <module>
    from driving_agents.king.expert.expert_agent import AutoPilot
  File "/home/ubuntu/king/driving_agents/king/expert/expert_agent.py", line 21, in <module>
    from external_code.lbc.bird_view.utils.map_utils import MapImage
  File "/home/ubuntu/king/external_code/lbc/bird_view/utils/map_utils.py", line 13, in <module>
    from carla import TrafficLightState as tls
ImportError: cannot import name 'TrafficLightState' from 'carla' (unknown location)
```

# Solution
Set PYTHONPATH to egg file in the script properly
```Shell
export PYTHONPATH=$PYTHONPATH:${CARLA_ROOT}/PythonAPI/carla/dist/carla-0.9.XX-py3.7-linux-x86_64.egg
```