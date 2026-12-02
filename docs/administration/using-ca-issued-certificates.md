---
title: Using CA-issued certificates
description: "Setup CA-issued certificates for the Deploy - ImpEx2 connection."
tags:
  - Procedural
  - System Administrator
  - Installation
---

# Summary

The ImpEx2 REST server (SMAOpConImpEx2API) can now serve HTTPS with a customer-supplied, CA-issued certificate. Before, it could only use the self-signed certificate that jetty-bootstrap generates, with the hard-coded keystore password jettybootstrap.

Existing installs are unchanged. With no keystore path configured, the server behaves exactly as before.

When implementing CA-issued certificates, a CA-issued certificate must be issued for each ImpEx2 Rest API server and the associated client certificate configured
for the ImpEx2 server in the Deploy Server configuration.

## Changes

- Config keys 
  There are new optional settings, readable from config.ini and from Docker environment variables:
  - web.ssl.keystore.path
  - web.ssl.keystore.password
  - web.ssl.keystore.type, PKCS12 (the default) or JKS
  - web.ssl.keystore.alias
  - web.ssl.key.password
- Keystore loader 
  The new SslKeyStoreLoader checks the file, password, alias and key entry. It rejects an expired or not-yet-valid leaf certificate. It warns when fewer than 30 days remain. It keeps the full certificate chain.
- Server wiring
  Main.initServer copies the private key and full chain into an in-memory PKCS12 keystore and passes it to jetty-bootstrap through setSslKeyStore(KeyStore). The PEM route is avoided because it drops intermediate certificates.
- Failure handling
  If a path is set but the keystore can't be used, the server logs one clear error and exits with code 1, using the new SslConfigurationException. It never falls back to the self-signed certificate, and passwords are never logged.
- Validation
  Cross-field checks apply only when SSL is on and a path is set, so an unused bad key can't block a self-signed start.
- Logging and docs
  The alias, subject, issuer, SANs, expiry and chain are logged at INFO. A WARN is logged if the chain holds only the leaf. The new keys are documented in config.ini-dist.
- Password encryption
  --sslCredentials -keystorePassword <pwd> [-keyPassword <pwd>] writes the encrypted passwords to config.ini and exits.

## Implementation Approach

1. Install the 27.0.0 Deploy client that supports CA-issued certicates making no configuration changes.
2. Test connections to existing ImpEx2 Rest API servers.
3. Upgrade ImpEx2 software version on the development server to an ImpEx2 version that supports CA-issued certificates 
   making no configuration changes.
4. Test connections to the updated ImpEx2 Rest API server.
5. Install CA-issued certificate into ImpEx2 Rest API server environment completing the configuration changes.
6. Restart ImpEx2 Rest API Server.
7. Reconfigure the Deploy Server configuration for the development server implementing the client certificate.
8. Test connections to the development server.
9. Complete the migrate of the other OpCon systems.    

## ImpEx2 REST server

Install the CA-issued certificate on the same server as the ImpEx2 Rest API Server.

To implement CA-issued certificate connections, complete the ImpEx2 Rest API configuration changes.

  There are new optional settings, readable from config.ini and from Docker environment variables:
  - web.ssl.keystore.path
  - web.ssl.keystore.password
  - web.ssl.keystore.type, PKCS12 (the default) or JKS
  - web.ssl.keystore.alias
  - web.ssl.key.password

  Keystore Password encryption.
  SMAOpConImpEx2API.exe --sslCredentials -keystorePassword <pwd> [-keyPassword <pwd>] writes the encrypted passwords to config.ini and exits.

## Deploy

Deploy currently trusts every ImpEx API certificate and skips the hostname check. This feature adds a per-server certificate 
validation setting so an ImpEx API certificate issued by a CA can be properly validated. The default is still "Trust all", 
so existing and new servers behave as before until someone changes the setting.

Trust modes

TRUST_ALL (default)  Current behaviour: accept any certificate, no hostname check.
SYSTEM               JVM default trust store (cacerts or javax.net.ssl.trustStore*).                          
WINDOWS              Windows certificate store (Windows-ROOT), for domain and enterprise CAs.                 
CUSTOM               CA or trust store file: .pem/.crt/.cer (one or more certificates) or .jks/.p12/.pfx (with password)

If a server has no mode set, the JVM property deploy.tls.trustMode is used, then TRUST_ALL. A site can switch every server 
to WINDOWS or SYSTEM without editing each one. A bad configuration (unknown mode, missing file, wrong password) fails with 
a clear message. It never falls back to trust-all silently.

To implement CA-issued certificate connections, complete the Deploy server configuration changes for each
server defined in the Deploy configuration.

![Deploy Server Certificate Configuration](../../static/img/defining-server-certificates.png)

On the Server Management View

1. Select the server to change from the drop-down list.
2. Ensure that **Using TLS** is enabled.
3. Select the Certicate type from the **Certificate validation** drop-down list 
   - Trust all certificates (default) 
   - Java trust store
   - Windows certificate store
   - Custom CA file
4. If **Custom CA file** selected, use the **CA / trust store file** browse button to select the associated certificate file.
5. If the **Certificate validation** is **Custom CA File** and the file is a Java keystore (.jks, .p12 or .pfx) enter the **trust store password**.
6. Select **Very host name** to ensure that the certificates identity matches the host name in the url.
