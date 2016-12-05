# Overview 
This repository contains private patches to Netdisco 2. Most of these are ports of modifications I made to Netdisco 1.3 to satifsy some enterprise customer requirements. If any of these seem useful to you, you are welcome to use them with the same license as the rest of Netdisco. 

Each patch is a separate branch that can be applied to the official source code from git://git.code.sf.net/p/netdisco/netdisco-ng

# List of Patch Branches
## node_ip_l3device
This patch adds an additional table that tracks the layer 3 device of node_ip entries. In a large network, this was handy to both better understand the structure and generate various reports, e.g. impact of router down situation on the devices/serivces using it as a gateway. 

This is done using the table node3_ip_l3device:




    netdisco=> \d node_ip_l3device
                 Table "public.node_ip_l3device"
       Column   |            Type             |   Modifiers
    ------------+-----------------------------+---------------
     node_mac   | macaddr                     | not null
     node_ip    | inet                        | not null
     device_ip  | inet                        | not null
     time_first | timestamp without time zone | default now()
     time_last  | timestamp without time zone | default now()
    Indexes:
        "node_ip_l3device_pkey" PRIMARY KEY, btree (node_mac, node_ip, device_ip)
    
    netdisco=> select * from node_ip_l3device limit 3
    netdisco-> ;
         node_mac      |    node_ip     |  device_ip   |         time_first         |         time_last
    -------------------+----------------+--------------+----------------------------+----------------------------
     00:01:00:a1:e7:dd | 172.21.210.204 | 172.18.144.1 | 2016-11-10 10:16:35.484202 | 2016-11-10 11:26:49.803552
     00:01:00:20:b2:a1 | 172.21.210.51  | 172.18.144.1 | 2016-11-10 10:16:35.93114  | 2016-11-10 11:26:49.803552
     00:0e:00:b4:da:22 | 172.21.210.106 | 172.18.144.1 | 2016-11-10 10:16:35.924564 | 2016-11-10 11:26:49.803552
    (3 rows)


The patch includes a DBIx::Class::Schema object to create it, but it could also be created manually like this:

    CREATE TABLE node_ip_l3device
    (
      node_mac macaddr NOT NULL,
      node_ip inet NOT NULL,
      device_ip inet NOT NULL,
      time_first timestamp without time zone DEFAULT now(),
      time_last timestamp without time zone DEFAULT now(),
      CONSTRAINT node_ip_l3device_pkey PRIMARY KEY (node_mac, node_ip, device_ip)
    )
    WITH (
      OIDS=FALSE
    );



Using this table, list of stuff that was recently in the ARP tables of a given router can be found with 


    select distinct ni3.node_ip, ni3.device_ip, d.dns
    from node_ip_l3device ni3
    join device d on ni3.device_ip = d.ip 
    where d.dns ilike 'myrouter.example.org'
    and ni3.time_last > current_timestamp - '12 hours'::interval
    order by 1;


Note that there is currently no GUI support for this feature, as well as no expiry on the table.

## arpcli
This patch adds the utility `bin/netdisco-arpcli`, which can be used to manually add entries to node_ip. We've used this to process arp tables in an environment where we couldn't get management access to firewalls. Instead the operators provided regular exports as flat files.

This can be used both with or without the above node3_ip_l3device patch, in this case just omit the `-l` argument.


 
    # insert or update an arp table entry
    ~/bin/netdisco-arpcli [-DQ] -i 10.1.4.138 -m 00:18:ff:2a:0e:dd

    # using node_ip_l3device extension to record l3device
    ~/bin/netdisco-arpcli [-DQ] -i 10.1.4.138 -m 00:18:ff:2a:0e:dd -l 10.1.4.1

