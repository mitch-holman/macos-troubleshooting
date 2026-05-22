# Terminal Troubleshooting Commands (macOS)

---

## Bluetooth & WiFi

```bash
# Restart Bluetooth daemon (fixes most BT issues)
pkill bluetoothd

# Reset Bluetooth module entirely
sudo pkill -9 bluetoothd

# Toggle Bluetooth off/on via CLI
blueutil --power 0 && sleep 2 && blueutil --power 1

# Restart WiFi interface
networksetup -setairportpower en0 off && networksetup -setairportpower en0 on

# List all WiFi networks in range
/System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport -s

# Show current WiFi SSID and signal strength
/System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport -I

# Delete a saved WiFi network
networksetup -removepreferredwirelessnetwork en0 "NetworkName"
```

---

## Network & DNS

```bash
# Flush DNS cache
sudo dscacheutil -flushcache && sudo killall -HUP mDNSResponder

# Check what's using a specific port (e.g. 8080)
lsof -i :8080

# Show all open network connections
netstat -an

# Show active connections with process names
lsof -i -P -n | grep LISTEN

# Ping with timestamp (good for testing intermittent drops)
ping -i 1 8.8.8.8

# Traceroute to diagnose routing issues
traceroute google.com

# Show your current IP addresses
ifconfig | grep "inet "

# Test DNS resolution
nslookup google.com
dig google.com

# Reset network settings (nuclear option)
sudo ifconfig en0 down && sudo ifconfig en0 up

# Check if a remote host/port is reachable
nc -zv google.com 443

# Show routing table
netstat -rn
```

---

## Processes & Performance

```bash
# Show top CPU-consuming processes (interactive)
top -o cpu

# Show all processes, sorted by CPU
ps aux | sort -rk 3 | head -20

# Show all processes sorted by memory
ps aux | sort -rk 4 | head -20

# Kill a process by name
pkill -x "App Name"

# Force kill a process by name
pkill -9 "App Name"

# Kill by PID
kill -9 <PID>

# Find PID of a process
pgrep -l "App Name"

# Real-time memory pressure
vm_stat 1

# Check system load average
uptime

# List processes using the most memory
top -o mem -n 20 -l 1 | head -30

# Kill all instances of an app (e.g. Safari)
killall Safari

# Check thermal state (throttling?)
pmset -g thermlog

# Show running launchd daemons/agents
launchctl list | grep -v "com.apple"

# Restart a stuck launchd service
launchctl kickstart -k system/com.example.service
```

---

## Disk & Files

```bash
# Check disk health
diskutil verifyDisk /

# Check and repair disk permissions
diskutil repairVolume /

# Show disk usage by directory
du -sh /* 2>/dev/null | sort -rh | head -20

# Show free disk space
df -h

# Find large files (>1GB)
find / -size +1G -type f 2>/dev/null

# Clear system caches (safe)
sudo purge

# Clear user font cache (fixes font rendering issues)
atsutil databases -remove

# Clear icon cache (fixes missing/wrong icons)
sudo find /private/var/folders -name com.apple.dock.iconcache -exec rm {} \;
killall Dock

# List what's preventing sleep (disk activity, network, etc.)
pmset -g assertions

# Check Time Machine status
tmutil status

# Find files modified in the last 24 hours
find ~ -mtime -1 -type f 2>/dev/null

# Remove quarantine flag from a downloaded app
xattr -dr com.apple.quarantine /Applications/AppName.app

# Check file system errors in console log
log show --predicate 'eventMessage contains "disk"' --last 1h
```

---

## System & Misc

```bash
# Restart Finder
killall Finder

# Restart Dock
killall Dock

# Restart WindowServer (logs you out — use as last resort)
sudo killall -HUP WindowServer

# Flush system logs
sudo log erase --all

# Show recent system errors
log show --predicate 'eventType == logEvent && messageType == fault' --last 1h

# Check macOS version
sw_vers

# Show hardware info
system_profiler SPHardwareDataType

# Check battery health
system_profiler SPPowerDataType | grep -A5 "Health"

# Show startup disk
bless --info /

# List all installed apps via Homebrew
brew list

# Repair Homebrew
brew doctor
```
