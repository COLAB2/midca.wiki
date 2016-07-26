*Still Under Construction*
To add a new domain into MIDCA, the following steps are needed. Briefly, this process looks like the following:

1. add a new folder under MIDCA/domains/ (i.e. MIDCA/domains/my_new_domain/)
2. put an __init__.py file so it's recognized as a module (you can run 'touch __init__.py')
3. add sub folders for domain and state files (i.e. MIDCA/domains/my_new_domain/domain and MIDCA/domains/my_new_domain/state). The reason for having separate folders for these is that you may decided to have slight variations on a single domain. For example, in blocksworld we have variations that involve mortar and variations that involve fire extinquishers. You may also want to have various starting states for each domain, which will be stored in the sub folder state. 
4. ...add a util.py file that implements the following functions:
    TODO
5. Customize your script to run the domain by changing the following variables and choosing which modules you want to use



LAST STEP: 
modify MIDCA/setup.py to include the new domain folder, i.e. add the following to the list:

'MIDCA.domains.my_domain'