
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

