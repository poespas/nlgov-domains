# nlgov-domains

A curated collection of Dutch (NL) government domains and subdomains. This repository gathers public domains related to Dutch ministries and government organisations and is intended as a source-of-truth for services that need to recognize official NL government email addresses, hostnames, or website domains.

Source
------

The primary source for the domain list is the Dutch government domain directory for ministries:

https://organisaties.overheid.nl/domeinen/Ministeries/

The raw domain list used by this repository is stored in the file named `domains` at the repository root.

Processing / Analysis
---------------------

Automated analyzation tools have been run against the overheid source and the collected domains. These tools extract and expand hostnames and subdomains programmatically, so the `domains` file includes both the base domains published by the overheid and additional subdomains discovered by automated processing.

Notes about discovered subdomains:

- Discovered subdomains are derived from automated scans and parsing of public information. They may not be explicitly listed on the overheid page but were identified by tooling.
- Use caution: programmatically discovered subdomains can change over time. Verify any domain before using it for critical enforcement or trust decisions.

Accuracy and risk (caveats)
--------------------------

This dataset may contain errors, duplicates, or stale entries. The programmatically discovered subdomains in particular may be incomplete or incorrect. Using this data is your own risk and choice — verify any domain before relying on it for security decisions, access controls, or automated enforcement.

Contact
-------

For questions, corrections or requests, contact: contact@poespas.me

Acknowledgements
-----------------

The domain list is derived from publicly available information published by the Dutch government at the URL above.
