# Add vese.com websites to /etc/hosts file

As read from virtual machine README.txt, there are three websites needed which have no public certificate.

In order to access these websites from local machines, adding the three websites and their matching IP directions is needed.

As the DNS website names are provided, searching the matching IP direction is requiered. To do this, the following commands have been executed in the virtual machine:

```bash
nslookup vese.com
nslookup contact.vese.com
nslookup internal.vese.com
```
These commands have revealed the three websites have the same IP direction, 127.0.0.53, which is a loopback address. Thereby, for accessing from local machines, the IP direction needed is the one from the virtual machine, this is 18.132.250.80.

As a result, /etc/hosts file looks like this:

18.132.250.80    vese.com
18.132.250.80    contact.vese.com
18.132.250.80    internal.vese.com

It is remarkable that as /etc/hosts file is an important system file, it access is protected, so as only root user (used by administrators) can write it. To execute the writing command as root, the underneath command is used:

```bash
sudo nano /etc/hosts
```

Finally, the last step is restarting network connections of the local machine. This is required so as the network daemon to read the new content of /etc/hosts file. As the machines used run Kali Linux (based on Debian distribution), this is has been done using systemd commands, using:

```bash
nano systemctl restart networking.service
```
