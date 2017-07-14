#### Follow these steps to convert a server from the original Jenkins-based deployment to a git-based deployment workflow. 

Notes:
* The steps assume the source repository is checked out to /home/pzurek/carli-select.  If not, you can easily modify the path in the symbolic links below, but be aware that changes will also need to be made to the _convert-prod-to-test.sh_ script.

* Notice that the trailing 's' from browserClient in the second step is intentionally omitted.  In earlier versions Pixo used a slightly different name.  In the link we set up, browserClients should be pluralized. 

* The name of the _jenkins-workspace_ directory needs to be changed.  It was a relic that was inadvertently left in place when Pixo helped set up git deployment.  See [issue 22](https://github.com/CARLI/select/issues/22).

```bash
cd /var/www/carli-select/jenkins-workspace
rm -rf browserClient # Observe the lack of a trailing 's'.  Remove the browserClient dir...
ln -s /home/pzurek/carli-select/browserClient/build browserClients # ...and recreate as a symlink.
cd middleware
rm *  # Remove the existing symlinks and recreate them below
ln -s /home/pzurek/carli-select/CARLI CARLI
ln -s /home/pzurek/carli-select/config config
ln -s /home/pzurek/carli-select/middleware middleware
ln -s /home/pzurek/carli-select/schemas schemas
```

The previous steps can be completed in advance without interruption to the running system.

These final steps will relink the application's root from its previous location to the new location.  Don't forget to restart Select.

```bash
cd ../..
rm latest
ln -s jenkins-workspace latest
carlictl restart # restart Select
```


