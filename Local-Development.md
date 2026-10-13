# Local development

For developers who run the plugin against a relay on their own machine instead of `wss://ws.clansocket.com/data`.

## Point the plugin at your relay

In the plugin's settings, open **Network customization** and set **WebSocket URL**:

- `ws://localhost:<port>/data` for a relay serving plain HTTP on your machine;
- `wss://<host>:<port>/data` for a relay behind TLS.

An address without a scheme gets `wss://`. A blank value uses `wss://ws.clansocket.com/data`.

## A self-signed certificate

A `wss://` address with a self-signed certificate fails the TLS handshake:

```text
PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
```

Java trusts the certificates in the `lib/security/cacerts` store of the JVM that runs the plugin. Each JVM has its own store, and IntelliJ often runs the plugin on a project-pinned JDK rather than the one on `JAVA_HOME`.

### Find the JVM that runs the plugin

Start the plugin's run configuration, then list the Java processes:

```text
jps -lvm
```

Note the PID of `com.clansocket.ClanSocketPluginTest` and resolve its executable:

- Windows: `wmic process where processid=<PID> get executablepath`
- Linux and macOS: `readlink /proc/<PID>/exe`

### Import the certificate

Use the `keytool` beside that `java`:

```text
<jvm-path>/bin/keytool -importcert -trustcacerts -noprompt -cacerts -storepass changeit \
  -alias clansocket-localhost \
  -file path/to/cert.pem
```

Restart the run configuration. Java reads the store once at start.

### Check the import

The two SHA-256 fingerprints match when the import reached the right store:

```text
<jvm-path>/bin/keytool -list -v -cacerts -storepass changeit -alias clansocket-localhost
openssl x509 -in path/to/cert.pem -noout -fingerprint -sha256
```

A new certificate has a new fingerprint. Delete the old alias with `keytool -delete -cacerts -storepass changeit -alias clansocket-localhost` and import again.
