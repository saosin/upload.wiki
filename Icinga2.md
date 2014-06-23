## Icinga 2 PNP

install pnp4nagios rrdcached

Make sure to Enable RRDCached in PNP

### Config

We will install PNP with "Bulk mode with NPCD",
Icinga2

Icinga2 has everything set up in its defaults to write perfdata compatible with PNP4Nagios. We only need to enable the perfdata writer

`# icinga2-enable-feature perfdata`

npcd

We need to point to the directory where Icinga2 stores the perfdata files.

`# vim /etc/pnp4nagios/npcd.cfg`


<pre>
#perfdata_spool_dir = /var/spool/pnp4nagios/npcd/
perfdata_spool_dir = /var/spool/icinga2/perfdata
</pre>

 

We can now enable and start the npcd daemon.
`
<pre>
# vim /etc/default/npcd
Run="yes"

# /etc/init.d/npcd start

Apache Config

# vim /etc/apache2/conf.d/pnp4nagios.conf

        AuthName "Icinga Access"
        AuthType Basic
        AuthUserFile /etc/icinga2/classicui/htpasswd.users

# /etc/init.d/apache2 reload 
</pre>
`
[icinga2pnp4nagios](https://wiki.icinga.org/display/howtos/Setting+up+PNP+with+Icinga2+on+Debian)