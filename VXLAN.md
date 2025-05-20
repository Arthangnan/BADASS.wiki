**VXLAN (Virtual Extensible LAN)** is a network virtualization technology designed to address the scalability limitations of traditional VLANs, particularly in large cloud computing and data center environments. It essentially creates a Layer 2 overlay network on top of an existing Layer 3 underlay network. 

Here's a breakdown of how it works:

1.  **Encapsulation:** The core mechanism of VXLAN is **encapsulation**. When a device in a VXLAN segment sends an Ethernet frame, the **VXLAN Tunnel Endpoint (VTEP)** connected to that device encapsulates the original Layer 2 frame within a new packet.  This new packet consists of:
    *   The original inner Ethernet frame (Layer 2). 
    *   A **VXLAN header**. 
    *   A **UDP header** (VXLAN uses UDP port 4789 by default). 
    *   An outer **IP header** (Layer 3). 
    *   An outer **Ethernet header** (Layer 2) for the underlay network. 

2.  **VXLAN Header and VNI:** The VXLAN header contains a crucial element called the **VXLAN Network Identifier (VNI)**.  The VNI is a 24-bit identifier that uniquely identifies a specific VXLAN segment (or tenant network).  This provides a much larger address space (over 16 million segments) compared to the 4096 limit of traditional VLANs.  Devices within the same VXLAN segment share the same VNI.

3.  **VTEP (VXLAN Tunnel Endpoint):** VTEPs are network devices (like switches or routers) that handle the encapsulation and decapsulation of VXLAN packets.  They reside at the edge of the VXAXN network and map the internal Layer 2 segments (often VLANs) to the VXLAN overlay.  VTEPs have IP addresses in the underlay network and communicate with each other using these IP addresses. 

4.  **Underlay Routing:** Once encapsulated, the VXLAN packet is treated as a standard UDP/IP packet by the underlying physical network.  The underlay network routes the packet based on the outer IP header (the destination VTEP's IP address) without needing to understand the inner Layer 2 frame or the VNI.  This allows VXLAN segments to span across different Layer 3 subnets and physical locations, leveraging the existing IP routing infrastructure. 

5.  **Decapsulation:** When the encapsulated packet reaches the destination VTEP, the VTEP removes the outer IP, UDP, and VXLAN headers.  It then uses the VNI in the VXLAN header to identify the correct VXLAN segment and forwards the original inner Ethernet frame to the destination device within that segment. 

6.  **Control Plane:** To forward traffic correctly, VTEPs need to know which VTEP is associated with which VNI and where specific MAC addresses reside within the VXLAN overlay. While early implementations relied on flooding (similar to traditional Ethernet), modern VXLAN deployments often use a control plane protocol like **BGP EVPN (Border Gateway Protocol Ethernet VPN)** to distribute this information efficiently and scale the network. 

In essence, VXLAN creates virtual Layer 2 networks that are decoupled from the physical Layer 3 infrastructure, offering greater scalability, flexibility, and multi-tenancy capabilities for modern data centers and cloud environments. 

***

For our case, the routers will be the **termination points** of the **VXLAN** = the **VTEP**s.
We create a **bridge** in the router to **bridge** between the **VXLAN** interface and the usual interface (eth0 or eth1), the hosts send their packets to the router as usual, it's transparent for them.

***

Reference explanation for the whole process, with a lot of useful details : https://vincent.bernat.ch/en/blog/2017-vxlan-linux (french version available)