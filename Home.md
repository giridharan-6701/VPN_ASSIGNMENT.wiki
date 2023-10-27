Welcome to the VPN_ASSIGNMENT 

_Task 1: Network Setup_

We will first set up the network for the gateway, followed by Host V then
Host U. After which, we will test that the network behavior's is in line with
what is suggested for the lab.

For the Gateway, set up a additional network adapter. Before booting up
the VM, navigate to the Network panel by selecting the right machine,
followed by Settings and then Network . Navigate to Adapter 2 , check
the box for “Enable Network Adapter”, and fill in the following fields as
according to the image below:

Gateway Server:

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/48eb7ab8-b5c0-42b1-8864-4d19755fa6fb)

Gateway to all the host

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/e7cc1080-2954-4103-a1e8-0154e280df77)

Checking the ping commands to all the IP

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/0fc8611e-ca7f-44e7-bdd9-fd8d0b2311f0)

The devices are not connecting since that are not on the same network.

_Task 2: Create and Configure TUN Interface_

Task 2.a: Name of the Interface_

````
import fcntl
import struct
import os
import time
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack(’16sH’, b’ lin%d’, IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode(’UTF-8’)[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
while True:
time.sleep(10)
````

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/7b2c4578-379f-4218-918f-768e0b5e6251)

the above code create a new TUN interface lin0 ip address | grep lin0

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/6ad4b3ec-9b46-4ec2-9113-499db89cd44c)

_Task 2.b: Set up the TUN Interface_

````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
while True:
time.sleep(10)
# Your packet processing logic can go here
````
![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/eb6ef05b-461d-435e-8885-3a786df81b30)

In the first line, UP, LOWER_UP indicates that the suz0 tunnel interface is enabled,and the device is
connected to the network.
The last line indicates that the IP address subnet 192.168.53.99/24 was assigned to the tun interface.

_Task 2.c: Read from the TUN Interface_

````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
while True:
try:
# Get a packet from the tun interface
packet = os.read(tun, 2048)
# Process the packet using Scapy
ip = IP(packet)
# Add your packet processing logic here
print(ip.summary())
except Exception as e:
print(f"Error processing packet: {e}")
time.sleep(1) # Adjust the sleep time as needed
````

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/f3d5e738-ed1e-4c94-8605-afa6a2617831)

Please run the revised lin.py program on Host U, configure the TUN interface accordingly, and then
conduct the following experiments. Please describe your observations:

=> On Host U, ping a host in the 192.168.53.0/24 network. What are printed out by the lin.py
program? What has happened? Why?

At the same time, tun.py prints IP / ICMP 192.168.53.99 > 192.168.53.20 echo- request 0 / Raw as
seen below.

_Task 2.d: Write to the TUN Interface_

After getting a packet from the TUN interface, if this packet is an ICMP echo request packet,
construct a corresponding echo reply packet and write it to the TUN interface. Please provide
evidence to show that the code works as expected.

the above process can be done by using this code

````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
pkt_in = IP(bytes_in)
if ICMP in pkt_in and pkt_in[ICMP].type == 8:
return True
return False
# Function to create an ICMP echo reply
def create_icmp_reply(bytes_in):
pkt_in = IP(bytes_in)
ip_out = IP(src=pkt_in.dst, dst=pkt_in.src)
pkt_out = ip_out / pkt_in.payload
pkt_out[ICMP].type = 0
return bytes(pkt_out)
while True:
try:
# Get a packet from the tun interface
packet = os.read(tun, 2048)
# Check if the packet is an ICMP echo request
if check_icmp_req(packet):
# Create an ICMP echo reply packet
reply_bytes = create_icmp_reply(packet)
# Write the reply to the tun interface
os.write(tun, reply_bytes)
else:
# Process the packet using Scapy
ip = IP(packet)
print(ip.summary())
except Exception as e:
print(f"Error processing packet: {e}")
time.sleep(1) # Adjust the sleep time as needed
````
![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/90ee1de7-654a-47ef-be22-bebcc85f6e5d)

Instead of writing an IP packet to the interface, write some arbitrary data to the interface, and report
your observation.

