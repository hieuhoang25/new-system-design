![alt text](image-214.png)
# DNS Records explained 
1. A record - use when you want a domain to a specific IPv4 address. 
2. AAAA record - use when you want a domain to point to an IPv6 address.
3. CNAME record - use when you want one domain to alias another(for example www -> root domain)
4. MX record - use when you want to receive email for a domain.
5. TXT record - use when you need to prove ownership or configure email security(SPF, DKIM, DMARC)
6. NS record - use when you want to delegate DNS control to specific name servers.
7. PTR record - use when you need reverse DNS, commonly for email deliverability.
8. SOA record - use when defining the authoritative metadata for a DNS zone.