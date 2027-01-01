# zcentral

Publishes artifacts to Maven Central using only the Java SE APIs — a single Java 25 file, no Maven, no Gradle, no gpg, no libraries.

The JDK covers every Central requirement except one: it has the signing primitives but not the OpenPGP packet format, so zcentral assembles the mandatory detached `.asc` signatures from RFC 4880 directly.

## Prerequisites

Java 25+. gpg is optional and only used to verify output.

## Install

```
chmod +x zcentral
cp zcentral /usr/local/bin/
```

## One-time setup

Generate a signing key and publish its public half to a keyserver Central consults:

```
zcentral -genkey -uid "Your Name <you@example.com>"
curl --data-urlencode keytext@$HOME/.zcentral/publickey.asc https://keyserver.ubuntu.com/pks/add
```

The creation timestamp is hashed into the key's fingerprint, so `~/.zcentral/signing.properties` holds the key and the timestamp together. Keep them together — regenerating the public key against a different timestamp yields a different key, and signatures made by the original no longer verify.

Generate a user token at [central.sonatype.com/account](https://central.sonatype.com/account):

```
export CENTRAL_USERNAME=... CENTRAL_PASSWORD=...
```

Credentials are read from the environment or `~/.zcentral/portal.properties`, never from a flag — a flag would leave the token in shell history and in `ps` output.

## Publish

```
zcentral -publish -pom central/pom.xml -artifact target/app.jar -sources src/main/java
```

Builds the bundle, uploads it to the Portal Publisher API, then polls until the deployment settles.

`-publish` defaults to `USER_MANAGED`: the deployment validates and then waits in the Portal for a human to release it. Nothing is permanent until that point, and a deployment that stops there can be dropped at no cost. Pass `-type AUTOMATIC` to skip the pause — a published version can never be deleted, replaced or re-uploaded.

Use `-bundle` to stop before uploading and leave the tree in `zcentral-bundle/` for inspection.

## What it produces

Maven repository layout, from coordinates read out of the POM:

```
com/example/app/1.0.0/
  app-1.0.0.jar          app-1.0.0.pom
  app-1.0.0-sources.jar  app-1.0.0-javadoc.jar
```

Each of the four carries `.asc`, `.md5` and `.sha1`. The sources and javadoc jars are generated from `-sources`; javadoc runs in-process through `ToolProvider`, and a javadoc error fails the run because Central requires that jar.

## Version resolution

The published version is taken from the jar's `Implementation-Version` manifest attribute, falling back to the POM's `<version>`. `-release` overrides both. The POM written into the bundle is stamped to match, so the manifest and the coordinates cannot disagree.

Reading a `version.txt` instead would be wrong for [zb](https://github.com/AdamBien/zb) projects: zb bumps that file *after* stamping the jar, so at release time it already holds the next version.

## Options

| Option | Purpose |
|---|---|
| `-genkey` | Generate a signing key (one time) |
| `-sign` | Write a detached signature for a file |
| `-selftest` | Verify the OpenPGP primitives against known vectors |
| `-bundle` | Build the bundle without uploading |
| `-publish` | Build the bundle and upload it |
| `-pom` | Path to the publication pom.xml |
| `-artifact` | Path to the jar to publish |
| `-sources` | Source directory for the sources and javadoc jars |
| `-release` | Version to publish |
| `-type` | `USER_MANAGED` (default) or `AUTOMATIC` |
| `-key` | Key file (default `~/.zcentral/signing.properties`) |
| `-uid` | User ID for `-genkey` |

## Verification

```
zcentral -selftest
```

asserts the byte-level primitives — MPI encoding, CRC-24, packet and subpacket length framing, armor, fingerprint derivation — against known vectors.

gpg is the oracle for the composite structures. It is not needed to run zcentral, only to check it:

```
gpg --import ~/.zcentral/publickey.asc
gpg --verify app-1.0.0.jar.asc app-1.0.0.jar
gpg --list-packets app-1.0.0.jar.asc
```

A successful `--import` exercises armor, CRC-24, packet framing, MPI encoding, the fingerprint and the User ID self-signature in one step.

## Continuous delivery

Restore the key from a single base64 secret so the timestamp cannot drift from the key:

```yaml
- name: Restore signing key
  env:
    SIGNING_KEY: ${{ secrets.ZCENTRAL_SIGNING_KEY }}
  run: |
    mkdir -p ~/.zcentral
    printf '%s' "$SIGNING_KEY" | base64 -d > ~/.zcentral/signing.properties
    chmod 600 ~/.zcentral/signing.properties
```

Produce the secret with `base64 < ~/.zcentral/signing.properties`. Trigger publishing from a tag or a manual dispatch, never from a push to the main branch — Central releases are immutable, so every push must not mint a permanent version.
