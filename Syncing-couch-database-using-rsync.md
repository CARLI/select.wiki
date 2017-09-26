### From the host you want to sync the database files to

Switch to the couchdb user with su.  Then run rsync using ssh as the transport.  Don't forget to substitute your username in front of the remote host you're pulling from otherwise it will default to try to log you in as the couch user. 

`rsync -e ssh -azP --delete username@sync-from-host.carli.illinois.edu:/var/lib/couchdb/ /var/lib/couchdb`

The path after the address is the path on the remote host where the database files are kept.  The final argument to rsync is the local path of the database files.