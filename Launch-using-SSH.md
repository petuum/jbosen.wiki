### Python running script ###
For your conveniences, we have provided for you a generic running script `bosen_run.py` under `scripts/`.  
Usage: `python scripts/jbosen_run.py <path to host file> <app jar file path> <app main class name>`  
For additional command line argument options, please see `python scripts/jbosen_run.py -h` as well as [[this guide | jbosen_run.py command line arguments]]. To kill stray JBosen processes after running, please see [[here | Killing all JBosen related process]].

### Build and run the apps ###
Currently, there are two out of the box apps for JBosen, SSP Demo and Matrix Factorization.

#### SSP Demo ####
Run the following: 
 
1. `gradle buildSSPDemo`
2. Prepare a host file as explained in the [[requirement | Requirements]] section. You may also use the simple host file at `machinefile/sample_machinefile`, which simulates running two hosts on your local machine.
3. `python scripts/jbosen_run.py <path to host file> app/ssp_demo/build/libs/SSPDemo.jar org.petuum.app.ssp_demo.SSPDemo`

#### Matrix Factorization ####

[[This | Matrix Factorization]] contains a step by step instruction on how to run the Matrix Factorization app using SSH.


 