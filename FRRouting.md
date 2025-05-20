🧠 What FRRouting really is
At its core, FRRouting (FRR) is a suite of C programs that implement routing protocols. These programs interact with the Linux kernel’s routing table, which is where the actual decisions about packet forwarding are made.

Think of FRR like this:

🛣️ The Linux kernel can drive, but doesn’t know the roads. FRR is the GPS — it tells the kernel which routes to use.

Each protocol (like BGP, OSPF, etc.) runs in its own daemon, and these daemons:

- Speak the protocol (e.g. talk BGP with other routers)

- Compute the best path

- Tell the Linux kernel to update the routing table

FRR uses a central daemon called zebra, which:

- Talks to the kernel routing table

- Receives route updates from bgpd, ospfd, etc.

- Installs the best routes into the kernel