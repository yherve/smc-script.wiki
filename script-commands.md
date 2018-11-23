
So far we have seen how to describe resource elements and resource
relationship using hnames.

Now we need to see how to manipulate these resource elements, that is:
create them, update them and delete them.

### script keywords

- resource: create a resource (single_fw, policy...)
- delete: delete a resource
- update: update a resource
- command: send a command to a resource

### example

- create a zone, a network and a router
- delete the network we've just created
- update the router to change its ip address
- finally push the new configuration to a firewall using upload

```HCL
    resource {
        interface_zone MGMT {}
    }

    resource {
        network mgtnw1 {ipv4_network = 192.168.100.0/24}
    }
    resource {
        router mgtnw1_router {address = 192.168.100.1}
    }

    delete "#network/mgtnw1";

    update "#router/mgtnw1_router" {
        set {
            address=192.168.100.254
        }
    }

    command "upload" {
         target="#single_fw/${fwname}"
         params.filter "${policy}";
     }
```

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


### simplified notation

As you can see, the hnames can become quite long, so there are a few
trick that help improving readability.

You don't have to use these tricks if you are not comfortable with
them.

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
parameter or parameter with no value.

The difference is that attributes above such as 'gateway' and
'network' have the '=' sign.

for example:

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

The resource update is done via the 'update' keyword. Updating a
resource consists of

- changing attributes values
- adding or removing nested elements

#### change the value of attributes

This is the simple case, where you need to update attributes at the
top-level element (not in nested elements)

The example below changes the config of a firewall so that config
files are encrypted.

    update "#single_fw/fw1" {
        set {
            is_config_encrypted=true
        }
    }

#### addding elements

This is pretty much the same to add elements at the top-level of a resource

The example belows add a tunnel interface

    update "#single_fw/${fwname}" {
        set {
            tunnel_interface "Tunnel Interface 1000" {
                interface_id = 1000
            }
        }
    }

#### updating nested elements

To update nested elements, you need an expression to identify the
element to update. We use xpath, but you don't need to master xpath:
the examples below are generally sufficient:

    update HNAME {
        set XPATH_EXPR {
            name1=value1
            name2=value2
            ...
        }
    }

Example:

change the ip address of the second interface

    update "#single_fw/fw1" {
        set "//single_node_interface[@nicid='2']" {
            address=10.2.0.1
            network_value=10.2.0.0/16
        }
    }

The xpath expression "//single_node_interface[@nicid='2']" means we
want to change the nested element 'single_node_interface' that has an
attribute nicid with value 2. This is pretty much all you need to know.


#### deleting nested elements

You also need an xpath expression

    update HNAME {
        del XPATH_EXPR;
    }

Example:

delete the second interface

    update "#single_fw/myfw1" {
        del "//physical_interface[@interface_id='2']";
    }


#### adding nested elements

Same mechanism: specify the parent element using an xpath expression


example 1: add a dynamic interface: no need of an xpath expression to
add at the top-level

    update "#single_fw/${fwname}" {
        add {
            physical_interface "Interface 3" {
                interface_id=3
                single_node_interface {
                    dynamic_index = 3
                    nicid=3; nodeid=1;
                }
            }
        }
    }


example 2: add DNS servers to a single_fw. xpath expression identifies
the parent node.

    update "#single_fw/myfw1" {
        add "//domain_server_addresses" {
            domain_server_address { value=1.1.0.0 rank=3.0 }
            domain_server_address { value=9.9.9.9 rank=1.0 }
        }
    }

