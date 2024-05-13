## Description
The Sticky Standards project allows you to enable and manage applying standards in a "sticky" manner. This means that, once you select a standard to be sticky, it is applied whenever a new component is added to that project's diagram. 

## Instructions
1. Determine standards to include (optional)
1. Run script(s) to enable sticky standards against a tenant
    1. This can include all standards or the subset determined in the first step
    1. Custom fields (UDTs) are created at the project level for each standard
    1. Finally, a library containing custom-created rules is uploaded to the instance
1. Configure which standards are to be "sticky" by selecting them in a project's architecture questionnaire

### Running the scripts
There are three scripts included in this project:
1. output_standards.py: outputs all the standards in a particular instance
1. enable_sticky_standards.py: enables sticky standards in an instance
1. delete_udts.py: deletes automatically-created UDTs

They all share dependencies and are similar in how they are called, though each script
has its own parameters and actions. The requirements to run them are found in the file
_requirements.txt_. Install the requirements as follows:

    python3 -m venv .venv       # OPTIONAL: create a virtual Python environment
    source ./.venv/bin/activate # OPTIONAL: activate the Python environment
    python3 -m pip install -r requirements.txt


You can see the available options for each script by invoking help on them:  

    python3 output_standards.py --help
    python3 delete_udts.py --help
    python3 enable_sticky_standards.py --help

Two parameters are always necessary: the _key_ parameter and either the _subdomain_ or the
_domain_ parameter. The former is the API key that grants you access to the IriusRisk instance
on which you wish to enable sticky standards. The _subdomain_ parameter indicates the subdomain
of a SaaS instance of IriusRisk. So for example, if your instance's URL is `acmecorp.iriusrisk.com`,
you could use `--subdomain acmecorp` to specify it. Use the _domain_ parameter for non-SaaS instances,
for example `--domain acmecorp.example.com`.

It is also possible to store these parameters in configuration files in order to maintain the values
between calls. Read the help output of a script to learn more.

### Determine standards
By default, all standards contained in a tenant will be included in the enablement. There can be 60 
or more standards in a tenant, potentially making sticky standard selection difficult. If you
know that certain standard aren't used in your tenant, or simply want to make a subset of standards
available to be marked as sticky, then perform the following steps:

**Output the standards to a file**

    API_KEY=a123-b456-c789-d0ab # replace with actual key
    SAAS_SUBDOMAIN=acmecorp.    # replace with actual subdomain
    python3 output-standards.py --key $API_KEY --subdomain $SAAS_SUBDOMAIN --output standards.csv

This outputs all the standards from the IriusRisk instance to the file _standards.csv_ in CSV (tab
delimited) format. You then need to delete those rows (lines) containing standards that you _do not_
want to include in the sticky standards.

## WORK IN PROGRESS 