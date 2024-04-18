# 1. What numerical system is used to identify MAC addresses?
A MAC address is in hexadecimal form, and it is a 12-digit hexadecimal. Every two digits are separated by a “:”. That is how you can tell it is a MAC address.
# 2. Can a MAC address stored in ROM be modified? Why or why not?
Yes, you can change the MAC address for your device by assigning yourself a new MAC address. Your device comes with its own MAC address that identifies the individual device, but you could make it look like the device is completely different by changing the MAC address to something else. We did this in the lab.
# 3. If a bad actor were to exploit a network by changing their MAC, what other information might reveal their identity?  
We could look through their traffic on Wireshark to see if we can find anything that gives away their real information. They changed their MAC address, but if they didn’t change anything else then there might be some piece of identifiable data within their sent packets that we could use to try and reveal their identity with. We did this when looking for the password in the lab for the stolen money on Wireshark.
