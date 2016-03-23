This examples represent the complete solution for the exam 1 and 2.
If you look for implementation hints look on the JUNIT tests. 

## Call nameservice
```bash
java -cp lib/CaDSRMIProvider.jar:../../3rd/leJOS/lib/ev3/ev3classes.jar org.cads.ev3.rmi.CaDSNameServer
```
## Call provider
```bash
java -cp lib/CaDSRMIProvider.jar:../../3rd/leJOS/lib/ev3/ev3classes.jar org.cads.ev3.rmi.CaDSRMIProvider -h localhost -p 8888 -ID console-I -S true
```
On Mindstorm in /home/lejos/programs     
```bash
jrun -cp CaDSRMIProvider.jar org.cads.ev3.rmi.CaDSRMIProvider -h <PI-IP> -p 8888 -ID mind-I
```
## Call consumer FX
```bash
java -cp lib/CaDSRMIProvider.jar:../../3rd/leJOS/lib/ev3/ev3classes.jar org.cads.ev3.rmi.CaDSRMIConsumer -G f -h localhost -p 8888 -ID console-I 
```
## Call consumer SWING
```bash
java -cp lib/CaDSRMIProvider.jar:../../3rd/leJOS/lib/ev3/ev3classes.jar org.cads.ev3.rmi.CaDSRMIConsumer -h localhost -p 8888 -ID console-I 
```