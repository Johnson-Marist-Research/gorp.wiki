# GORP Strategy

## Overview

> Add a brief summary of what is GORP and how we hope it will be useful to solving the problem from our problem statement.

Goal-Oriented Action Planning (GOAP) is a technique utilized in game programming. GOAP features a set of pre-defined actions, but the sequence of actions is not preestablished and is instead determined by a planner algorithm. This allows for emergent behavior as the program assembles a sequence of actions that the developer did not directly implement. As such, this project aims to utilize GOAP in a cybersecurity defense program in order to deduce if the emergent actions are able to more effectively defend the device than predetermined actions.

## Design Summary

### Goals

> What are the "goals" for the GORP agent?

The goal of GORP is to...
- Successfully protect a device from cybersecurity threats
- Inform users when a threat is present
- Perform defensive cybersecurity actions to mitigate the risk of a cyber attack on the device

### Actions

> What are the "actions" for the GORP agent?

The GORP agent will be able to...
- Scan, and potentially close, various ports
- Check ARP table for odd entries
- Monitor for unusual traffic
- Check permissions of files and notify the user if a file has an unusual or altered permission
- Check for outdated packets
- Check for gaps in its own logs
- Check for hidden files and directories
- Enter a "safe mode" where it parrots website names back to the user to determine if the DNS address was correctly translated

### Sensors

> What are the "sensors" or mechanisms through which the agent obtains information about what is happening?
GORP will obtain information via...
- Repeated scans of the system
- Analysis of logs
  - Will look for gaps or an unusual amount of activity
- Pings from other parts of the system to indicate when certain actions are being performed, such as DNS

### Subsystems

What are the "subsystems" or mechanisms through which the agent can effect changes on the system?
