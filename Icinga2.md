Gitlinks:

* https://github.com/NETWAYS/lconf-web
* https://github.com/NETWAYS/lconf
* https://github.com/NETWAYS/lconf-icinga-module
* https://github.com/NETWAYS/ingraph
* https://github.com/Icinga/icingaweb2
* https://github.com/Icinga/icinga2
* https://github.com/Icinga/icinga-web
* https://github.com/Icinga/icinga-reports
* https://github.com/Icinga/icinga2-migration

HowTos

* http://mbrownnyc.wordpress.com/technology-solutions/reliability-monitoring-solution/implement-icinga-on-centos6-with-selinux/

# Icinga 2
<pre>
/etc/icinga2 	Contains Icinga 2 configuration files.
/etc/init.d/icinga2 	The Icinga 2 init script.
/usr/bin/icinga2-* 	Migration and certificate build scripts.
/usr/sbin/icinga2* 	The Icinga 2 binary and feature enable/disable scripts.
/usr/share/doc/icinga2 	Documentation files that come with Icinga 2.
/usr/share/icinga2/include 	The Icinga Template Library and plugin command configuration.
/var/run/icinga2 	PID file.
/var/run/icinga2/cmd 	Command pipe and Livestatus socket.
/var/cache/icinga2 	status.dat/objects.cache.
/var/spool/icinga2 	Used for performance data spool files.
/var/lib/icinga2 	Icinga 2 state file, cluster feature replay log and configuration files.
/var/log/icinga2 	Log file location and compat/ directory for the CompatLogger feature.
</pre>


## Installation Icinga 2

Configuring DB IDO MySQL

Setting up the MySQL database

First of all you have to install the icinga2-ido-mysql package using your distribution's package manager. Once you have done that you can proceed with setting up a MySQL database for Icinga 2:
`
<pre>
# mysql -u root -p

mysql>  CREATE DATABASE icinga;

mysql>  GRANT SELECT, INSERT, UPDATE, DELETE, DROP, CREATE VIEW, INDEX, EXECUTE ON icinga.* TO 'icinga'@'localhost' IDENTIFIED BY 'icinga';

mysql> quit
</pre>
`
After creating the database you can import the Icinga 2 IDO schema using the following command:

`# mysql -u root -p icinga < /usr/share/doc/icinga2-ido-mysql-*/schema/mysql.sql`

The schema file location differs by the distribution used:
* RHEL 	/usr/share/doc/icinga2-ido-mysql-*/schema (* means package version).
* SUSE 	/usr/share/doc/packages/icinga2-ido-mysql/schema
* Debian/Ubuntu 	/usr/share/icinga2-ido-mysql/schema

Upgrading the MySQL database

Check the schema/upgrade directory for an incremental schema upgrade file. If there isn't an upgrade file available there's nothing to do.

Apply all database schema upgrade files incrementially.

`# mysql -u root -p icinga < /usr/share/doc/icinga2-ido-mysql-*/schema/upgrade/<version>.sql`

The Icinga 2 DB IDO module will check for the required database schema version on startup and generate an error message if not satisfied.

Installing the IDO MySQL module

The package provides a new configuration file that is installed in /etc/icinga2/features-available/ido-mysql.conf. You will need to update the database credentials in this file.

You can enable the ido-mysql feature configuration file using icinga2-enable-feature:

`# icinga2-enable-feature ido-mysql`

Module 'ido-mysql' was enabled.

Make sure to restart Icinga 2 for these changes to take effect.

After enabling the ido-mysql feature you have to restart Icinga 2:

`# /etc/init.d/icinga2 restart`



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