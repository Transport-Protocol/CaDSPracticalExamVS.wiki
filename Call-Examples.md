
## Call nameservice
```bash
java -cp lib/CaDSRMIProvider.jar:../../3rd//leJOS/lib/ev3/ev3classes.jar
      org.cads.ev3.rmi.CaDSNameServer -h localhost -ID console-I -S true
```
## Call provider
```bash
java -cp lib/CaDSRMIProvider.jar:../../3rd//leJOS/lib/ev3/ev3classes.jar
      org.cads.ev3.rmi.CaDSRMIProvider -h localhost -p 8888 -ID console-I -S true
```
## Call consumer
```bash
java -cp lib/CaDSRMIProvider.jar:../../3rd//leJOS/lib/ev3/ev3classes.jar 
      org.cads.ev3.rmi.CaDSRMIConsumer -h localhost -ID console-I -S true
```