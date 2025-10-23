This guide will help you get up and running with our real-time network monitoring and firewall application.

## 🚀 Quick Installation

### Step 1: Install Npcap (Required)
**Semaphore requires Npcap for network packet capture:**
1. Download Npcap from [https://npcap.com/#download](https://npcap.com/#download)
2. Run the Npcap installer as Administrator
3. **Important**: Select "Install Npcap in WinPcap API-compatible mode"
4. Reboot your PC after installation

### Step 2: Download Semaphore
1. Go to the [Releases page](https://github.com/MarceloAlejandroJorquera/Semaphore/releases)
2. Download the latest `.exe` installer (e.g., `SemaphoreInstaller.exe`)
3. Run the installer as Administrator

### Step 3: Run the Application
1. Launch Semaphore from your Start Menu or Desktop shortcut
2. Grant UAC & firewall permissions when prompted
3. The application will start minimized to system tray - click the icon to open

## 🔧 Initial Setup

### Network Interface
- Semaphore automatically detects, listens and logs on your active network interfaces
- It uses a dual Npcap and WFP approach for the best IP packet detection

### Understanding the Interface

#### Main Tabs:
- **Outbound**: Connections your PC makes to other IPs
- **Inbound**: IPs connecting to your PC  
- **Through**: Traffic passing through your network interface
- **Blacklist**: Manage blocked IP ranges

#### Color Coding:
- 🟢 **Green**: Non-blocked IPs
- 🔴 **Red**: Blocked IPs
- 🟡 **Yellow**: Hovered/selected cells

## 🛡️ Your First Block

### Block a Single IP:
1. Navigate to any monitoring tab (Outbound/Inbound/Through)
2. Double-click any green IP cell
3. The cell turns red - IP is now blocked!
4. Check the Blacklist tab to see your new rule

### Block an IP Range:
1. Go to the **Blacklist** tab
2. Click **"Add Range"**
3. Enter range in format: `192.168.1.1-192.168.1.255`
4. Click **"Add"** - rules are applied immediately

## ⚙️ Essential Configuration

### Name Assignment:
- Single left-click any IP → "Assign Name"
- Enter custom name (e.g., "Google DNS" for 8.8.8.8)
- Names persist across sessions

### System Tray Controls:
- **Show/Hide**: Click tray icon
- **Quick Block**: Right-click → "Block IP"
- **Exit**: Right-click → "Quit"

## 📊 Monitoring Basics

### Real-time Data:
- Tables show last 10,000 connections
- Scroll to top to load pending rows
- Tab badges indicate new connection counts

### Reading Connection Data:
- **#**: Descending row number for the IP packets logged
- **D&T**: Date & Time in dd/MM/yy format
- **Origin**: Where connection comes from
- **Port**: Port from the Source IP
- **Destination**: Where connection goes to
- **Port**: Port from the Destination IP
- **Protocol**: TCP/UDP/ICMP/ARP...
- **Name**: This column is placed differently per table (set name for IP occurrences by single mouse click)
- **First IP Range**: Starting IP range to block
- **Final IP Range**: Last IP range to block

## 🚨 Common Tasks

### Import Blocklists:
1. Blacklist tab → "Add Range"
2. Paste lists in supported formats:

|  Format Type  |                    Example                    |          Description         |
|---------------|-----------------------------------------------|------------------------------|
| Single IP     | `192.168.1.1`                                 | Block individual IP address  |
| CIDR Notation | `10.0.0.0/24`                                 | Block entire subnet range    |
| IP Range      | `192.168.1.1-192.168.1.255`                   | Block custom IP range        |
| Named Range   | `Malicious Server\|192.168.2.1-192.168.2.255` | Assign name to blocked range |

3. Click "Add" - duplicates are automatically handled

### Remove Blocking:
- **Single IP**: Double-click red cell
- **Range**: Blacklist tab → Select range → "Remove Range"
- **Everything**: Blacklist tab → "Purge All"

## 🔍 Troubleshooting

### Common Issues:

**"No network data showing"**
- Ensure Npcap is installed & Windows Firewall service is running

**"Blocking not working"**
- Rules may take several seconds (minutes for larger lists) to apply
- Check Windows Defender Firewall with ASdvanced Security for Semaphore rules
- Verify no conflicting third-party software is running

**"Application won't start"**
- Install Visual C++ Redistributable if needed
- Make sure the program is unblocked by the Explorer
- Try running as Administrator

## 📚 Next Steps

- Explore [Advanced Features](Advanced-Features) for CIDR management and bulk operations
- Check [Troubleshooting Guide](Troubleshooting) for detailed solutions  
- Visit [FAQ](FAQ) for common questions

## 💡 Pro Tip
Start by monitoring for a day before blocking anything. This helps you understand your normal network patterns and avoid blocking legitimate services.

---

**Need Help?** Check our [FAQ](FAQ) or create an [Issue](https://github.com/MarceloAlejandroJorquera/Semaphore/issues) here on GitHub!