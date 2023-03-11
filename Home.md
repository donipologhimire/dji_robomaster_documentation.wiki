
# # # Setup Connection to the DJI robot using your Local Router 
```python
class Robot:
    def __init__(self, drivetrain):
        robomaster.config.ROBOT_IP_STR = "192.168.1.3"  # this is how you define your robots ip 
        self.ep_robot = robot.Robot()
        self.ep_robot.initialize(conn_type="sta") # ap = hotspot , sta = network connection rndis=  means using USB connection
        self.ep_chassis = self.ep_robot.chassis
        self.drivetrain = drivetrain
```