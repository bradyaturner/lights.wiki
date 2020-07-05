### Implemented Commands
```
lights discover     // Discover Hue bridges on network
lights discover -s  // Save the first discovered bridge to config file
lights discover --save

lights config -l    // List configuration settings
lights config --list
lights config --ip ip     // Set bridge IP
lights config -i ip
lights config -f     // Don't ask user to overwrite existing config file
lights config --force

lights register     // Register username with hub

lights list     // List Hue bulbs in system
lights list lights   // List hue bulbs in system
lights list groups   // List groups in system
lights list sensors  // List sensors in system

lights on|off --lights 1,2,3,4   // Turn selected lights on/off
lights on|off -l all     // Turn all lights on/off

lights set --lights all --on     // Set lights to on
lights set --lights 1,2,3,4 --off     // Set lights to off
lights set -l all --hue 65000 --sat 255  // Set hue and saturation
lights set -l all -h 65000 -s 0
lights set --brightness 255     // Set brightness
lights set -b 0
lights set --ct 500     // Set color temperature
lights set -c 153
lights set --effect colorloop|none     // Set effect to 'colorloop' or 'none'
lights set --on --duration 10 // Apply transition duration (in seconds) to set operation
lights set -h 65000 -d 5
lights set --alert none|select|lselect  // Set alert
lights set -a select -l all
lights set --xy 0.225,0.655    // Set xy
lights set -z 0.225,0.655 -l all

lights create group --lights 1,2,3,4
lights delete group <group id>

lights delete user <user id>
```