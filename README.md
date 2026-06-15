# AutoNetOps - Network Automation & Configuration Management Platform

## Overview
AutoNetOps is a Python-based network automation platform designed to automate Cisco IOS device management through SSH. The application uses Netmiko for device connectivity, YAML-based inventory management for scalable device administration, and GitHub integration for configuration version control and backup management. The system enables network administrators to view, save, backup, restore, and manage router configurations while maintaining configuration history through automated Git operations.

## Technologies
- Python
- Netmiko
- YAML
- Cisco IOS
- SSH
- Git
- GitHub
- File Management
- Network Automation

## Features
- Multi-device inventory management
- SSH-based Cisco IOS automation
- Running configuration retrieval
- Startup configuration retrieval
- Configuration backup creation
- Configuration restoration from backup files
- Configuration deployment to network devices
- Automated GitHub configuration version control
- YAML-based device inventory management
- Router selection and management through CLI menus

## Layer Overview

### Presentation Layer

Provides a command-line interface (CLI) for network administrators to interact with automation functions.

**Responsibilities**
- Device selection
- Menu navigation
- User interaction
- Automation workflow execution

### Automation Layer

Contains the core automation logic responsible for network device management and configuration operations.

**Components**
- config_mgmt.py
- device_mgmt.py
- device_config.py
- home.py

**Responsibilities**
- Configuration management
- Device management
- Backup and restore operations
- Automation workflow orchestration

### Inventory Layer

Stores network device information using YAML-based inventory files.

**Components**
- device.yaml

**Responsibilities**
- Device definitions
- IP addressing
- Authentication information
- Device grouping

### Network Layer

Handles communication with Cisco IOS devices through SSH connections established using Netmiko.

**Responsibilities**
- Secure device connectivity
- Command execution
- Configuration deployment
- Configuration retrieval

### Configuration Repository Layer

Stores startup and backup configurations while maintaining version history through GitHub integration.

**Components**
- Startup Configurations
- Backup Configurations
- Git Repository

**Responsibilities**
- Configuration storage
- Backup management
- Version control
- Change tracking

## Architecture Highlights

- Python-based network automation platform
- YAML-driven inventory management
- SSH-based Cisco IOS device administration
- Automated configuration backup and restoration
- GitHub integration for configuration version control
- Multi-router management through centralized automation
- Modular script-based architecture
- Secure device communication using Netmiko
