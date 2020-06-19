This project uses the ssh protocol to communicate the Raspberry Pis and the Central computer.
Additionally, we use sshpass to be able to log in using password.

However, note that before being able to use sshpass you need to log in at least once using ssh from the central computer into each pi.

You can log in like

```
ssh pi@18.21.134.171
```
Where `pi` is the username of your Pi and `18.21.134.171` is the IP address of your Pi within the local network. 