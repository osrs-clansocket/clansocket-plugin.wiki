# Local development

> For developers running the plugin against a local `clansocket-app` server instead of `wss://ws.clansocket.com/data`. Covers the TLS cert handshake that bites every new local-dev setup.

## The error

Pointing the plugin's WebSocket URL at a local dev server (`wss://localhost:<port>/data`) fails the TLS handshake:

```
PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
```

The dev server (`clansocket-app/main/server/src/certs.ts`) writes a self-signed cert to `clansocket-app/main/server/certs/cert.pem`. Java rejects it because its `lib/security/cacerts` trust store has no matching root.

`cacerts` is **per-JVM, not per-machine**. Importing the cert into your system `JAVA_HOME` does nothing if the plugin process runs on a different JVM — and with IntelliJ that's the default.

## Find the JVM that actually runs the plugin

Launch the plugin run config, then resolve the JVM behind its PID.

```
jps -lvm
```

Look for `com.clansocket.ClanSocketPluginTest` and note its PID. Then resolve its executable path:

- **Windows:** `wmic process where processid=<PID> get executablepath`
- **Linux/macOS:** `readlink /proc/<PID>/exe`

The output is the exact `java.exe` (or `java`) path the plugin runs on. IntelliJ commonly returns something under `~/.jdks/temurin-<version>/bin/java.exe` — an auto-downloaded project-pinned JDK that bypasses `JAVA_HOME`, `PATH`, and `where java`. That's the JVM whose `cacerts` you need to write to.

## Import the cert

Use the `keytool` that ships next to that resolved `java`:

```
<jvm-path>/bin/keytool -importcert -trustcacerts -noprompt -cacerts -storepass changeit \
  -alias clansocket-localhost \
  -file path/to/clansocket-app/main/server/certs/cert.pem
```

Restart the plugin run config. `SSLContext` reads `cacerts` once at initialization, so any process started before the import keeps the old trust set.

## Verify

Match the two SHA-256 fingerprints:

```
<jvm-path>/bin/keytool -list -v -cacerts -storepass changeit -alias clansocket-localhost
openssl x509 -in path/to/clansocket-app/main/server/certs/cert.pem -noout -fingerprint -sha256
```

Identical fingerprints prove you imported into a `cacerts` the running JVM actually reads. A mismatch means you imported into the wrong cacerts — almost always because `keytool` resolved through `PATH` to your system JDK instead of the project-pinned one. Re-run with the full `<jvm-path>/bin/keytool` prefix.

## After a server cert regen

`certsValid()` in `certs.ts` rewrites `cert.pem` whenever the file is missing, has broken PEM headers, or has expired. Every regen produces a new fingerprint and invalidates the prior import. Delete the stale alias, then re-import:

```
<jvm-path>/bin/keytool -delete -cacerts -storepass changeit -alias clansocket-localhost
<jvm-path>/bin/keytool -importcert -trustcacerts -noprompt -cacerts -storepass changeit \
  -alias clansocket-localhost \
  -file path/to/clansocket-app/main/server/certs/cert.pem
```

## Skip TLS in dev instead

If the cert dance is more friction than help, set `BEHIND_PROXY=1` in `clansocket-app/.env` and change the plugin's WebSocket URL to `ws://localhost:<port>/data`. The dev server then binds plain HTTP (the `https.createServer` branch in `clansocket-app/main/server/src/index.ts` is skipped), removing cert handling entirely. This mirrors how the production droplet runs behind nginx.
