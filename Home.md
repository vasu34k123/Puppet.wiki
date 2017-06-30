sudo netstat -ltnp <br>
sudo service apache2 stop <br>
sudo puppet cert list -all <br>
 puppet cert sign agent1 <br>
puppet cert sign --all <br>
https://docs.puppet.com/puppet/latest/configuration.html#dnsaltnames <br>
sudo service puppet stop
sudo puppet agent --server puppetmaster.localdomain --waitforcert 20 --test 
rm -rf /var/lib/puppet/ssl/*
sudo puppet agent --test
 Remove all traces of the client on the server
sudo puppet node clean puppetclient.localdomain
puppet agent --test----for testing and generating certificates<br>
<br><br>
Issue: Exiting; no certificate found and waitforcert is disabled<br>
Solution) on master do following task.<br>
          puppet cert sign agent1
<br>

Invalid command 'SSLEngine', perhaps misspelled or defined by a module not in                                                           [FAILED]
Resolution) Add yum install mod_ssl
Or add yum install mod24_ssl
<br>
