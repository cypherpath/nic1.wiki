# Architecture

## High Level Overview
The overall design of nic1 is modular so each part of the solution stack can easily be modified without disrupting the rest of the project. 
![nic1overview](https://user-images.githubusercontent.com/40183435/41262397-746725e4-6d95-11e8-8fef-07a056c35e43.png)

## Data Flow Overview
nic1 can generate SDI's from compiling network data information starting with pcap files and later adding support for other formats both open and commercial. nic1's design creates a framework for generating the SDI topology described by a pcap source file and using SDI OS's API. 
![designflowchart](https://user-images.githubusercontent.com/40183435/41262561-72d77e4e-6d96-11e8-9cb3-c299165587cc.png)

## Parser
The parser is designed to allow additional protocols to be added with minimal effort. It uses pyshark for more robust parsing so it requires access to tshark at the system level. This can be install without installing all of wireshark on most distributions.
![parseroverview](https://user-images.githubusercontent.com/40183435/41262716-453d7898-6d97-11e8-922a-f0594a259094.png)

## Database
nic1 needs to make multiple passes over the parser data to intelligently generate the SDI. The data cannot be easily interpreted "on the fly". We can reduce data redundancy and operate on the database information as the parser continues to glean information from the data files.
![databasedesign](https://user-images.githubusercontent.com/40183435/41262825-f041b2a4-6d97-11e8-8678-1aea1d0f1693.png)

## Compilation Steps Overview
### Network Generation
 * Generate networks based on each IP in the database (Classful masking)
 * Determin VLAN associated with each IP
### Machine Generation
 * Distinguish between machines and routers
 * Associate IP entries with machine entries

## APII (SDI OS API CLient)
The apii retrieves the data and makes the requests to SDI OS
![apii_sdiosclient](https://user-images.githubusercontent.com/40183435/41263078-80fc3eda-6d99-11e8-992c-fa6ff4341a1f.png)



