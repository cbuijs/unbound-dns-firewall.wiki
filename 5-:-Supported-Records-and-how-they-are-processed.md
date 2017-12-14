Queries:
* All record-types.
* Matching is done against the **NAME** field (query name).
* Returns redirected address (if used) for A, CNAME, PTR and ANY. REFUSED for any other type.
    * For CNAME and PTR records a CNAME is fabricated (dns-firewall.redirected), pointing to a fabricated A record (with redirected address).

Responses:
* Record-types: A, AAAA, CNAME, MX, NS, PTR and SRV records
* Matching is done against the **DATA** field (target name). It will take into consideration the domain-name only and skips any priority or weight values (as in MX and SRV records).
* All other record-types are ignored and not processed (e.g. normal DNS resolution process will happen).
* For now, only REFUSED is returned when matched. Redirection is in the making ...