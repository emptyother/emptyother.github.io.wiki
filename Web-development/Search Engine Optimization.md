# SEO (Search Engine Optimization)

## Block search engines from reading page

En måte å hindre indeksering på testmaskinene er å legge til headeren X-Robots-Tag = "noindex, nofollow". For Linux Apache så kan en gjøre følgende:

1. Apache må ha header modulen installert. Installer ved å skrive "a2enmod headers" også "service apache2 restart".
2. Åpne config-filen for siden (vanligvis /etc/apache2/sites-available/<site-name>) og legg inn følgende setning under

	<Directory /var/www/[siteroot]>:
		Header append X-Robots-Tag "noindex, nofollow"

For Windows IIS så kan en gjøre følgende:

Under IIS Manager finn "HTTP Response Headers" (enten i server-rooten eller under en av sitene) og legg til headeren "X-Robots-Tag" med verdien "noindex, nofollow".
