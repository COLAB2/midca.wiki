_Please note these instructions will likely become outdated when issue [#3](../issues/3) is addressed._

When adding a domain into MIDCA, we need to make changes in multiple places. Briefly, we need to change MIDCA's simulator (under the worldsim/ folder), we need to change the methods and operators that the planner will use (under modules/_plan/ folder), and we also need to change the translation function which converts MIDCA states to planner usable states (this is found in modules/planning.py)

1. Changing MIDCA's simulator

  * _worldsim/domains/_ contains the logic for MIDCA states (types, predicates, and operators) that MIDCA's simulator will use (see worldsim/domains/blocksworld.sim) for an example

  * _worldsim/states/_ contain the starting states for MIDCA.

  * In the MIDCA startup script, you specify both the domain and state files that MIDCA will use (see examples/cogsci_demo.py and look for where _domainFile_ and _stateFile_ are used). If you are adding new domain and state files, you need to change these values in your MIDCA startup script.

2. Changing the planner operators and methods (the following assumes you are using PyHOP)

  * The planning methods and operators used by PyHOP are located under modules/_plan/ and generally you have a file for the methods and a separate file for the operatrs (i.e. methods_mortar.py and operators_mortar.py)


    

.... more coming later :)





