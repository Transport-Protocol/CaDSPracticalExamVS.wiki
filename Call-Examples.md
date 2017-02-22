This examples represent the complete solution for the exam 1 and 2.
If you look for implementation hints look on the JUNIT tests.

+ On PI or your own system works only if the folders are organized as described in [[Setup Environment on PI]].

## Call nameservice
On PI or your own system
```bash
java -cp lib/CaDSBase.jar:../../3rd/leJOS/lib/ev3/ev3classes.jar org.cads.ev3.rmi.nameServer.CaDSNameServer
```
## Call provider
On PI or your own system
```bash
java -cp lib/CaDSRMIProvider.jar:../../3rd/leJOS/lib/ev3/ev3classes.jar org.cads.ev3.rmi.CaDSRMIProvider -h localhost -p 8888 -ID console-I -S true
```
On Mindstorm in /home/lejos/programs     
```bash
jrun -cp CaDSBase.jar org.cads.ev3.rmi.provider.CaDSRMIProvider -h <NameServer-IP> -p 8888 -ID mind-I
```
## Call consumer SWING
On PI or your own system
```bash
java -cp lib/CaDSBase.jar:../../3rd/leJOS/lib/ev3/ev3classes.jar org.cads.ev3.rmi.consumer.CaDSRMIConsumer -h <NameServer-IP> -p 8888 -ID console-I -Gr 1000
```
