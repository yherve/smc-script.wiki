
## script preprocessing

The command below runs only the preprocessor (mako template) and shows
the result on the command line

    smc-script apply main.cnf -pp

## script dry-run

The command below runs shows the requests that would be sent

    smc-script apply main.cnf -p

## log files

check logs in ~/.config/smc-script/smcscript.log

## tcpflow

This command shows requests sent to the smc api and response code on
the command line and directs the full content in /tmp/flow.txt

To use this you must talk to the smc api using plain http (not https)

    sudo tcpflow -i docker0 port 8082 -c|tee /tmp/flow.txt|grep HTTP/1.1

