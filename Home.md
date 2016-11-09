# Overview 
This repository contains private patches to Netdisco 2. Most of these are ports of modifications I made to Netdisco 1.3 to satifsy some enterprise customer requirements. If any of these seem useful to you, you are welcome to use them with the same license as the rest of Netdisco. 

Each patch is a separate branch that can be applied to the official source code from git://git.code.sf.net/p/netdisco/netdisco-ng

# List of Patch Branches
## optional_set_canonical_ip
When discovering an element, Netdisco tries to find its primary IP and will use it as key in device.ip, even when another IP/hostname was used as argument to discover. This is problematic when running with other management systems, since the same device might now be known with different names in some places. This patch adds the option to run 

`netdisco-do discover -d 192.0.2.1 -e no_canonical_ip` 

so the device address will be exactly what was passed.


