Welcome to the ros2-robotino wiki!

This Robotino ROS2 driver uses the [robotinoapi2](https://doc.openrobotino.org/download/RobotinoAPI2/rec_robotino_api2/), which requires the packages:
- rec-rpc
- robotino-api2
- robotino-daemons
- robotino-dev
along with the following services (provided by those packages), which are used to communicate with the hardware components:
- rpcd
- controld3
- gyrod

It is very important that these services are running and that the `rpcd` service is run in user mode, as otherwise the ROS2 driver (which also runs in user mode) lacks permissions to control the hardware.
This can be achieved by patching the rpcd.service
```bash
sed -i '7 a\User=robotino\nGroup=robotino' /etc/systemd/system/rpcd.service
```
Enable and start the services, e.g., using:
```bash
systemctl enable rpcd.service
systemctl start rpcd.service
systemctl status rpcd.service
```
