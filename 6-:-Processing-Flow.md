**This is up for elaboration**

- Incoming Query is matched against whitelist-cache.
    - If cached, processing is stopped, and DNS resolution will continue unfiltered.
    - If NOT cached, query is matched against whitelists (Domain and Regex).
        - If hit, result is cached and DNS resolution will continue unfiltered.
        - If NOT hit, query is matched against blacklist-cache.
            - If cached, query is aborted and either REFUSED or REDIRECT is generated.
            - If NOT cached, query is matched against blacklists (Domain, IP and Regex).
                - If hit, result is cached and DNS resolution will abort and either REFUSED or REDIRECT is generated.
                    - **Note**: that both the QNAME and the offending DATA/ANSWER is cached in the blacklist CACHE.
            - If NOT hit, DNS resolution proceeds normally (no filtering)

