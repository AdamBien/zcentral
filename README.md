# zcentral

Publishes [zb](https://github.com/AdamBien/zb) projects to Maven Central from GitHub Actions — a single Java 25 file, no Maven, no `pom.xml`, no libraries.

zcentral uploads the JAR built by zb, the same one the tests ran against, and generates the [POM Central requires](https://central.sonatype.org/publish/requirements/#required-pom-metadata).

## Prerequisites

- Java 25+ with `javadoc`
- `gpg` with an imported [signing key](https://central.sonatype.org/publish/requirements/gpg/), its public key on a keyserver, available on GitHub's Ubuntu runners
- a [verified namespace](https://central.sonatype.org/register/namespace/) and a [user token](https://central.sonatype.org/publish/generate-portal-token/)

## Configuration

Add the publishing metadata to the project's `.zb`. zb ignores properties it does not know. For `license.name`, use the [SPDX identifier](https://spdx.org/licenses/):

```properties
groupId=com.airhacks
description=An Amazon S3 bucket as a java.util.concurrent.ConcurrentMap
license.name=MIT
license.url=https://opensource.org/license/mit
```

Everything else is derived:

| POM element | Source |
|---|---|
| `artifactId`, `name` | `jar.file.name` in `.zb`, without `.jar` |
| `version` | `version.txt` |
| `url`, `scm` | `GITHUB_REPOSITORY`, [set by GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/variables) |
| `developers` | hard-coded in `zcentral` |

Dependencies are not supported: the generated POM declares none.

## Publish

Run in the project directory, after zb:

```yaml
- uses: actions/setup-java@v6
  with:
    distribution: corretto
    java-version: '25'
    gpg-private-key: ${{ secrets.GPG_PRIVATE_KEY }}

# fetch zb and zunit, build and test

- name: Fetch zcentral
  run: |
    curl -fL --retry 8 --retry-delay 5 --retry-all-errors \
      -o zcentral \
      https://raw.githubusercontent.com/AdamBien/zcentral/main/zcentral
    chmod +x zcentral

- name: Publish to Central
  run: ./zcentral -publish
  env:
    GPG_PASSPHRASE: ${{ secrets.GPG_PASSPHRASE }}
    CENTRAL_USERNAME: ${{ secrets.CENTRAL_TOKEN_USERNAME }}
    CENTRAL_PASSWORD: ${{ secrets.CENTRAL_TOKEN_PASSWORD }}
```

`-publish` uploads the bundle through the [Publisher API](https://central.sonatype.org/publish/publish-portal-api/) and waits for its validation. It exits with a non-zero code if anything fails, including the validation.

Nothing is public at that point: release or drop the deployment in the [Portal](https://central.sonatype.com/publishing/deployments). A released version can [never be replaced or deleted](https://central.sonatype.org/faq/can-i-change-a-component/), so start the workflow manually, never on a push.

## Inspect the bundle locally

```
export GITHUB_REPOSITORY=AdamBien/zs3 GPG_PASSPHRASE=...
zcentral -bundle
```

Writes the bundle in the [Maven repository layout](https://maven.apache.org/repository/layout.html) to `zcentral-bundle/` without uploading it:

```
com/airhacks/zs3/1.0.0/
  zs3-1.0.0.jar          zs3-1.0.0.pom
  zs3-1.0.0-sources.jar  zs3-1.0.0-javadoc.jar
```

Each of the four files comes with `.asc`, `.md5` and `.sha1`.

## Specifications

- Maven Central: [requirements](https://central.sonatype.org/publish/requirements/), [PGP signatures](https://central.sonatype.org/publish/requirements/gpg/), [Publisher API](https://central.sonatype.org/publish/publish-portal-api/), [bundle upload](https://central.sonatype.org/publish/publish-portal-upload/)
- Maven: [POM reference](https://maven.apache.org/pom.html), [repository layout](https://maven.apache.org/repository/layout.html)
- OpenPGP: [RFC 9580, detached signatures](https://www.rfc-editor.org/rfc/rfc9580.html#section-10.4)
- Upload format: [RFC 7578, multipart/form-data](https://www.rfc-editor.org/rfc/rfc7578.html)
