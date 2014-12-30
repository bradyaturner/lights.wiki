### Implemented Commands
```
hue discover     // Discover Hue bridges on network
hue discover -s  // Save the first discovered bridge to config file
hue discover --save

hue config -l    // List configuration settings
hue config --list
hue config --user username   // Set username
hue config -u username
hue config --ip ip     // Set bridge IP
hue config -i ip
hue config -f     // Don't ask user to overwrite existing config file
hue config --force

hue register     // Register username with hub

hue list     // List Hue bulbs in system
hue list lights   // List hue bulbs in system
hue list groups   // List groups in system
hue list sensors  // List sensors in system

hue on|off --lights 1,2,3,4   // Turn selected lights on/off
hue on|off -l all     // Turn all lights on/off

hue set --lights all --on     // Set lights to on
hue set --lights 1,2,3,4 --off     // Set lights to off
hue set -l all --hue 65000 --sat 255  // Set hue and saturation
hue set -l all -h 65000 -s 0
hue set --brightness 255     // Set brightness
hue set -b 0
hue set --ct 500     // Set color temperature
hue set -c 153
hue set --effect colorloop|none     // Set effect to 'colorloop' or 'none'
hue set --on --duration 10 // Apply transition duration (in seconds) to set operation
hue set -h 65000 -d 5
hue set --alert none|select|lselect  // Set alert
hue set -a select -l all
hue set --xy 0.225,0.655    // Set xy
hue set -z 0.225,0.655 -l all

lights create group --lights 1,2,3,4
lights delete group <group id>

lights delete user <user id>
```