# Add vese.com websites to /etc/hosts file

As read from virtual machine README.txt, there are three websites needed which have no public certificate.

In order to access these websites from our local machines, adding the three websites and their matching IP directions is needed.

As the DNS website names are provided, searching the matching IP direction is requiered. To do this, we have executed the next command in the virtual machine:

```bash
nslookup vese.com
nslookup contact.vese.com
nslookup internal.vese.com
```