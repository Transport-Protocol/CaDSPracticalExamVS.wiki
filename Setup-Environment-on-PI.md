## Setup on Development System 
Create new folder _VS_.  
Enter folder _VS_.  
Create new folder _src_.  
Enter folder _src_.  
Create folder _3rd_.  
Enter folder _3rd_.  

Download leJOS EV3 (For the initial Setup, 0.9.1 beta was used):   
Link: http://sourceforge.net/projects/ev3.lejos.p/files/   
Extract leJOS_EV3_X.X.X-YYYY.tar.gz as **leJOS**  (Important: Change the name to leJOS)

Go back to folder _src_.  
Create folder _git_.  
Enter folder _git_.  
Clone repository:  
git clone https://github.com/Transport-Protocol/CaDSPracticalExamVS  
cd CaDSPracticalExamVS/   

## Start Simulation Env. 

[[Call Examples]]

## Initial Setup transfer on Raspberry and PI
Note: Use the information got on EMIL for login.  

If there is no route to Internet use scp -R to transfer the VS folder to the pi home folder.  
_scp -r VS pi@172.16.1.{n}:_   

Login to pi.   
_ssh -XY pi@172.16.1.61_   

Copy lib to lego brick   
scp VS/src/git/CaDSPracticalExamVS/lib/CaDSRMIProvider.jar root@10.0.1.1:../lejos/programs/

Run name service on pi.

##
Create folder _3rd_.  
Step into folder _3rd_.  