````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
pkt_in = IP(bytes_in)
if ICMP in pkt_in and pkt_in[ICMP].type == 8:
return True
return False
while True:
try:
# Get a packet from the tun interface
packet = os.read(tun, 2048)
# Check if the packet is an ICMP echo request
if check_icmp_req(packet):
# Write arbitrary data to the tun interface
os.write(tun, bytes("arbitrary data", encoding="utf-8"))
else:
# Process the packet using Scapy
ip = IP(packet)
print(ip.summary())
except Exception as e:
print(f"Error processing packet: {e}")
time.sleep(1) # Adjust the sleep time as needed
````

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/bff43db1-4856-4b22-a471-54bc0b855475)

When sudo ./task26.py is run, WireShark can be used to capture the packets in lin0 interface. After
ping 192.168.53.20 is executed in a new terminal, WireShark logs the following packets:

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/821f3868-b656-4bc2-894e-074cad87469d)

Based on the above, it can be observed that because arbitrary data instead of IP packets were
written to the interface, the bytes written to the tunnel were not valid and the request pings do not
receive responses.

_Task 3: Send the IP Packet to VPN Server Through a Tunnel_

On Host U, a host in 192.168.53.0/24 , 192.168.53.20 was pinged as seen below.

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/0987b5c8-69ce-4a47-ad4e-754c396f5f71)

As seen, the packets are transmitted but there were no ICMP echo reply packets. At the same time,
Inside: 192.168.53.99 --> 192.168.53.20 statements are printed on the VPN Server as seen below.

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/fe156f4d-14e5-47e8-b31f-94ac53ef93f1)

Our ultimate goal is to access the hosts inside the private network 192.168.60.0/24 using the tunnel.
Let us ping Host V, and see whether the ICMP packet is sent to VPN Server through the tunnel. If not,
what are the problems?

On Host U, a host in 192.168.60.0/24 , 192.168.60.20 , is pinged as shown below. Note that
suz_client.py should still be running in a separate terminal.

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/95a00c58-abe2-44e6-953c-81acb7e41c1d)

However, the VPN Server does not receive the packets and thus the suz_server.py script does not
output anything as seen below.

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/ed3a4817-7ead-4e41-8a5b-017fa6569650)

we need to solve this problem, so the ping packet can be sent through the tunnel. This is done
through routing, i.e., packets going to the 192.168.60.0/24 network should be routed to the TUN
interface and be given to the suz_client.py program.

In tun_client.py , the following line can be added to route packets meant for 192.168.60.0/24
through the lin0 tunnel.

_os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))_

since I incorporated this command in the code itself I omitted this On Host U, after the routing is
done, 192.168.60.20 is pinged again as shown below

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/0f43d713-05ee-46e0-b1e1-48ab30b3367d)

On the VPN Server, we can now see that the ICMP packets are received as shown below.

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/cdcf91e8-b184-46c8-9820-210bd738601e)

Transferring of ICMP to the internal network

````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Configuration for the VPN Server
SERVER_IP = "10.0.2.4" # Replace with the actual server IP address
SERVER_PORT = 9090 # Replace with the actual server port number
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
# Create a UDP socket for sending data
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
pkt_in = IP(bytes_in)
if ICMP in pkt_in and pkt_in[ICMP].type == 8:
return True
return False
# Function to create an ICMP echo reply
def create_icmp_reply(bytes_in):
pkt_in = IP(bytes_in)
ip_out = IP(src=pkt_in.dst, dst=pkt_in.src)
pkt_out = ip_out / pkt_in.payload
pkt_out[ICMP].type = 0
return bytes(pkt_out)
try:
while True:
# Get a packet from the tun interface
packet = os.read(tun, 2048)
# Check if the packet is an ICMP echo request
if check_icmp_req(packet):
# Create an ICMP echo reply packet
reply_bytes = create_icmp_reply(packet)
# Write the reply to the tun interface
os.write(tun, reply_bytes)
else:
# Send the packet via the tunnel using UDP
sock.sendto(packet, (SERVER_IP, SERVER_PORT))
time.sleep(1) # Adjust the sleep time as needed
except Exception as e:
print(f"Error processing packet: {e}")
finally:
# Close the resources when done
os.close(tun)
sock.close()
````

after this we will use the other client.py code to send ICMP packet to the internal network
192.168.60.1

