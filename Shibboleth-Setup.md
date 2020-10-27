# Shibboleth Setup

We are following [this](https://www.cmu.edu/computing/services/security/identity-access/authentication/how-to/provider-configure.html) guide to set up Shibboleth. 

Additional changes to be made are the following:

1. Set the content type to `application/json` in the session handler of the `shibboleth2.xml` file:

```
<Handler type="Session" Location="/Session" showAttributeValues="false" contentType="application/json"/>
```

2. Provide a custom email address for the support contact, e.g.

```
<Errors supportContact="pburckhardt@outlook.com"
```


To restart the Apache-2 Server:

```bash
service httpd restart
```

To restart `shibd`, we can do

```bash
service shibd restart
```
