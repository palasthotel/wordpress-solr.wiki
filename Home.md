# Solr indexieren

http://domain.tld/?s=irgendwas&action=update

Am besten über die Shell:

while true; do curl -L "http://domain.tld/?s=irgendwas&action=update"; done

# Solr index rebuild

http://domain.tld/?s=irgendwas&action=rebuild

# Solr index löschen

http://domain.tld/?s=irgendwas&action=delete