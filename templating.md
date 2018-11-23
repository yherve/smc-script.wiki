
templating uses the 'mako' template engine. Refer to https://www.makotemplates.org/

Use cases for templating:
- use variables
- write conditions
- split a large script into multiple files
- declare macros
- automate tasks

### declare variables

create a variable definition file

- The filename must be variables.cnf.

This file contains the description of the variables and a default value

eg.

    variable "extnw2router" {
        description = "router to access internet"
        default = "10.0.2.1"
    }

    variable "fw1name" {
        default = "fws11"
    }

### overriding default value

Several ways:
- implicit variable files
- variable files specified on the command-line
- environmnent variables
- variable value directly set on the command-line

#### implicit variable files

All the files matching '*.cnfvars' are read

Example variable files:

    cat myvars.cnfvars

    extnw2router=1.2.3.4
    fw1name="myfw1"

#### variable files specified on the command-line

    smc-script apply main.cnf --var-file /data/my_variables.cnf

format is the same as above

#### environmnent variables

    export CNF_VAR_fw1name=myfw1


#### variable value directly set on the command-line

    smc-script apply main.cnf -v fw1name=myfw1


### split a large script into multiple files

use the include directive:

eg

    <%include file="elements.cnf"/>
    <%include file="policies.cnf"/>
    <%include file="firewalls.cnf"/>


### dealing with api_version changes

The api_version is available in API_VERSION. It is possible to use
conditions. Note that the comparison of version is done using a string
e.g. "6.4.1"

    # This script uses >>${API_VERSION}<<

    % if API_VERSION <= "6.6":
    # this is at least 6.6

    % else:
    # this is old

    % endif

to show the result, run this script with:

    smc-script api_version.cnf -pp



