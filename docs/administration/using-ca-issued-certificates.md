---
title: Using CA-issued certificates
description: "Set up CA-issued certificates for the Deploy - ImpEx2 connection so the connection is validated instead of trusting every certificate."
tags:
  - Procedural
  - System Administrator
  - Installation
---

# Using CA-issued certificates

## Summary

The ImpEx2 REST server (`SMAOpConImpEx2API`) can now serve HTTPS with a customer-supplied, CA-issued certificate. Before, it could use only the self-signed certificate that `jetty-bootstrap` generates, with the hard-coded keystore password `jettybootstrap`.

Existing installations are unchanged. With no keystore path configured, the server behaves exactly as before.

When you implement CA-issued certificates, a CA-issued certificate must be issued for each ImpEx2 REST API server. You must also configure the associated client certificate for the ImpEx2 server in the Deploy Server configuration.

## Changes

- Configuration settings: The ImpEx2 REST server has new optional settings. See [ImpEx2 REST server](#impex2-rest-server).
- Keystore checks: The server checks the file, password, alias, and key entry. It rejects an expired or not-yet-valid leaf certificate. It warns when fewer than 30 days remain. It keeps the full certificate chain.
- Certificate chain: The server uses the private key and the full certificate chain, including intermediate certificates.
- Failure handling: If a keystore path is set but the keystore can't be used, the server logs one clear error and exits with code 1. It never falls back to the self-signed certificate, and passwords are never logged.
- Validation: Cross-field checks apply only when SSL is enabled and a keystore path is set, so an unused bad key can't block a self-signed start.
- Logging and documentation: The alias, subject, issuer, SANs, expiry, and chain are logged at INFO. A WARN is logged if the chain holds only the leaf certificate. The new settings are documented in `config.ini-dist`.
- Password encryption: The `--sslCredentials` option encrypts the keystore passwords. See [ImpEx2 REST server](#impex2-rest-server).

## Implementation approach

To migrate to CA-issued certificates, complete the following steps:

1. Install the 27.0.0 Deploy software that supports CA-issued certificates. This step makes no configuration changes.
2. Test connections to the existing ImpEx2 REST API servers.
3. Upgrade the ImpEx2 software on the development server to a version that supports CA-issued certificates. This step makes no configuration changes.
4. Test connections to the updated ImpEx2 REST API server.
5. Install the CA-issued certificate in the ImpEx2 REST API server environment and complete the configuration changes.
6. Restart the ImpEx2 REST API server.
7. Reconfigure the Deploy Server configuration for the development server to implement the client certificate.
8. Test connections to the development server.
9. Migrate the other OpCon systems.

## ImpEx2 REST server

Install the CA-issued certificate on the same server as the ImpEx2 REST API server.

To implement CA-issued certificate connections, complete the ImpEx2 REST API configuration changes.

The following optional settings are readable from `config.ini` and from Docker environment variables:

- `web.ssl.keystore.path`
- `web.ssl.keystore.password`
- `web.ssl.keystore.type`, `PKCS12` (the default) or `JKS`
- `web.ssl.keystore.alias`
- `web.ssl.key.password`

### Keystore password encryption

The following command writes the encrypted passwords to `config.ini` and exits:

```
SMAOpConImpEx2API.exe --sslCredentials -keystorePassword `<pwd>` [-keyPassword `<pwd>`]
```

## Deploy

Deploy currently trusts every ImpEx2 REST API certificate and skips the hostname check. This feature adds a per-server certificate validation setting so Deploy can validate an ImpEx2 REST API certificate issued by a CA. The default is still "Trust all," so existing and new servers behave as before until you change the setting.

### Trust modes

| Mode | Description |
|---|---|
| `TRUST_ALL` (default) | Accepts any certificate, with no hostname check. This is the current behavior. |
| `SYSTEM` | Uses the JVM default trust store (`cacerts` or `javax.net.ssl.trustStore*`). |
| `WINDOWS` | Uses the Windows certificate store (`Windows-ROOT`), for domain and enterprise CAs. |
| `CUSTOM` | Uses a CA or trust store file: `.pem`, `.crt`, or `.cer` (one or more certificates), or `.jks`, `.p12`, or `.pfx` (with password). |

If a server has no mode set, Deploy uses the JVM property `deploy.tls.trustMode`, then `TRUST_ALL`. A site can switch every server to `WINDOWS` or `SYSTEM` without editing each one. A bad configuration (unknown mode, missing file, or wrong password) fails with a clear message. It never falls back to trust-all silently.

### Configure certificate validation for a server

To implement CA-issued certificate connections, complete the Deploy server configuration changes for each server defined in the Deploy configuration.

![Deploy Server Certificate Configuration](../../static/img/defining-server-certificates.png)

To configure certificate validation for a server, complete the following steps:

1. On the Server Management view, select the server to change from the list.
2. Verify that the **Using TLS** option is selected.
3. From the **Certificate validation** list, select one of the following certificate types:
   - **Trust all certificates** (default)
   - **Java trust store**
   - **Windows certificate store**
   - **Custom CA file**
4. If you selected **Custom CA file**, select the browse button for the **CA / trust store file** field and select the associated certificate file.
5. If you selected **Custom CA file** and the file is a Java keystore (`.jks`, `.p12`, or `.pfx`), enter the password in the **Trust store password** field.
6. Select the **Verify host name** option to ensure that the certificate identity matches the host name in the URL.
