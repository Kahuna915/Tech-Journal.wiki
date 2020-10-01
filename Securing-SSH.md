# Securing SSH
    > So the question is how to disable the use of root through SSH?
    > It is a simple file location that we have to edit which is: vi /etc/ssh/sshd_config
    > In this file you are going to add PermitRootLogin no
    > Now save and exit file
    > But wait there is more!
    > But you have to restart the service!
    > Using either /etc/init.d/sshd restart
    > Or systemctl restart sshd.service
