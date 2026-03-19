# Multiple host communication

**Consider the contents of this page as notes and a prototype. Some of the steps may not be correct**

For example, *ros2 topic list* on one host doesn't see the topics published from a different host. Another is *rqt_image_view* doesn't display camera frames published from a different host.

## More background

[ROS2 networking](https://docs.clearpathrobotics.com/docs/ros/networking/overview)

ROS2 uses DDS (Data Distribution Service) for discovery and communication. Here's the systematic checklist for cross-host discovery. work through the steps in order.


## 0. Setup a test publisher on the robot
```
export ROS_DOMAIN_ID=99
ros2 topic pub -r 1 -n troubleshoot /troubleshoot std_msgs/msg/String '{"data":"troubleshooting"}'
```

## 1. Network Layer

**Both hosts must be on the same subnet with multicast enabled.**

- On each of the robot and RQ-Terminal, delete any duplicate routes
- Verify they can ping each other by IP
- Verify multicast works: `ping 239.255.0.1`
  - this requires a ROS Humble node running on the network
  - `ip mroute show` to verify a route for multicast traffic
  - try the ubuntu package `omping`
- Check that the NIC being used is the one on the shared subnet (not loopback, not a Docker bridge, not VPN tun interface)
- Firewall: UDP ports 7400–7500 must be open bidirectionally (DDS discovery uses 7400 for SPDP). Also TCP/UDP for user traffic, typically 7412+ depending on participant count

## 2. ROS_DOMAIN_ID Must Match

```bash
echo $ROS_DOMAIN_ID
```
Default is 0 if unset, but if one host has it set and the other doesn't, they won't find each other. Set explicitly on both:
```bash
export ROS_DOMAIN_ID=0
```

## 3. RMW Implementation Must Match

```bash
echo $RMW_IMPLEMENTATION
```
If one host uses `rmw_fastrtps_cpp` and the other uses `rmw_cyclonedds_cpp`, they will not communicate. Either standardize on one, or configure them to interoperate (possible but painful). Humble defaults to Fast-DDS.

## 4. ROS_LOCALHOST_ONLY Must Be Off

```bash
echo $ROS_LOCALHOST_ONLY
```
If this is `1` on either host, that host will only communicate with itself. Must be `0` or unset.

## 5. Network Interface Selection

If the host has multiple NICs (very common — Ethernet + WiFi + Docker bridge + loopback), DDS may bind to the wrong one.

**For Fast-DDS**, create an XML profile to force the interface:
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<profiles xmlns="http://www.eprosima.com/XMLSchemas/fastRTPS_Profiles">
  <transport_descriptors>
    <transport_descriptor>
      <transport_id>CustomUDPTransport</transport_id>
      <type>UDPv4</type>
      <interfaceWhiteList>
        <address>192.168.1.100</address>  <!-- your actual IP -->
      </interfaceWhiteList>
    </transport_descriptor>
  </transport_descriptors>
  <participant profile_name="default_participant" is_default_profile="true">
    <rtps>
      <userTransports>
        <transport_id>CustomUDPTransport</transport_id>
      </userTransports>
    </rtps>
  </participant>
</profiles>
```
Then: `export FASTRTPS_DEFAULT_PROFILES_FILE=/path/to/profile.xml`

**For CycloneDDS**:
```bash
export CYCLONEDDS_URI='<CycloneDDS><Domain><General><Interfaces><NetworkInterface name="eth0"/></Interfaces></General></Domain></CycloneDDS>'
```

## 6. Diagnostic Commands

Run these on the host that can't see the topics:

```bash
# Check what participants DDS can see
ros2 daemon stop && ros2 daemon start
ros2 node list

# Force re-scan
ros2 topic list --no-daemon

# Check if it's a daemon cache issue (common)
ros2 topic list  # uses daemon cache
ros2 topic list --no-daemon  # bypasses cache, queries DDS directly
```

If `--no-daemon` finds topics but `ros2 topic list` doesn't, it's a stale daemon — kill it with `ros2 daemon stop`.

## 7. Typical Failure Sequence to Work Through

1. Ping works → basic connectivity OK
2. Multicast ping fails → fix switch/firewall, or switch to unicast peer discovery
3. Multicast works but still no discovery → check `ROS_LOCALHOST_ONLY`, `ROS_DOMAIN_ID`, RMW mismatch
4. Still failing → almost certainly a wrong NIC binding issue; force the interface via DDS config
5. Works intermittently → multicast is flaky on WiFi; consider unicast initial peers

## If Multicast Is Not an Option

Configure static peer discovery. For Fast-DDS, add the remote host's IP as an initial peer in the XML profile. For CycloneDDS:

```bash
export CYCLONEDDS_URI='<CycloneDDS><Domain><General><AllowMulticast>false</AllowMulticast></General><Discovery><Peers><Peer address="192.168.1.101"/></Peers></Discovery></Domain></CycloneDDS>'
```