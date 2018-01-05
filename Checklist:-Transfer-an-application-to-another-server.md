### Indledende tests

* [ ] Etablering af ny server
* [ ] Etablering af demo/test på den nye server
* [ ] Etablering af production på den nye server
* [ ] Redeleger staging.hostname.domain til den nye servers IP
* [ ] Giv SSH adgang fra gammel server til ny server
* [ ] Kopier SSL certifikat til ny server

### Før flyttedag

* [ ] Opret new..hostname.domain for den nye servers IP, old.hostname.domain med den gamle servers IP.
* [ ] Opsæt den nye server, check at det hele virker med både new.hostname.domain og med www.hostname.domain, hostname.domain (opdateres i /etc/hosts)
* [ ] Rsync alle assets til den nye server
* [ ] Lav nedetids-site på den gamle server uden at lægge det online

### Flyttedag

* [ ] Skift applikationen på den gamle server til at vise nedetids-besked
* [ ] Luk alle cronjobs
* [ ] Nedlukning af applikation på gammel server
* [ ] Sluk for Delayed Job
* [ ] Dump database, kopier til ny server, og importer den
* [ ] Start production applikation på ny server
* [ ] Redelegering af domæne til ny IP adresse
* [ ] Opsæt redirect site på den gamle server, der sender trafik videre til new.hostname.domain (det fanger alle, der ikke har fået den nye IP endnu)
* [ ] Check crontabs på gammel server, og opret på ny
