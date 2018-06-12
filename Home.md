# nic1

# Quick Links

* [Cypherpath corporate website](https://www.cypherpath.com)
* [Cypherpath SDI OS Download](https://my.cypherpath.com)
* [nic1 Architecture](https://github.com/cypherpath/nic1/wiki/Architecture)
* [nic1 Roadmap](https://github.com/cypherpath/nic1/wiki/Roadmap)

## What is nic1?
Cypherpath is actively developing an open source Network Infrastructure Compiler called nic1. This wiki is meant to capture and maintain the state of the project. The purpose of nic1 is to provide one command line (the one in nic1) application that can parse multiple infrastructure data file formats both commercial and open source and generate an executable software defined infrastructure in SDI OS. nic1 currently supports the pcap format but there are plans to support other formats soon.

## Motivation
Cypherpath solutions are focused on enabling users to rapidly build and operate infrastructure environments entirely in software. There are many ways to capture the state of network/IT infrastructure for analysis, forensics, and assessments. These traditional data capture formats define what an infrastructure looks like and often provide insight on how it was operating. Since Cypherpath can define the infrastructure stack in software we can compile these formats into a real operation infrastructure environment for hands on access eliminating the traditional rack, stack, install, configure, cycle. 

## Design and Architecture
nic1 started as a research project at Cypherpath. It has already gone through a couple of early revisions. We are working towards maturing the current codebase and adding additional features with a target to a 1.0 version. At the time of this writing nic1 is at version 0.5. This version is considered an end-to-end spike of the approach. nic1 is capable of parsing a pcap file and then generating an SDI from that file. This SDI file includes all the networks, routers, and machines based on the information in the pcap file, however, it does not yet include the disk images for the machines. We have plans to automate this process according to our [Roadmap](https://github.com/cypherpath/nic1/wiki/Roadmap). In the meantime, the machine images can be manually supplied by the end user to create a more accurate SDI.

To dive deeper into the internals of nic1 see the [Architecture](https://github.com/cypherpath/nic1/wiki/Architecture)

## Installation and Usage
The [README.md](https://github.com/cypherpath/nic1) in the nic1 repository has detailed installation and usage information.

## Roadmap
nic1 can currently parse a pcap file and generate an SDI inside SDI OS but it is far from complete. We have plans to more accurately generate SDI's including disk images, services, and additional file formats. To learn more about the future of nic1 see the [Roadmap](https://github.com/cypherpath/nic1/wiki/Roadmap). 

## Contributing
If you are interested in contributing to the development of nic1 please see the [CONTIBUTING.md](https://github.com/cypherpath/nic1) in the repo.
