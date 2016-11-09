# Overview 
This repository contains private patches to Netdisco 2. Most of these are ports of modifications I made to Netdisco 1.3 to satifsy some enterprise customer requirements. If any of these seem useful to you, you are welcome to use them with the same license as the rest of Netdisco. 

Each patch is a separate branch that can be applied to the official source code from git://git.code.sf.net/p/netdisco/netdisco-ng

# List of Patch Branches
## node_ip_l3device
This patch adds an additional table that tracks the layer 3 device of node_ip entries. In a large network, this was handy to both better understand the structure and generate various reports, e.g. impact of router down situation on the devices/serivces using it as a gateway. 



