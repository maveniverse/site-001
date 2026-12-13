---
title: "Maven 3.10.3 and Njord"
date: 2026-12-13T10:56:00+02:00
draft: false
authors: cstamas
author: cstamas ([@cstamas](https://bsky.app/profile/cstamas.bsky.social))
categories:
  - Blog
tags:
  - maven
  - njord
projects:
  - Njord
---

While ASF Maven 3.10.x line appeared, I was eager to upgrade. Still, as 3.10.0 and 3.10.1 were plagued by bugs the 
affected Njord, I was not on a hurry. Maven 3.10.2 got fixed all related bugs, but I was waiting for 3.10.3 to bite the
bullet. And time has come to bite the bullet. So, locally, in "production" I did use 3.10 line, but always avoided
it in "real situations" (like doing a release) until now.

After I upgraded to Maven 3.10.3, and went to Maveniverse projects, I noticed annoying warnings emitted by Maven.
Went to fix those, and the road to fixing the warnings lead me to this blog post.

## The problem

Maven 3.10.3 is becoming more and more stricter about secrets, like repository authentication is, and current Maveniverse
parent POM makes Maven emit warnings. The starting setup is following.

In the parent POM, in spirit of Njord, I had following stanza for `distributionManagemenr` repositories
(these entries tells the "once this project is published, from where are the artifacts reachable"; also I am showing
only the relevant bits here):

```xml
  <distributionManagement>
    <repository>
      <id>sonatype-central-portal</id>
      <name>Sonatype Central Portal</name>
      <url>https://repo.maven.apache.org/maven2/</url>
    </repository>
    <snapshotRepository>
      <id>sonatype-central-portal</id>
      <name>Sonatype Central Portal</name>
      <url>https://central.sonatype.com/repository/maven-snapshots/</url>
    </snapshotRepository>
  </distributionManagement>
```

So what this parent POM tells? Once the artifacts are published, they will be reachable (resolvable) from these two
URLs. But, in case of release artifacts, the URL is in fact Maven Central URL.

In my settings I had this related stanza, edited when upgraded to Maven 3.10.3, that allows me to publish with Njord:

```xml
    <server>
      <id>sonatype-central-portal</id>
      <aliases>
        <alias>sonatype-cp</alias>
        <alias>oss.sonatype.org</alias>
        <alias>s01.oss.sonatype.org</alias>
        <alias>sonatype-cp-service</alias>
      </aliases>
      <username>REDACTED</username>
      <password>REDACTED</password>
      <configuration>
        <njord.publisher>sonatype-cp</njord.publisher>
        <njord.releaseUrl>njord:template:release-sca</njord.releaseUrl>
        <njord.snapshotUrl>njord:template:snapshot-sca</njord.snapshotUrl>
      </configuration>
    </server>
```

But Maven was stubborn and kept warning me:

```
[WARNING] Using credentials of server 'sonatype-central-portal' for repository https://repo.maven.apache.org/maven2/, although no repository or mirror with this id is declared in settings or on the command line and the server declares no <repositoryOrigins>. Declare 'https://repo.maven.apache.org' in <repositoryOrigins> of that server in settings to bind these credentials explicitly, or set maven.repository.credentialScope=strict to refuse such credential use.
[WARNING] Using credentials of server 'sonatype-central-portal' for repository https://central.sonatype.com/repository/maven-snapshots/, although no repository or mirror with this id is declared in settings or on the command line and the server declares no <repositoryOrigins>. Declare 'https://central.sonatype.com' in <repositoryOrigins> of that server in settings to bind these credentials explicitly, or set maven.repository.credentialScope=strict to refuse such credential use.
```

Ok, Maven tells me to use `-Dmaven.repository.credentialScope=strict`, lets see it:

```
[WARNING] Not using credentials of server 'sonatype-central-portal' for repository https://repo.maven.apache.org/maven2/: no repository or mirror with this id is declared in settings or on the command line and the server declares no <repositoryOrigins>, and maven.repository.credentialScope=strict is in effect. Declare 'https://repo.maven.apache.org' in <repositoryOrigins> of that server in settings to allow it.
[WARNING] Not using credentials of server 'sonatype-central-portal' for repository https://central.sonatype.com/repository/maven-snapshots/: no repository or mirror with this id is declared in settings or on the command line and the server declares no <repositoryOrigins>, and maven.repository.credentialScope=strict is in effect. Declare 'https://central.sonatype.com' in <repositoryOrigins> of that server in settings to allow it.
```

Warning is still here. Let's declare the repository origin (protocol + hostname, where credentials are allowed only).
Hence, I edited my server to this:

```xml
    <server>
      <id>sonatype-central-portal</id>
      <aliases>
        <alias>sonatype-cp</alias>
        <alias>oss.sonatype.org</alias>
        <alias>s01.oss.sonatype.org</alias>
        <alias>sonatype-cp-service</alias>
      </aliases>
      <username>REDACTED</username>
      <password>REDACTED</password>
      <configuration>
        <njord.publisher>sonatype-cp</njord.publisher>
        <njord.releaseUrl>njord:template:release-sca</njord.releaseUrl>
        <njord.snapshotUrl>njord:template:snapshot-sca</njord.snapshotUrl>
      </configuration>
      <repositoryOrigins>
        <repositoryOrigin>https://central.sonatype.com</repositoryOrigin>
      </repositoryOrigins>
    </server>
```

Good! With origin, I got rid of one out of two warnings, 50% success. And Maven is right: the service `sonatype-central-portal` 
origin is `https://central.sonatype.com` and that is the only protocol and host I intend to send my credentials to. 
Still, my parent POM refers to same server ID in distribution management, in case of release repository 
but with **different URL**. And this still triggers the warning in Maven.

But how to get rid of this annoying warning?
