# Reporting issues with Roboquest

Some basic information about the robot where the issue occurred (or continues to occur) is required in order to begin investigating. The ultimate goal is to be able to reproduce the issue.

## Information to collect

These are the details required to investigate an issue. The preferred option is to connect an RQ Terminal to the robot with the issue. The alternative is to manually collect the information and then include in your issue report.

### Connect the RQ Terminal

1. Arrange a date and time to investigate the issue with Stephen and Bill
2. Bring the RQ Terminal online, connect it to the Internet, and start the ZeroTier VPN
3. Connect the RQ Terminal's serial console to the robot
4. Make an Ethernet wired network connection between the robot and the Internet
5. Power the robot

### Collect manually

1. Power the robot
1. Connect the robot to the Internet
1. ssh to the robot as roboquest
1. Execute the following, collect all the results, and send to Stephen/Bill
```
sudo -i
script /tmp/issue_report.txt

# copy and paste starting after this comment
tail -50 /opt/updater/updater.log
cat /opt/persist/versions.json
cat /opt/persist/configuration.json
cat /opt/persist/rq_server.log
cat /opt/persist/i2c/*
cat /opt/roboquest/version
cd /opt/docker/volumes/ros_logs/_data ; cat $(ls -1tr python3*)
/usr/local/bin/backup.sh
# stop copying before this line

exit
```
1. Copy the file /tmp/issue_report.txt back to your computer
1. Send issue_report.txt to Stephen/Bill