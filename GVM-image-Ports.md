| Port Number | Description                                                  |
| ----------- | ------------------------------------------------------------ |
| 9392        | HTTPS GSA web interface                                      |
| 9390        | Greenbone Vulnerability Manager XML API                      |
| 5432        | Port for Postgres Database                                   |
| 22          | SSH Server for remote scanners (if enabled with the SSHD variable) |


- GVM listens on port 9390 - GVM listens to a port so that it could be connected to from outside of the container, if someone wanted to. 