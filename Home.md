# 🖥️ OpenTTY ‐ Mobile Terminal Emulator for J2ME  

A powerful terminal emulator and shell environment for Java ME (J2ME) devices that brings Unix-like command-line functionality to mobile devices.

## 🚀 Overview

OpenTTY is a feature-rich MIDlet that provides a complete terminal experience on Java ME-enabled devices, featuring:

- **Unix-like shell** with 150+ commands
- **File system management** (RMS, device storage, virtual file systems)
- **Networking capabilities** (HTTP, sockets, port scanning)
- **Process management** and multitasking
- **Scripting support** with custom package system
- **User interface components** (forms, alerts, canvas)

## 📁 File System Structure

```
/
├── /home/     # User files (RMS storage)
├── /bin/      # Executable scripts and commands  
├── /lib/      # Shared libraries and packages
├── /tmp/      # Temporary files (in-memory)
├── /mnt/      # Device file system mounts
├── /dev/      # Virtual devices (stdin, stdout, null)
└── /res/      # Resource files
```

## 🛠️ Core Features

### 🐚 Shell & Commands
- **150+ built-in commands** including `ls`, `cd`, `cat`, `grep`, `find`, `ps`, `kill`
- **Command aliasing** and **environment variables**
- **Script execution** with support for shell scripts and Lua
- **Command history** and **tab completion**
- **Process backgrounding** with `&` operator

### 📡 Networking
- **HTTP client** (`curl`, `wget`, `ping`)
- **Socket operations** (`nc`, `bind`, `prscan`)
- **Port scanning** and **service discovery**
- **Wireless messaging** (SMS) support
- **DNS resolution** and **network diagnostics**

### 💾 File Management
- **RMS storage** integration for persistent files
- **Device file system** access via FileConnection API
- **Virtual file system** with mountable directories
- **File operations** (create, read, write, delete, copy)
- **Text editing** with built-in nano-like editor

### 🎮 User Interface
- **Multiple display modes** (terminal, forms, canvas)
- **Customizable fonts** and **themes**
- **Alert system** and **notification management**
- **Interactive forms** and **list dialogs**
- **Canvas graphics** support

### ⚙️ System Management
- **Process monitoring** and **system resources**
- **Memory management** and **garbage collection**
- **Permission management** for device APIs
- **User management** with root/normal user modes
- **Package management** and **script imports**

## 🎯 Key Commands

### 🔧 System Commands
```bash
whoami          # Show current user
sudo [command]  # Execute as root
ps              # List processes
kill [pid]      # Terminate process
top             # System monitor
gc              # Run garbage collector
```

### 📊 File Operations
```bash
ls [path]       # List directory contents
cd [dir]        # Change directory
cat [file]      # Display file content
nano [file]     # Text editor
cp [src] [dst]  # Copy files
rm [file]       # Delete files
```

### 🌐 Network Tools
```bash
ping [host]     # HTTP ping
curl [url]      # HTTP client
nc [host:port]  # Netcat-like socket client
prscan [host]   # Port scanner
ifconfig        # Network interface info
```

### 📝 Scripting & Automation
```bash
. [script]      # Execute script
function name { # Define function
  commands
}
alias cmd='command'  # Create alias
eval [expression]    # Evaluate expression
```

## 🔌 Advanced Features

### 🎵 Media Support
- **Audio playback** with volume control
- **Image display** and manipulation
- **Media format detection**

### 🔐 Security
- **User authentication** system
- **Permission-based access control**
- **Secure command execution**

### 📦 Package System
- **Custom package imports** with dependency management
- **API version checking**
- **Resource bundling** and distribution

## 🏗️ Architecture

OpenTTY uses a modular architecture with:

- **MIDlet core** for application lifecycle
- **Command processor** with plugin system
- **Virtual file system** abstraction layer
- **Network stack** with protocol handlers
- **UI framework** for device-agnostic interfaces

## 📱 Compatibility

- **Java ME** (MIDP 2.0, CLDC 1.1)
- **FileConnection API** for device storage
- **Wireless Messaging API** for SMS
- **Mobile Media API** for audio playback
- **Bluetooth API** (optional)

## 🚦 Getting Started

1. **Install** the MIDlet on your Java ME device
2. **Launch** OpenTTY from applications menu
3. **Create user account** on first launch
4. **Start exploring** with basic commands like `ls` and `help`

## 💡 Use Cases

- **Mobile system administration**
- **Network troubleshooting**
- **Script automation** on feature phones
- **Educational tool** for learning command-line
- **Development environment** for Java ME

OpenTTY brings the power of Unix terminals to mobile devices, making it possible to perform complex system operations and network tasks from the palm of your hand!
