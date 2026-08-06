# Verifying ROS network functionality
1. **Remove duplicate default routes**

Verify each host has only one default route
```

ip route show default
```
If there's more than one default route, keep only the default route to Internet connectivity. Delete the other route with
```
ip route delete default via <IP address>
```
2. **The hosts must be connected to the same network**

Find each host's connected networks with
```
ip route show | egrep -v 'default|docker0| zt'
```
If only one route is displayed, the other host must be connected to that same network. If both hosts are connected to more than one of the same networks, disconnect at least one host from all but one of the common networks. Use nmtui to temporarily deactivate a network or physically disconnect the network's cable.

3. **ROS_DOMAIN_ID must be set the same on both hosts**
```
env | grep ROS_DOMAIN
export ROS_DOMAIN_ID=##
```
4. **ICMP network traffic must be allowed between the hosts**

On each host
```
ping <OTHER_HOST_IPv4>
ping <OTHER_HOST_IPv6>
```
5. **UDP and TCP traffic allowed**

Ports 7400–7500, 32150 and the multicast address 239.255.0.1 must be allowed, bidirectionally, between the two hosts.
```
sudo apt install netcat-openbsd socat
```
On the robot
```
netcat -u -l -p 7400
netcat -u -l -p 7412
```
and on the other host
```
echo "ROS test for UDP 7400" | netcat -u <ROBOT_IP> 7400
echo "ROS test for UDP 7412" | netcat -u <ROBOT_IP> 7412
```

6. **Broadcast traffic allowed**

On the robot
```
socat UDP-RECVFROM:7400,broadcast,fork -
```
and on the other host
```
echo "ROS broadcast 7400" | socat - UDP-DATAGRAM:<NETWORK_BROADCAST_IP>:7400,broadcast
```

7. **Multicast traffic must be allowed**

See [ROS enable multicast](https://docs.ros.org/en/humble/How-To-Guides/Installation-Troubleshooting.html#enable-multicast). First, confirm multicast ie enabled on the interfaces by looking for "MULTICAST" in the output of
```
ip a show dev eth0
```

Then, on the robot where the ROS nodes are running (such as the Roboquest application)
```
socat UDP4-RECVFROM:7400,ip-add-membership=239.255.0.1:<INTERFACE>,fork -
```
and on the other host
```
echo "ROS multicast test" | socat STDIO UDP4-DATAGRAM:239.255.0.1:7400
```
# Administration

## To use a "jump host" for reaching a host to which your workstation doesn't have a route, use
```
ssh -L 8443:<DESTINATION_HOST:443 <username>@<JUMPHOST_IP>
```
and then
```
https://<JUMPHOST_IP:8443/
```

## Monitoring multicast traffic

* [Multicast with tcpdump](https://oneuptime.com/blog/post/2026-03-20-monitor-multicast-traffic-tcpdump/view)
* ip maddr show dev eth0

### ROS multicast traffic
#### from the ROS daemon on each host
1. <HOST_IP> to 239.255.0.1.32150: UDP, each second 

## To disable multicast on an interface
```
ip link set <INTERFACE> multicast off
```


[Return to RQ Terminal](https://github.com/billmania/roboquest_core/wiki/Terminal-for-troubleshooting)