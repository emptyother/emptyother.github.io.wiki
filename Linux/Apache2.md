# Apache2

## Create sites

All available sites are defined in configuration files at '/etc/apache2/sites-available/'.



## Enable or disable site

All enabled sites have a junction link in the directory '/etc/apache2/sites-enabled/ pointing to the folder which was defined in the configuration file in 'sites-available'.

To enable a site:

	a2ensite [sitename]

To disable a site:

	a2dissite [sitename]


## Adding listening ports

Add "Listen 8080" to /etc/apache2/ports.conf