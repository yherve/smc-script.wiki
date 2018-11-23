
So far we have seen how to describe resource elements and resource
relationship using hnames.

Now we need to see how to manipulate these resource elements, that is:
create them, update them and delete them.


### resource creation

The resource creation is done via the 'resource' keyword.

The syntax is the following:

    resource HNAME {
        ELEMENT
    }

Example:

create an ipv6 host:

    resource "#host" {
        host "myhost1" {
            ipv6_address = fd12::11
        }
    }

create an ntp server

    resource "#ntp" {
        ntp_server "fr_ntp" {
            ntp_host_name     = "fr.pool.ntp.org"
            address           = 151.80.124.104
            ntp_auth_key_type = none
        }
    }

create an access rule in a policy

    resource "#fw_policy/mypolicy/fw_ipv6_access_rules/myrule1/add_before" {
        fw_ipv6_access_rule "iamfirst" {
            destinations.dst "#network/lan8int";
            sources.src "#host/myhost1";
            services.service "#tcp_service/SSH";
            action.action = discard
            options.log_level = stored
        }
    }


### simplified notations

As you can see, the hnames can become quite long, so there are a few
trick that help improving readability. You don't have to use these
tricks if you are not comfortable with them.

#### First trick: the hname can be split in two parts

For example, in the previous example, you could emphasize the action

    "#single_fw/fw1/add_route"

can be expressed as:

    - first part: "#single_fw/fw1"
    - second part: "add_route"

Or you can emphasize the fact that the element

    - first part: "#fw_policy/mypolicy"
    - second part: "fw_ipv6_access_rules/myrule1/add_before"


    resource HNAME_SECOND_PART {
        target=HNAME_FIRST_PART
        ELEMENT
    }

So the previous example could be written

    resource "fw_ipv6_access_rules/myrule1/add_before" {
        target="#fw_policy/mypolicy"
        fw_ipv6_access_rule "iamfirst" {
            destinations.dst "#network/lan8int";
            sources.src "#host/myhost1";
            services.service "#tcp_service/SSH";
            action.action = discard
            options.log_level = stored
        }
    }


#### Second trick: the hname can be omitted

when it is the same as the resource element.

Example:

    resource "#host" {
        host "myhost1" {
            ipv6_address = fd12::11
        }
    }

could be written

    resource {
        host "myhost1" { ipv6_address = fd12::11 }
    }



#### Third trick: the '#' can be omitted

ONLY in the context of a resource command or a 'target'
attribute. Else it is mandatory.

    resource "#ntp" {
    }

can be written

    resource ntp {
    }


### resource deletion

The resource deletion is done via the 'delete' keyword.

    delete HNAME;

Example:

    delete "#single_fw/myfw1";


### operations on resources

Operations are performed using the 'command' keyword.

A command can have:
- parameters (that are passed to the smc_api as url query parameters)
- data (that is passed to the smc_api as body)
- files (that is passed to the smc_api as mime multipart)

#### Example of command with parameters

    command "add_route" {
        target="single_fw/myfw1"
        params {
           gateway="192.168.100.1"
           network="10.10.0.0/24"
        }
    }

The parameters can be either represented as attributes (as above) or
as text elements, which permits to have multiple times the same
parameter or parameter with no value. for example:

    command add_route {
        target="#single_fw/myfw1"
        params.gateway "192.168.100.1";
        params.network "10.10.0.0/24";
        }
    }

#### Example of command with data

    command generate_self_signed_cert {
        target="#tls_signing_certificate_authority/mycert2"
        data.ca_signer_info {
            is_root=true
            password="abcd"
            algorithm="rsa"
            key_name="kn1"
            key_size=2048
            life_time=365
        }
    }

#### Example of command with files

    command certificate_import {
        target="#tls_signing_certificate_authority/myca"
        file "certificate" {
            filename="MyRootCA.pem"
        }
    }


### resource update

The resource update is done via the 'update' keyword.



