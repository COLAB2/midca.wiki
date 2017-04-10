To add a new domain into MIDCA, most of the domain-specific material will be located in the domains/ folder. Here you add a sub-folder with the name of your domain. Domain folders are structured as follows:

* MIDCA/
  * domains/
    * _your-new-domain_/
      * __init__.py
      * domains/
      * states/
      * plan/
      * util.py
    
_your-new-domain_/domains/ contains the .sim files that contain the logic for states (types, predicates, and operators) that MIDCA's simulator will use (see `domains/blocksworld/domains/arsonist.sim`) for an example. MIDCA only ever uses one of these .sim files, but often users want to have variations of the domain, and therefore there are multiple .sim files.

_your-new-domain_/states/ contains the starting states for MIDCA. See (`domains/blocksworld/states/defstate_fire.sim`) for an example. 

_your-new-domain_/plan/ is optional, it contains any material the planner will make use of (e.g. htn methods and operators).

_your-new-domain_/util.py is a file that contains any domain specific utility functions. For example, the blocksworld domain uses an HTN planner PyHOP (the planner can be found in `modules/planning.py`). The PyHOP Planner uses its own state representation which requires translation to and from MIDCA states (the state specified in `_your-new-domain_/domains/` .sim file). For blocksworld this translation happens in util.py, specifically the functions `pyhop_state_from_world()` and `pyhop_tasks_from_goals()`. Many other useful utility functions are located here, including how to draw an ascii representation of the world state in a terminal (optional, but useful).

Adding a new domain into MIDCA requires various domain knowledge, and this is all organized into the structure shown above. Mostly, this is to make it convenient to locate anything specific to a domain. When writing startup script of MIDCA, the domain location needs to be given (see `examples/cogsci_demo.py` for an example). 


***


This is summarized in the following steps:

1. add a new folder under MIDCA/domains/ (i.e. MIDCA/domains/my_new_domain/)

2. put an init.py file so it's recognized as a module (you can run 'touch init.py')

3. add sub folders for domain and state files (i.e. MIDCA/domains/my_new_domain/domain and MIDCA/domains/my_new_domain/state). The reason for having separate folders for these is that you may decided to have slight variations on a single domain. For example, in blocksworld we have variations that involve mortar and variations that involve fire extinquishers. You may also want to have various starting states for each domain, which will be stored in the sub folder state.

4. add a util.py file that implements necessary functions

5. Customize your script to run the domain by changing the following variables and choosing which modules you want to use

6. (IMPORTANT) modify MIDCA/setup.py to include the new domain folder

Next: [Modifying the Source Code](Modifying-the-Source-Code)

