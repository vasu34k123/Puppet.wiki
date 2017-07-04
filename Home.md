sudo netstat -ltnp <br>
sudo service apache2 stop <br>
sudo puppet cert list -all <br>
 puppet cert sign agent1 <br>
puppet cert sign --all <br>
https://docs.puppet.com/puppet/latest/configuration.html#dnsaltnames <br>
sudo service puppet stop<br>
sudo puppet agent --server puppetmaster.localdomain --waitforcert 20 --test <br>
rm -rf /var/lib/puppet/ssl/*<br>
sudo puppet agent --test<br>
 Remove all traces of the client on the server<br>
sudo puppet node clean puppetclient.localdomain<br>
puppet agent --test----for testing and generating certificates<br><br>
<br><br>

Issue: Exiting; no certificate found and waitforcert is disabled<br>
Solution) on master do following task.<br>
          puppet cert sign agent1
<br>

Invalid command 'SSLEngine', perhaps misspelled or defined by a module not in                                                           [FAILED]
Resolution) Add yum install mod_ssl
Or add yum install mod24_ssl
<br>

master identifyied agents,but catalogs are not getting pushed or rules are not getting pushed?
Solution 1)Some nodes had a hostname in their puppet.conf that didn't match the hostname in the certificate of the server.

Also some nodes didn't use their FQDN when they contacted the server, which caused mismatches with the client certificates. We can fix that by adding the it to /etc/hosts in agents:

127.0.1.1 puppetmaster.corp.capgemini.com puppetmaster

Solution 2)Every puppet run starts from a default manifest. With puppet apply, this is either the value of the manifest setting (usually /etc/puppet/manifests/site.pp) or the value you supply on the command line. The default manifest is ignored if you use the -e flag, or pipe into apply from stdin.

With master/agent Puppet, the master uses the manifest setting from the [master] configuration block, or the setting specified in your environment if you're using directory environments. On a vanilla installation of Puppet, the master checks /etc/puppet/manifests/site.pp. Any other manifest in that directory is ignored unless explicitly imported (a deprecated feature.)



Note:
sudo service puppet restart

To find current manifest file,use below command.
sudo puppet master --configprint manifest

sudo yum erase servicename

Note:By default, Puppet clients ask for updates every 30 minutes.we can change it in /etc/puppet/puppet.conf
add runinterval=xxx in [main] section.
