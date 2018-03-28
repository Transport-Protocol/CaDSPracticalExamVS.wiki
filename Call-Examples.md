This examples represent the complete solution for the exam 1 and 2.
If you look for implementation hints look on the JUNIT tests. (Please keep in mind that your path for the call is in the /src/git/CaDSPracticalExamVS folder)

+ On PI or your own system works only if the folders are organized as described in [[Setup Environment on PI]].

## Call nameservice
On PI or your own system
```bash
java -cp lib/CaDSBase.jar:../../3rd/leJOS/lib/ev3/ev3classes.jar org.cads.ev3.rmi.nameServer.CaDSNameServer
```

## Call proxy server on pi to connect robot with your PC
On PI or your own system
```bash
java -cp lib/CaDSBase.jar:../../3rd/leJOS/lib/ev3/ev3classes.jar org.cads.ev3.rmi.proxy.CaDSProxyServer -p 15000
```

## Call provider
On your system
```bash
java -cp lib/CaDSBase.jar org.cads.ev3.rmi.provider.CaDSRMIProvider -h <NameServer-IP> -S true -p 8888 -ID mind-I
```
On Mindstorm in /home/lejos/programs     
```bash
jrun -cp CaDSBase.jar org.cads.ev3.rmi.provider.CaDSRMIProvider -h <NameServer-IP> -p 8888 -ID mind-I
```
On Mindstorm in /home/lejos/programs with proxy
```bash
jrun -cp CaDSBase.jar org.cads.ev3.rmi.provider.CaDSRMIProvider -h <NameServer-IP> -p 8888 -ID mind-I -PrIP <Proxy-IP> -PrP 15000
```
## Call consumer SWING
On PI or your own system
```bash
java -cp lib/CaDSBase.jar:../../3rd/leJOS/lib/ev3/ev3classes.jar org.cads.ev3.rmi.consumer.CaDSRMIConsumer -h <NameServer-IP> -p 8888 -ID console-I -Gr 1000
```
