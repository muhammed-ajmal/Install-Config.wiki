Scenario: - 

AVD is Running and listening at 127.0.0.1:5555 & 0.0.0.0:5555 but not in the device IP.
192.168.1.5 
>myhome wifi network assigned this IP for my machine.

>I need this ip for my development env running in vscode remote-container.

![](https://github.com/Ajuajmal/Install-Config/raw/master/Screenshot%20from%202021-06-28%2004-47-59.png)

Solution:-

Install SSH server

`sudo apt install openssh-server`

`ssh -g -L 8012:localhost:5555 -f -N ajmalaju@192.168.1.5` > 8012 can be any available  random port

`adb connect 192.168.1.5:8012`

> done

![](https://github.com/Ajuajmal/Install-Config/raw/master/Screenshot%20from%202021-06-28%2004-54-16.png)


> in my container now 

![](https://github.com/Ajuajmal/Install-Config/raw/master/Screenshot%20from%202021-06-28%2005-01-15.png)
> https://unix.stackexchange.com/questions/10428/simple-way-to-create-a-tunnel-from-one-local-port-to-another

