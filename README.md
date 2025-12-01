# SSH Tunnels Labs - Setup Guide

This repository contains hands-on labs demonstrating different SSH tunneling techniques. Each lab is pre-configured with Vagrant for easy setup.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

### Required Software

1. **VirtualBox** (or another Vagrant-compatible provider)
   - Download: [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)
   - Minimum version: 6.0 or later

2. **Vagrant**
   - Download: [https://www.vagrantup.com/downloads](https://www.vagrantup.com/downloads)
   - Minimum version: 2.2.0 or later
   - Verify installation: `vagrant --version`

3. **SSH Client** (pre-installed on Linux/macOS, WSL on Windows)
   - Verify: `ssh -V`

### System Requirements

- At least 4GB of RAM available
- 10GB of free disk space
- Internet connection for initial VM downloads

---

## Quick Start

Each lab is in its own directory with a Vagrantfile that automatically sets up the environment.

### Basic Vagrant Commands

```bash
# Start up all VMs for a lab
vagrant up

# SSH into a specific VM
vagrant ssh <vm-name>

# Check status of VMs
vagrant status

# Stop all VMs
vagrant halt

# Destroy all VMs (clean up)
vagrant destroy

# Restart VMs
vagrant reload
```

---

## Lab 1: Local Port Forwarding

**Location**: `local-tunnel/`

**What you'll learn**: Access a webserver through an SSH tunnel when HTTP traffic is blocked by a firewall.

### Spinning Up the Lab

```bash
cd local-tunnel
vagrant up
```

This creates:
- `client` (192.168.60.10) - Where you'll run SSH commands
- `webserver` (192.168.60.11) - Running nginx on port 80

### Accessing the VMs

```bash
# SSH into the client
vagrant ssh client

# In another terminal, SSH into the webserver
vagrant ssh webserver
```

### Running the Lab

The full lab instructions are in the companion article. Quick reference:

```bash
# From the client VM
ssh -N -L 8080:localhost:80 vagrant@webserver

# In a new terminal, test the tunnel
vagrant ssh client
curl http://localhost:8080
```

### Cleaning Up

```bash
vagrant destroy -f
```

---

## Lab 2: Remote Port Forwarding

**Location**: `remote-tunnel/`

**What you'll learn**: Expose a local service through a remote server using reverse SSH tunneling.

### Spinning Up the Lab

```bash
cd remote-tunnel
vagrant up
```

This creates:
- `james-lap` (192.168.70.10) - James's laptop with a local web app
- `aws-pub-instance` (192.168.70.20 & 192.168.80.20) - Cloud server
- `kay-pc` (192.168.80.10) - Kay's computer

### Accessing the VMs

```bash
# SSH into James's laptop
vagrant ssh james-lap

# SSH into the AWS instance
vagrant ssh aws-pub-instance

# SSH into Kay's PC
vagrant ssh kay-pc
```

### Running the Lab

```bash
# From james-lap
ssh -N -R 8080:localhost:80 vagrant@aws-pub-instance

# From kay-pc, access James's app
curl aws-pub-instance:8080
```

### Cleaning Up

```bash
vagrant destroy -f
```

---

## Lab 3: SSH Proxy Tunnel (Bastion Host)

**Location**: `proxy-lab/`

**What you'll learn**: Access internal network resources through a bastion/jump host.

### Spinning Up the Lab

```bash
cd proxy-lab
vagrant up
```

This creates:
- `client` (192.168.56.10) - Your workstation
- `bastion` (192.168.56.11 & 192.168.57.10) - Jump server
- `internal` (192.168.57.11) - Internal webserver

### Accessing the VMs

```bash
# SSH into the client
vagrant ssh client

# SSH into the bastion
vagrant ssh bastion

# SSH into the internal machine
vagrant ssh internal
```

### Running the Lab

```bash
# From client VM
ssh -N -L 8888:192.168.57.11:80 vagrant@bastion

# Test the tunnel
curl http://localhost:8888
```

### Cleaning Up

```bash
vagrant destroy -f
```

---

## Lab 4: Dynamic Port Forwarding (SOCKS Proxy)

**Location**: `local-tunnel/` (reuses Lab 1 setup)

**What you'll learn**: Create a SOCKS5 proxy to route traffic through an SSH tunnel.

### Spinning Up the Lab

```bash
cd local-tunnel
vagrant up
```

### Running the Lab

```bash
# From client VM
ssh -N -D 1080 vagrant@webserver

# Test with SOCKS proxy
curl --socks5 localhost:1080 http://www.google.com
```

---

## Troubleshooting

### Vagrant Issues

**VMs won't start**:
```bash
# Check VirtualBox is running
VBoxManage list vms

# Try destroying and recreating
vagrant destroy -f
vagrant up
```

**Network conflicts**:
```bash
# If IPs conflict with your network, edit the Vagrantfile
# Change the private_network IPs to unused ranges
```

**SSH authentication issues**:
```bash
# The default password is: vagrant
# Or use Vagrant's built-in SSH
vagrant ssh <vm-name>
```

### Lab-Specific Issues

**Can't connect between VMs**:
```bash
# Verify VMs are running
vagrant status

# Check network connectivity
vagrant ssh client
ping webserver
```

**Port already in use**:
```bash
# Kill existing SSH tunnels
pkill -f "ssh -N"

# Or find and kill specific process
lsof -ti:8080 | xargs kill
```

---

## Tips & Best Practices

1. **Always use `vagrant ssh`** initially - it handles authentication automatically
2. **Keep VMs running** while working through a lab - use `vagrant halt` only when done
3. **Snapshot before changes**: `vagrant snapshot save <name>` to save VM state
4. **Check status often**: `vagrant status` shows which VMs are running
5. **Read the article**: The full explanations and context are in `ssh tunnels.md`

---

## Additional Resources

- [Vagrant Documentation](https://www.vagrantup.com/docs)
- [OpenSSH Manual](https://www.openssh.com/manual.html)
- Original Article: [ssh tunnels.md](ssh%20tunnels.md)

## Contributing

Found an issue or want to improve the labs? Pull requests welcome!

## License

MIT License - Free to use for learning and teaching.
