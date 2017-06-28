sudo netstat -ltnp <br>
sudo service apache2 stop <br>
sudo puppet cert list -all <br>
 puppet cert sign agent1 <br>
puppet cert sign --all <br>
https://docs.puppet.com/puppet/latest/configuration.html#dnsaltnames <br>

rm -rf /var/lib/puppet/ssl/*
puppet agent --test----for testing and generating certificates