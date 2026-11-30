# Restlet Maven mirror

This is a temporary mirror. The repository may be deleted.

Use `https://raw.githubusercontent.com/bric3/restlet-maven/refs/heads/main/` as the Maven
repository URL. The mirror contains the original JARs and POMs for these versions of
`org.restlet.jse:org.restlet`:

- `2.2.0`
- `2.2.3`
- `2.3.0`
- `2.3.12`
- `2.4.0`
- `2.4.4`

To add a version, copy the original JAR, POM, and any required parent POMs into
`org/restlet/jse/<artifactId>/<version>/`. Update the core artifact's
`maven-metadata.xml` and publish a `.sha1` checksum for each new or changed Maven file.

The artifacts come from [Restlet Framework](https://github.com/restlet/restlet-framework-java).
See [LICENSE](LICENSE), [NOTICE](NOTICE) for 2.2.x, and [notices/](notices) for later versions.
