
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

