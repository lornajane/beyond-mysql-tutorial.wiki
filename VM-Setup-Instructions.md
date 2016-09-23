Hopefully you already installed [Virtualbox](https://www.virtualbox.org/) (if not, do that quickly)

I've given you some USB sticks with a file on it.  Copy the file onto your machine.

Then, run VirtualBox and go to `File -> Import Appliance`.  Choose the file you just copied and you should get a working virtual machine.

## Port Forwards

The machine forwards some ports on your local machine to ports on the remote machine.  These are:

Host port | VM/Guest port | Info
----------|---------------|----------
2342 | 22 | SSH 
8088 | 80 | Webserver (apache)
8089 | 8000 | Fauxton's default port
5959 | 5984 | CouchDB
 
Redis and PostgreSQL are running on their default ports (6379 and 5432 respectively) but aren't set up to listen outside localhost.

##  SSH Access

To SSH in to the VM: `ssh -p 2342 ubuntu@localhost`, the password is `ubuntu`
 

