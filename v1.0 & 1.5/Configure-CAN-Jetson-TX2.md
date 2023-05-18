## Configure CAN for Jetson TX2

### Enable kernel modules

1. Open `/etc/modprobe.d/blacklist-mttcan.conf` and comment out or delete the line `mttcan`. This will allow the kernel module to load on boot.

2. Reboot the Jetson.

3. To list kernel modules, run:
    ```
    sudo lsmod
    ```
    You should see the `mttcan` module as well as `can`, `can_raw`, and `can_dev`.

4. Insert the modules by running:

    ```
    sudo modprobe can
    ```

    ```
    sudo modprobe can_raw
    ```

    ```
    sudo modprobe mttcan
    ```

### Enable CAN interfaces

1. Configure CAN interface for both CAN busses

    ```
    sudo ip link set can0 type can bitrate 500000 dbitrate 2000000 berr-reporting on fd on
    ```

    ```
    sudo ip link set can1 type can bitrate 500000 dbitrate 2000000 berr-reporting on fd on
    ```

2. Bring interfaces online

    ```
    ip link set up can0
    ```

    ```
    ip link set up can1
    ```

3. Configuration complete!

### Enable CAN interfaces automatically on boot

1. Follow steps above to enable kernel modules

2. Replace the `source` line in `/etc/network/interfaces` with the following

    ```
    source /etc/network/interfaces.d/*
    ```
3. Run the following to create a new config file for `can0`

    ```
    sudo nano /etc/network/interfaces.d/can0
    ```

    and copy in the below configuration

    ```
    auto can0
    iface can0 inet manual
    pre-up /sbin/ip link set $IFACE type can bitrate 500000 dbitrate 2000000 berr-reporting on fd on
    up /sbin/ip link set up $IFACE
    down /sbin/ip link set down $IFACE
    ```

4. Repeat the above process for `can1`

    ```
    sudo nano /etc/network/interfaces.d/can1
    ```

    and copy in the below configuration

    ```
    auto can1
    iface can1 inet manual
    pre-up /sbin/ip link set $IFACE type can bitrate 500000 dbitrate 2000000 berr-reporting on fd on
    up /sbin/ip link set up $IFACE
    down /sbin/ip link set down $IFACE
    ```

5. Reboot. Both `can0` and `can1` should be present and `UP`. To confirm, run:

    ```
    ip a
    ```

### Testing & troubleshooting

- Use the following command to query details about a CAN interface (where X is the CAN interface you want to query):

  ```
  ip -details -statistics link show canX
  ```

- By connecting the two CAN interfaces together, you can ensure data can be sent back and forth between them by using the `cansend` and `candump` utils.

  ex.

  ```
  cansend can0 123#abcdabcd
  ```

  ```
  candump can1
  ```