````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
# Add a route for the 192.168.60.0/24 network through the tun interface
os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))
# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
pkt_in = IP(bytes_in)
if ICMP in pkt_in and pkt_in[ICMP].type == 8:
return True
return False
# Define the server's IP address and port
SERVER_IP = "10.0.2.4" # Replace with the actual server IP address
SERVER_PORT = 9090 # Replace with the actual server port number
# Create a UDP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
while True:
try:
# Get a packet from the tun interface
packet = os.read(tun, 2048)
# Check if the packet is an ICMP echo request
if check_icmp_req(packet):
# Write arbitrary data to the tun interface
os.write(tun, bytes("arbitrary data", encoding="utf-8"))
else:
# Process the packet using Scapy
ip = IP(packet)
print(ip.summary())
# Send the packet via the tunnel
sock.sendto(packet, (SERVER_IP, SERVER_PORT))
except Exception as e:
print(f"Error processing packet: {e}")
time.sleep(1) # Adjust the sleep time as needed
````

server program

server program for task 3

````
#!/usr/bin/python3
import socket
from scapy.all import *
IP_A = "0.0.0.0"
PORT = 9090
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((IP_A, PORT))
while True:
data, (ip, port) = sock.recvfrom(2048)
print("{}:{} --> {}:{}".format(ip, port, IP_A, PORT))
pkt = IP(data)
print("Inside: {} --> {}".format(pkt.src, pkt.dst))
````

_Task 4: Set Up the VPN Server_

After tun server.py gets a packet from the tunnel, it needs to feed the packet to the kernel, so the
kernel can route the packet towards its final destination. This needs to be done through a TUN
interface, just like what we did in Task 2. Please modify tun server.py, so it can do the following: 

• Create a TUN interface and configure it.

• Get the data from the socket interface; treat the received
data as an IP packet. 

• Write the packet to the TUN interface. Before running the modified tun
server.py, we need to enable the IP forwarding. Unless specifi-cally configured, a computer will only
act as a host, not as a gateway. VPN Server needs to forward packetsbetween the private network
and the tunnel, so it needs to function as a gateway. We need to enable the IP forwarding for a
computer to behave like a gateway. 

IP forwarding can be enabled using the following command:

_$ sudo sysctl net.ipv4.ip_forward=1_

Since i have already incorporated this command in the program itself we can skip this command
now Testing. If everything is set up properly, we can ping Host V from Host U. The ICMP echo
requestpackets should eventually arrive at Host V through the tunnel. Please show your proof. It
should be noted that although Host V will respond to the ICMP packets, the reply will not get back to
Host U, because we have not set up everything yet. Therefore, for this task, it is sufficient to show
(using Wireshark) that the ICMP packets have arrived at Host V.

client

````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
# Add a route for the 192.168.60.0/24 network through the tun interface
os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))
# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
pkt_in = IP(bytes_in)
if ICMP in pkt_in and pkt_in[ICMP].type == 8:
return True
return False
# Define the server's IP address and port
SERVER_IP = "10.0.2.4" # Replace with the actual server IP address
SERVER_PORT = 9090 # Replace with the actual server port number
# Create a UDP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
while True:
try:
# Get a packet from the tun interface
packet = os.read(tun, 2048)
# Check if the packet is an ICMP echo request
if check_icmp_req(packet):
# Write arbitrary data to the tun interface
os.write(tun, bytes("arbitrary data", encoding="utf-8"))
else:
# Process the packet using Scapy
ip = IP(packet)
print(ip.summary())
# Send the packet via the tunnel
sock.sendto(packet, (SERVER_IP, SERVER_PORT))
except Exception as e:
print(f"Error processing packet: {e}")
time.sleep(1) # Adjust the sleep time as needed
````

server

````
#!/usr/bin/python3
import fcntl
import struct
import os
import socket
import subprocess
from scapy.all import *
# Enable IP forwarding
subprocess.run(["sudo", "sysctl", "net.ipv4.ip_forward=1"])
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_NO_PI = 0x1000
TUN_IP = "192.168.53.98" # IP address of the TUN interface on the server
SERVER_IP = "10.0.2.4" # VPN Server's IP on NAT Network
PORT = 9090
# Create the TUN interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'lin%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Set up the TUN interface with an IP address
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))
# Enable the TUN interface
os.system("ip link set dev {} up".format(ifname))
# Create a UDP socket to receive data from the VPN Client
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((SERVER_IP, PORT))
while True:
try:
data, (ip, port) = sock.recvfrom(2048)
print("{}:{} --> {}:{}".format(ip, port, SERVER_IP, PORT))
pkt = IP(data)
print("Inside: {} --> {}".format(pkt.src, pkt.dst))
# Write the packet to the TUN interface
os.write(tun, bytes(pkt))
except Exception as e:
print(f"Error processing packet: {e}")
````

