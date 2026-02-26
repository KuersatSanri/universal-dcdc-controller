# Universal Modular DC-DC Controller Platform
# Overview
This repository documents the development of a universal modular DC-DC controller architecture designed for laboratory validation of multiple power converter topologies.

The platform is intended as a structured engineering framework for
- Analog closed-loop control design
- Digital controller integration
- CCM/DCM/BCM mode detection
- Modular safety implementation
- Small-signal modeling and control validation

The project combines theoretical modeling, simulation, and hardware validation

# Motivation
Commercial controller Ics abstract internal control logic and limit architectural flexibility.

This platform was developed to:
- Understand and design control systems from first principles
- Validate multiple converter topologies using a common control backbone
- Enable rapid experimentation with analog and digital control strategies
- Separate functional modules (control, safety, power stage, load)

The long-term objective is a universal laboratory controller capable of supporting different converter topologies through modular hardware blocks.

# System Architecture

The platform consits of the following modules:
- Control Board ( analog core + digital interface)
- DCM/CCM/BCM Detection Module
- Safety Module ( OVP, UVLO, current supervision)
- Power Stage
- Digital regulator integration
- Modular replacement of functional blocks

