# Roadmap
There are more features that need to be implemented to more accurately compile infrastructure data formats to an operational SDI. Here are the features we are working towards in priority from high to low. 


## Identify OSs
nic1 currently does not identify between windows, linux, bsd, etc. There are often clues in the network infrastructure data formats that could be used to determin OS's. Some proprietary formats may already support this level of information but we must assume passive data formats like libpacap where we have to analyze the data to better identify the OS.

## Insert Disk Images
Once we can determine the operating system we need to be able to inject the OS disk image into an SDI. This requires the associated OS disk images be available in SDI OS storage and a way to map to them. This will require designing a mapping approach that is flexible.

## Machine/Router Resolution
There is currently issues with certain types of pcap traffic being confused as a machine vs a router. 

## Interpret Traits/Services
We should have an idea of the types of services and traits that exist from the infrastructure data formats and overlay those within the SDI. Once we parse the traits and services required we can overlay them into the SDI by using an orchestration tool like Ansible.

## Additional Data Formats
Support nmap mappings, tenable networks, redseal, and more. If you have a specific format your interested in please open an issue so we can discuss.

## Live Compilation
nic1 should be able to continually read a data infrastructure format and create new resources inside the SDI as it seams them.

## Optimize
Rework algorithms were there are bottlenecks and remove technical debt.