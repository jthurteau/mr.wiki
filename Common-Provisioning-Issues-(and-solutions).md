## Host Specific Quirks

1. Occasionally, the terminal may get stuck during long package updates, 
   - hitting tab in this case seems to help push things along. This isn't specific to Mr, it's more of a Vagrant/Guest/Host issue

## Guest Specific Quirks

1. If an initial `vagrant up` fails and guest_throttle is set, it is common for Mr to get confused thinking there is a VirtualBox throttling group setup for the guest VM that doesn't exist. Removing the vbox_throttle entry from `vuppet/local-dev.instance.yaml` should resolve the issue. Otherwise it is not normally recommended to edit that file directly.
2. (RHEL, and any SELinux enabled guest) For now, any time you use "up" or "reload" the --provision-with flag, you should include the "chill" provisioner under RHEL. 
    - this is configured as an "always" provisioner, but if you specify provisioners manually it won't be included automatically and it is recommended after every startup.
    - e.g. `vagrant provision --provision-with puppet` is OK without chill
    - e.g. `vagrant up --provision-with puppet,chill` (leaving off the chill means Mrs isn't managing SELinux)
3. In many Vagrant setups, permissions modes on the host shared folders matter, ownership can't be changed from the guest end (Vagrant limitation)
    - the actual behavior depends on the host, guest, and method of mounting
    - this means puppet can't manage file permissions in /vagrant and other host->guest shares
    - the main work around (when these are files you may need to edit from the host) is using the Vagrant synced_folder owner|group|mount_options 
    - the alternative is using puppet to copy files out of the synched folder (e.g. /vagrant) to the internal guest-only filesystem, but that makes them less accessible (e.g. OK for cache/logs/non-repo files, bad for repo managed code)
    - it is generally recommended to use something like /var/www/application/vendor-for/[x] as the composer vendor-dir for /var/www/application/[x] rather than including it in the project root since many composer scripts attempt to detect the OS to determine symlink support, but will get a misleading answer running in a Linux guest when the host doesn't support symlinks (e.g. a Windows host)

### PuppetForge repo failures

Sometimes mis-informative errors come from trying to add puppet modules via puppetforge. This has been noted for specific (old) versions of modules so it might just be that the version you are trying to get has been removed and going to the next compatible version will fix the issue.

Also, if you change the version for a puppet module and one is already installed, Puppet will be cranky. Uninstall modules with `vagrant provision --provision-with puppet-reset` and then `vagrant provision --provision-with puppet-prep` to re-install.

In the case of modules included via dependency causing version mismatches, you may need to use `vagrant provision --provision-with puppet-hard-reset`, which will clear out all puppet modules. Mr doesn't manage and isn't aware of Puppet modules installed as dependencies.