Wireshark Output

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/a9bdd1b0-e13a-47a4-b4e2-6f943d41524a)

As seen, Host V receives the echo request packets from the Host U / VPN Client, meaning that the
task was performed successfully.

_Task 5: Handling Traffic in Both Directions_

On Host V, the default gateway has to be set as the Gateway with the following command:

server code

````
#!/usr/bin/python3
import fcntl
import struct
import os
import socket
import subprocess
import select
from scapy.all import *
# Enable IP forwarding
subprocess.run(["sudo", "sysctl", "net.ipv4.ip_forward=1"])
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_NO_PI = 0x1000
TUN_IP = "192.168.53.98" # IP address of the TUN interface on the server
SERVER_IP = "10.0.2.4" # VPN Server's IP on NAT Network
PORT = 9090
# Create the TUN interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'lin%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Set up the TUN interface with an IP address
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))
# Enable the TUN interface
os.system("ip link set dev {} up".format(ifname))
# Create a UDP socket to receive data from the VPN Client
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((SERVER_IP, PORT))
ip = "10.0.2.15" # NAT Network IP for VPN Client
while True:
# This will block until at least one interface is ready
ready, _, _ = select.select([sock, tun], [], [])
for fd in ready:
if fd is sock:
data, (ip, port) = sock.recvfrom(2048)
pkt = IP(data)
print("From socket <==: {} --> {}".format(pkt.src, pkt.dst))
os.write(tun, data)
if fd is tun:
packet = os.read(tun, 2048)
pkt = IP(packet)
print("From tun ==>: {} --> {}".format(pkt.src, pkt.dst))
sock.sendto(packet, (ip, port))
````

client code

````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
import select
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
# Add a route for the 192.168.60.0/24 network through the tun interface
os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))
# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
pkt_in = IP(bytes_in)
if ICMP in pkt_in and pkt_in[ICMP].type == 8:
return True
return False
# Define the server's IP address and port
SERVER_IP = "10.0.2.4" # Replace with the actual server IP address
SERVER_PORT = 9090 # Replace with the actual server port number
# Create a UDP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
while True:
try:
# This will block until at least one interface is ready
ready, _, _ = select.select([sock, tun], [], [])
for fd in ready:
if fd is sock:
data, (ip, port) = sock.recvfrom(2048)
pkt = IP(data)
print("From socket <==: {} --> {}".format(pkt.src, pkt.dst))
os.write(tun, bytes(pkt))
if fd is tun:
packet = os.read(tun, 2048)
pkt = IP(packet)
print("From tun ==>: {} --> {}".format(pkt.src, pkt.dst))
sock.sendto(packet, (SERVER_IP, SERVER_PORT))
except Exception as e:
print(f"Error processing packet: {e}")
time.sleep(1) # Adjust the sleep time as needed
````

Executing the server command in the gateway and do the same for the host U
on host U after that open a telnet connection on host U by typing the command telnet 192.168.60.101
(note: in this scenario we are going to access host_V shell on host_U using telnet the ip address
192.168.60.101 is the internal gateway address of Host_V) from the above we can access the host_v shell wireshark was captured on all the the devices host_u, gateway, host_v to check the packet flow on from host_u to host_v and return traffic from host_v to host_u via the gateway

packet captured on host_u

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/6f8e078e-ba3e-46f5-9741-ed08f5078a87)

packet captured on gateway

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/77c47e9b-6f7b-4153-91c3-d4e4f8589bc3)

packet captured on host_v

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/22eab865-8260-4f1e-8aeb-2b496b7b8f6a)

The communication is flawless and all the packets are flowing correctly as per the observations:

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/e1634035-bf9d-4c75-b54e-521dcec73b25)

![image](https://github.com/giridharan-6701/VPN_ASSIGNMENT/assets/94190302/5e2d1ee0-2a3b-4e9f-a9c0-8a02961cee25)

