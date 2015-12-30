
## Call nameservice
```bash
java -cp CaDSRMIProvider.jar:leJOS_EV3_0.9.0-beta/lib/ev3/ev3classes.jar org.cads.ev3.rmi.CaDSNameServer -h localhost -ID console-I -S true
```
## Call provider

java -cp CaDSRMIProvider.jar:leJOS_EV3_9.0-beta/lib/ev3/ev3classes.jar org.cads.ev3.rmi.CaDSRMIProvider -h localhost -ID console-I -S true

## Call consumer

java -cp CaDSRMIProvider.jar:leJOS_EV3_0.9.0-beta/lib/ev3/ev3classes.jar org.cads.ev3.rmi.CaDSRMIConsumer -h localhost -ID console-I -S true