# Guide de configuration du serveur dns

## [Named.conf](https://github.com/hymedbsk/Projet_de_Reseau/blob/master/named.conf)
***Ce fichier est le fichier de configuration principal du serveur DNS***
```
  include "/etc/bind/named.conf.options"; 
  include "/etc/bind/named.conf.local";
  include "/etc/bind/named.conf.zones";
```

## [Named.conf.options](https://github.com/hymedbsk/Projet_de_Reseau/blob/master/named.conf.options)
***Ce fichier contient l'ensemble des options de configuration du serveur DNS.***
```
options {
	directory "/var/cache/bind";

	// If there is a firewall between you and nameservers you want
	// to talk to, you may need to fix the firewall to allow multiple
	// ports to talk.  See http://www.kb.cert.org/vuls/id/800113

	// If your ISP provided one or more IP addresses for stable 
	// nameservers, you probably want to use them as forwarders.  
	// Uncomment the following block, and insert the addresses replacing 
	// the all-0's placeholder.

	forwarders {
	 	8.8.8.8;
	 	8.8.4.4;
	};

	//========================================================================
	// If BIND logs error messages about the root key being expired,
	// you will need to update your keys.  See https://www.isc.org/bind-keys
	//========================================================================
	dnssec-validation auto;

	auth-nxdomain no;    # conform to RFC1035
	listen-on-v6 { any; };
	
};
```

## [Named.conf.default-zones](https://github.com/hymedbsk/Projet_de_Reseau/blob/master/named.conf.zones)
***Ce fichier est le fichier de configuration principal du serveur DNS.***
```
view "default" {
	// prime the server with knowledge of the root servers
	zone "." {
		type hint;
		file "/etc/bind/db.root";
	};

	// be authoritative for the localhost forward and reverse zones, and for
	// broadcast zones as per RFC 1912

	zone "localhost" {
		type master;
		file "/etc/bind/db.local";
	};

	zone "127.in-addr.arpa" {
		type master;
		file "/etc/bind/db.127";
	};

	zone "0.in-addr.arpa" {
		type master;
		file "/etc/bind/db.0";
	};

	zone "255.in-addr.arpa" {
		type master;
		file "/etc/bind/db.255";
	};
};
```


## [Named.conf.local](https://github.com/hymedbsk/Projet_de_Reseau/blob/master/named.conf.local)
***Ce fichier contient la configuration locale du serveur DNS, on y déclare les zones associées au domaine.***
```
acl ip_interne { 

	51.77.203.28; 
	51.77.203.31; 
	51.77.203.32;
	localhost;

};

view internal {
	match-clients { ip_interne; };
    recursion yes;
    allow-recursion { ip_interne; };
    zone "wt12.ephec-ti.be" {
        type master;
        file "/etc/bind/db.local.wt12.ephec-ti.be";
    };
};

view external {
    match-clients { any; };
    zone "wt12.ephec-ti.be" {
        type master;
        file "/etc/bind/db.wt12.ephec-ti.be";
    };
};
```


## [db.wt12.ephec-ti.be](https://github.com/hymedbsk/Projet_de_Reseau/blob/master/db.wt12.ephec-ti.be)
***RR pour la résolution de noms***
```

$ORIGIN wt12.ephec-ti.be.
$TTL	3600
wt12.ephec-ti.be.	IN	SOA	ns.wt12.ephec-ti.be. he201575@students.ephec.be. (

		         2019031001	; Serial
			 3600		; Refresh
			  600		; Retry
			86400		; Expire
			 600 )	; Negative Cache TTL

@	 IN	 NS 	ns
	IN 	A	 51.77.203.31
	IN      TXT     "v=spf1 include:mail.wt12.ephec-ti.be ip4:51.77.203.31 -all"
@		                       IN	     MX	 10	 mail
wt12.ephec-ti.be.      IN      NS      ns.wt12.ephec-ti.be.
ns.wt12.ephec-ti.be.   IN      A   51.77.203.31
www.wt12.ephec-ti.be.  IN      A   51.77.203.31
b2b.wt12.ephec-ti.be.  IN      A   51.77.203.31
intranet.wt12.ephec-ti.be.  IN      A   51.77.203.31
mail    	       IN      A   51.77.203.31
sip				IN	A	51.77.203.32
_sip._udp		SRV	0	0	5060	sip
_sip._tcp		SRV 0	0	5060	sip

smtp		                   IN	     CNAME	 mail
pop3		                   IN	     CNAME	 mail
imap		                   IN	     CNAME	 mail

```

