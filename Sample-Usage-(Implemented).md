### Implemented Commands
```
lights discover     // Discover Hue bridges on network
lights discover -s  // Save the first discovered bridge to config file
lights discover --save

lights config -l    // List configuration settings
lights config --list
lights config --user username   // Set username
lights config -u username
lights config --ip ip     // Set bridge IP
lights config -i ip
lights config -f     // Don't ask user to overwrite existing config file
lights config --force

lights register     // Register username with hub

lights list     // List Hue bulbs in system

lights on|off --lights 1,2,3,4   // Turn selected lights on/off
lights on|off -l all     // Turn all lights on/off

lights set --lights all --on     // Set lights to on
lights set --lights 1,2,3,4 --off     // Set lights to off
```
