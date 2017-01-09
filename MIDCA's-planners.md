MIDCA uses three different planners:
1- Pyhop planner
2- Jshop planner
3- A* planner

#HTN Planners


## Pyhop Planner
Pyhop is a SHOP-like planner written in Python. 

## Jshop Planner 
Jshop is the Java implementation of SHOP planner. 

Domain file: operators, methods, axioms

Problem file:  initial state, initial task list (goals)

###How to add a new domain to JSHOP in MIDCA?
* write a separate domain file for the Jshop planner. Put your domain file in this folder: MIDCA/domains/jshop_domains/
* Write the function jshop_state_from_world in util.py. This function generates the problem file for JSHOP. 
* Set the domain and problem file path in MIDCA/modules/_plan/jShop/JSHOP.py.





