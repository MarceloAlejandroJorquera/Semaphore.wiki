This guide will help you get up and running with this *real-time network monitoring and firewall manager* application.

## 🚀 Quick Installation

### Step 1: Install Npcap (Required)
**Semaphore requires Npcap for network packet capture:**
1. Download Npcap from their [oficial webpage](https://npcap.com/#download)
2. Run the Npcap installer as Administrator
3. **Important**: Select *Install Npcap in WinPcap API-compatible mode* checkbox
4. Reboot your PC after installation

### 🚥 Step 2: Download Semaphore 
1. Go to the [Releases page](https://github.com/MarceloAlejandroJorquera/Semaphore/releases)
2. Download the latest `.exe` installer (`SemaphoreInstaller.exe`)
3. Run the installer as Administrator if necessary

### Step 3: Run the Application
1. Choose to launch Semaphore *right after installation* or from your Start Menu/Desktop Shortcut
2. Grant UAC & firewall permissions when prompted
3. The application will start minimized to *system tray* - click the icon once to open (or right-click → `open`)

## Utilizing the Program

### 🌐 Network Interface
- Semaphore automatically detects, listens and logs on your active network interface
- It uses a dual Npcap and WFP driver approach for the best IP packet detection

### 💻 Understanding the GUI

### System Tray Controls:
- **Show/Hide**: Single left-click on the *tray icon*
- **Open**: Right-click → `Open`
- **On Top**: Right-click → `Atop`
- **Info**: Right-click → `Info`
- **Exit**: Right-click → `Exit`

#### Main Tabs:
- **Outbound**: Connections your PC makes to other IPs
- **Inbound**: IPs connecting to your PC  
- **Through**: Traffic passing through your network interface
- **Blacklist**: Manage blocked IP ranges

### 🧾 Reading Table's Data:
- **#**: Descending row number for the IP packets logged
- **D&T**: Date & Time in dd/MM/yy format
- **Origin**: Where connection *comes from*
- **Port**: Port from the Source IP
- **Destination**: Where connection *goes to*
- **Port**: Port from the Destination IP
- **Protocol**: TCP/UDP/ICMP/ARP...
- **Name**: This column is placed differently per table (set name for IP occurrences by single left-click)
- **First IP Range**: Starting IP range to block
- **Final IP Range**: Last IP range to block

#### Color Coding:
- 🟢 **Green**: Non-blocked IPs
- 🔴 **Red**: Blocked IPs
- 🟡 **Yellow**: Hovered/selected cells

## Blocking IPv4 & IPv6

### Block a Single IP from the traffic tables:
1. Navigate to any monitoring tab (Outbound/Inbound/Through)
2. Double-click any green (non-blocked) IP cell
3. The cell will now turn red - this means the IP has been blocked!
4. Check the `Blacklist` tab to see your new rule
5. Adjacent IPs blocked/unblocked will merge/split in the `Blacklist` table and Firewall rules automatically

### Block an IP Range:
1. Download or create a `.txt` file with ranges you wish to block
2. The format allowed is one range per line in a list-like fashion
3. invalid format line will be ignore and not added to GUI or Firewall rules
4. You can add subsequent lists that will merge into one Blacklist that can be managed in the program's GUI
5. Duplicates will be cleaned up, short & contained ranges will get deleted or merged, GUI & Firewall rules will be kept perfectly optimized
6. To add the lists go to > Blacklist > Add Range > Browse the file
7. The list will be loaded, it will take more or less time depending on the size
8. It also supports IPv6 in these same formats and in its full/abbreviated notations
9. Duplicates & contained ranges are automatically handled/optimized
10. The blacklist file for the program's GUI is located in the Program's dir (right-click on 'Semaphore' shortcut → `Open file location`) → double-click on `blacklist` folder → `blacklist.txt` file. The Firewall rules are set in the *Windows Defender Firewall with Advanced Security*.

### 🚨 Supported formats:
|  Format Type  |                    Example                    |          Description         |
|---------------|-----------------------------------------------|------------------------------|
| Single IP     | `192.168.1.1`                                 | Block individual IP address  |
| CIDR Notation | `10.0.0.0/24`                                 | Block entire subnet range    |
| Single IP Range      | `192.168.1.1-192.168.1.1`                   | Block custom single IP range        |
| IP Range      | `192.168.1.1-192.168.1.255`                   | Block custom IP range        |
| Named Range   | `Malicious Server\|192.168.2.1-192.168.2.255` | Assign name to blocked range |

### Remove Blocking:
- **Single IP**: Double-click a red cell in tables other than `Blacklist`
- **Range**: `Blacklist` tab → Select range → Click `Del Range` button
- **Everything**: `Blacklist` tab → Click `Purge All` button

## Essential Configuration

### Name Assignment:
- Single left-click any `Name` cell → Write name → Press `Enter` or click outside the edited cell
- The custom name should be a reference in relation to the IP (e.g., "Google DNS" for 8.8.8.8) for better identification
- Names set persist across sessions as they are saved to he program's dir
- You can also set custom names to blocked ranges in the `Blacklist tab`, these will reset to `Unnamed` if a loaded list refreshes the range with a custom name
- If you wish to clear all custom names go to Program's dir (right-click on 'Semaphore' shortcut → `Open file location`) → delete `names` folder. If you desire to clear a specific table go inside `names` folder and delete *in* OR *out* `.json` files separately

## 📊 Monitoring Basics

### Real-time Data:
- Tables show last 10,000 connections
- Logs will persists across restarts
- While on top of the tables, packets will arrive in real-time
- Scroll down to monitor without downward interruption (pending rows count will show on tab in real-time)
- Scroll to top to load al pending rows at once (999 limit to avoid choking system resources)
- If pending rows are a considerable number, wait a few seconds as they are inserted to the tables
- Past 999 pending rows will not be logged!
- If you want/need to reset the row count number ('#' column), and all logged traffic within, go to Program's dir (right-click on 'Semaphore' shortcut → `Open file location`) → delete `logs` folder. If you desire to reset a specific table go inside `logs` folder and delete *in*, *out* AND/OR *through* `.json` files separately

## 🔍 Troubleshooting

### Common Issues:

**"No network data showing"**
- Ensure Npcap is installed & the Windows Firewall service is active

**"Blocking not working"**
- Rules may take several seconds (minutes for larger lists) to apply
- Check Windows Defender Firewall with ASdvanced Security for Semaphore rules
- Verify no third-party software is causing conflicts

**"Application won't start"**
- Install Visual C++ Redist if needed
- Make sure the program is unblocked by the Explorer
- Try running as Administrator

## 📚 Next Steps

- Explore [Advanced Features](Advanced-Features) (not yet implemented) for CIDR management and bulk operations
- Check [Troubleshooting Guide](Troubleshooting) (not yet implemented) for detailed solutions  
- Visit [FAQ](FAQ) (not yet implemented) for common questions

## 💡 Pro Tip
Start monitoring and identifying only, it will help understanding your normal network patterns and avoid blocking legitimate services/sites.

---

**Need Help?** Check our [FAQ](FAQ) (not yet implemented) or create an [Issue](https://github.com/MarceloAlejandroJorquera/Semaphore/issues) here on GitHub!