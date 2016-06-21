### chicken_run.py

This script runs a simple version of MIDCA in blocksworld in which fires do not start, all goals are input by the user, and state changes are only caused by MIDCA actions and user intervention through a text interface.

In this example the state consists of a left side of the road and right side of the road. Possible goal predicates are `onleft` and `onright`, possible goal args are `clucky` and `ladycluck`. To insert a goal, continue until the Interpret phase where the user will be prompted for a goal. For example, you can add `onleft(clucky)` to specify that `clucky` should be on the left side of the road.

To see the current state, run the command: `show`

###