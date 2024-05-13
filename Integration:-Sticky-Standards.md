## Description
The Sticky Standards project allows you to enable and manage applying standards in a "sticky" manner. This means that, once you select a standard to be sticky, it is applied whenever a new component is added to the diagram. 

## Instructions
1. Determine standards to include (optional)
1. Run script to enable sticky standards against a tenant
    1. This can include all standards or the subset from step 1
    1. Enablement creates a project custom field (UDT) for each standard
    1. Finally, a library containing custom-created rules is uploaded to the instance
1. In a project, which standards are to be sticky are selected in the architecture questionnaire

### Running the scripts
There are three scripts included in this project:
1. enable_sticky_standards.py -- primary script for enabling sticky standards
1. output__standards.py -- script for making 
1. delete_udts.py

They all share dependencies and are similar in how they are called, though each script
has its own parameters and actions. You can see the available options by calling help
on the scripts:  

    `python3 output_standards.py --help`  
    `python3 delete_udts.py --help`  
    `python3 enable_sticky_standards.py --help`

### Determine standards
By default, all standards contained in a tenant will be included in the enablement. There can be 60 
or more standards in a tenant, potentially making sticky standard selection difficult. If you
know that certain standard aren't used in your tenant, or simply want to make a subset of standards
available to be marked as sticky, then perform the following steps:

* Output the standards to a file
`python3 output-standards.py`


Enabling sticky standards is done on a per-tenant basis. 