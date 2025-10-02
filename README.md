# Multi-Subnet Networking Lab

This project is designed to create and manage a networking lab environment that connects three different types of subnets:

*   **VirtualBox:** For virtual machines.
*   **Docker:** For containerized applications.
*   **GNS3:** For network emulation.

The goal is to experiment with different networking concepts, from basic connectivity to advanced routing protocols.

## Project Structure

The project is organized into the following directories, representing different phases of the lab setup:

*   `1-initial-subnets/`: This directory contains the initial configurations for each of the three subnets, operating independently.
    *   `docker/`: Holds Docker-related configurations (e.g., `docker-compose.yml`).
    *   `gns3/`: For GNS3 project files and configurations.
    *   `virtualbox/`: Contains VirtualBox configurations (e.g., `Vagrantfile`).

*   `2-localhost-connectivity/`: This directory is for scripts and documentation related to connecting the three subnets together through the host machine. This is the bridge that makes communication between the different environments possible.

*   `3-advanced-routing/`: This directory is for more complex networking experiments.
    *   `bgp/`: Configurations for Border Gateway Protocol (BGP) routing.
    *   `ospf/`: Configurations for Open Shortest Path First (OSPF) routing.

This phased approach allows for a clear and organized way to build and manage the lab.
