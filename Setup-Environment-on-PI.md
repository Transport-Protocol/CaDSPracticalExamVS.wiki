## Directory Tree after Setup
```
VS
└── src
    ├── 3rd
    │   └── leJOS (http://sourceforge.net/projects/ev3.lejos.p/files/)
    │       ├── bin
    │       ├── docs
    │       │   └── …
    │       └── lib
    │           └── …
    └── git
        └── CaDSPracticalExamVS (git clone https://github.com/Transport-Protocol/CaDSPracticalExamVS)
            ├── lib
            └── src
                └── …
```

## Setup on Development System 
```bash
mkdir -p VS/src/3rd
cd VS/src/3rd
```

Download leJOS EV3 (For the initial Setup, 0.9.1 beta was used):   
Link: http://sourceforge.net/projects/ev3.lejos.p/files/   
Extract leJOS_EV3_X.X.X-YYYY.tar.gz as **leJOS**  (Important: Change the name to leJOS)


Clone repository:
```bash
cd ..
mkdir git
cd git
git clone https://github.com/Transport-Protocol/CaDSPracticalExamVS  
cd CaDSPracticalExamVS/   
```

## Start Simulation Env. 

[[Call Examples]]

## Initial Setup transfer on Raspberry and PI
Note: Use the information got on EMIL for login.  

If there is no route to Internet use scp -R to transfer the VS folder to the pi home folder.  
`scp -r VS pi@172.16.1.{n}:`

Login to pi.   
`ssh -XY pi@172.16.1.{n}`

Copy lib to lego brick   
`scp VS/src/git/CaDSPracticalExamVS/lib/CaDSRMIProvider.jar root@10.0.1.1:../lejos/programs/`


Run name service on pi.

##
```bash
mkdir -p 3rd
cp 3rd
```

[[Call Examples]]