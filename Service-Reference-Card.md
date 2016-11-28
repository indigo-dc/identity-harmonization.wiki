#### Table of contents
* [Functional Description](#funcdesc)
* [Daemons Running](#daemons)
* [Init scripts and options](#scripts)
* [Configuration files location with example or template](#conffiles)
* [Logfile locations and other useful audit information](#logfiles)
* [Open ports](#ports)
* [Where is service state held (and can it be rebuilt)](#state)
* [Security information](#security)
* [Utility scripts](#utility)
* [Location of reference documentation for users and administrators](#docs)


<a name="funcdesc">
## Functional description

The INDIGO-DataCloud Identity Harmonization Service uses external account linkage information (such as provided by IAM) to enact global linkage information at a local computer centre. Account linking is used if one user had multiple accounts (say mutliptle SAML accounts and a google one) and would like to link them. Sites that grant access for each of the users accounts, would normally map each account to a separate Unix UID and a set of GIDs. IdH uses linkage information which contains one primary and a set of multiple secondary accounts. It uses LDAP to modify the UIDs of all secondary account to be set to the primary one and changes group membership, so that all (primary and secondary) accounts are member of the superset of all groups the user is member of. This allows a user user to log in with his google account and access data which is accessible via groups his SAML account is a member of.

A typical scenario would be a user copying data in via ssh and then using it from the grid via gridftp and his X.509 certificate.

IdH was implemented as a RESTful web service. It also allows unlinking of accounts.

IdH is composed of one main component:
* the IdH core server, which handles the REST calls

<a name="daemons">
## Daemons running

The following daemons need to be running:

* identity-harmonization
* redis-server (in case of redis DB is running directly on the IdH server)

<a name="scripts">
## Init scripts and options

For the _identity-harmonization_ service

```bash
service identity-harmonization start
service identity-harmonization status
service identity-harmonization stop
```

<a name="conffiles">
## Configuration files location with example or template

The configuration files are located in
* /var/lib/identity-harmonization/config

<a name="logfiles">
## Logfile locations and other useful audit information

The log files can be found under (default)
* /var/log/syslog

or as configured

<a name="ports">
## Open ports

The following ports need to be open depending on the services running:

* identity-harmonization: one for the REST API, typically 80 or 443 (9443 default)

<a name="state">
## Where is service state held (and can it be rebuilt)

The IdH server state is kept in the redis database. Location and access information for the database can be found in the configuration files.

<a name="security">
## Security information

### Access control Mechanism description (authentication & authorization)

The IdH server supports two authentication & authorization mechanisms, HTTP Basic authentication and OpenID Connect. HTTP Basic authentication is typically used by the administrator, OpenID Connect for user access. The OIDC provider can be configured and defaults to the INDIGO IAM service. For more documentation see the INDIGO IAM user guide.

### Network Usage

Two services are running that need (local) network access on this node
* the redis server. The server binds to the 6379/tcp port (localhost, default)
* the IdH server which binds to one tcp port (usually something like 80/tcp, 443/tcp)

### Firewall configuration

See [Open ports](#ports).

### Security recommendations

None.

###  Security incompatibilities

None.

### Other security relevant comments

None.

<a name="utility">
## Utility

None.

<a name="docs">
## Location of reference documentation for users and administrators

* [IdH documentation](https://indigo-dc.gitbooks.io/identity-harmonization/content/)
