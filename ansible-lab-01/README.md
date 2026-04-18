# ansible-lab-01: Basic apache web server 

# Start the playbook
```bash
ansible-playbook apache.yml
```
# stop the webserver

```bash
ansible-playbook teardown.yml
```

# To open a background ternimal open to access the website from outside 

```bash
ssh -f -N -L 8080:192.168.122.107:80 sd@172.16.101.146
```

