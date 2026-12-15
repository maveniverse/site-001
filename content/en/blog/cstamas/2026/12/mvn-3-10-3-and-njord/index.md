---
title: "Maven 3.10.3 and Njord"
date: 2026-12-13T10:56:00+01:00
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

When the ASF Maven 3.10.x line appeared, I was eager to upgrade. Still, as 3.10.0 and 3.10.1 were plagued by bugs that
affected Njord, I was in no hurry. Maven 3.10.2 fixed all related bugs, but I waited for 3.10.3 to bite the
bullet. And the time has come: while I did use the 3.10 line locally, I always avoided
it in "real situations" (like doing a release) until now.

After I upgraded to Maven 3.10.3 and went through the Maveniverse projects, I noticed annoying warnings emitted by Maven.
I went to fix those, and the road to fixing them led me to this blog post.

## The problem

Maven 3.10.3 is becoming stricter and stricter about secrets, such as repository credentials, and the current Maveniverse
parent POM makes Maven emit warnings. The starting setup is the following.

In the parent POM, in spirit of Njord, I had the following stanza for `distributionManagement` repositories
(these entries tell the "once this project is published, from where are the artifacts reachable"; also I am showing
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

So what does this parent POM tell? Once the artifacts are published, they will be reachable (resolvable) from these two
URLs. But, in case of release artifacts, the URL is in fact Maven Central URL.

In my settings I had this related stanza, edited when I upgraded to Maven 3.10.3, that allows me to publish with Njord:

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

OK, Maven suggests `-Dmaven.repository.credentialScope=strict`, let's try it:

```
[WARNING] Not using credentials of server 'sonatype-central-portal' for repository https://repo.maven.apache.org/maven2/: no repository or mirror with this id is declared in settings or on the command line and the server declares no <repositoryOrigins>, and maven.repository.credentialScope=strict is in effect. Declare 'https://repo.maven.apache.org' in <repositoryOrigins> of that server in settings to allow it.
[WARNING] Not using credentials of server 'sonatype-central-portal' for repository https://central.sonatype.com/repository/maven-snapshots/: no repository or mirror with this id is declared in settings or on the command line and the server declares no <repositoryOrigins>, and maven.repository.credentialScope=strict is in effect. Declare 'https://central.sonatype.com' in <repositoryOrigins> of that server in settings to allow it.
```

The warnings are still here, only reworded: without declared origins, strict mode simply refuses to send the credentials to either URL. Let's declare the repository origin (protocol + hostname, where credentials are allowed only).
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
Still, my parent POM refers to the same server ID in distribution management for the release repository,
but with a **different URL**. And this still triggers the warning in Maven.

But how to get rid of this annoying warning?

## What we want to avoid?

Imagine the following story: you have a long-running personal OSS project, that you started in the 2010s, and is still
alive and kicking today. You always published to Central. But, when you started, you were onboarded onto OSSRH service.
Later on, you wanted to try out something new, so you went over to Bintray, and it worked. But alas, Bintray
got shut down, so you were forced into another migration, back to Sonatype services. But, as since then OSSRH got crowded,
you ended up on `s01`. Then, OSSRH (including `s01`) was sunset, as the new "Central Portal" service was introduced.

**All this time you were doing the same thing: publishing to Central. The only thing that changed was how: the service.**

Still, all the service migrations required you to perform major parent POM rewrites, adding or removing profiles, 
adding custom or proprietary plugins, using unwanted or even hacky plugins that meddle with your build. And all this
while you were doing the same thing. And, all these changes were reflected in your deployed POMs, adding
no value (as those services are gone today) to consumers.

Njord learned from this: it asks you to set up the "truth", where your project artifacts land (usually Maven Central),
and sidesteps the "how" question, as that is totally irrelevant. With Njord, you can set up your build, telling
the same information in POM: "my artifacts will be available on Maven Central", while it allows you to configure the "how"
outside of your POM. You really should not modify your POM when you move from service A to service B to achieve same
end-goal: publish somewhere.

## The Realization

So, after tinkering with this, I figured: Maveniverse parent POM is **wrong**. It does not tell the right thing.
I publish releases to Maven Central, and snapshots to Sonatype provided Snapshot Repository. So why don't I make
my parent tell exactly that? It ended in the following change:

```xml
  <distributionManagement>
    <repository>
      <id>central</id>
      <name>Maven Central</name>
      <url>https://repo.maven.apache.org/maven2/</url>
    </repository>
    <snapshotRepository>
      <id>sonatype-central-portal</id>
      <name>Sonatype Central Portal</name>
      <url>https://central.sonatype.com/repository/maven-snapshots/</url>
    </snapshotRepository>
  </distributionManagement>
```

Now, my parent POM distribution management is right: it does tell what it needs to tell. My releases will be available 
from Maven Central, and transient snapshots are available from Sonatype provided service (and, as Portal and Snapshots 
use same auth, I kept same server ID for it).

But, this does not work:

```
[ERROR] BUILD FAILURE
```

What happens? This is Njord bug filed as [issue #214](https://github.com/maveniverse/njord/issues/214). I did not
spend a lot of time on it, when I filed this issue originally. But it turned out that multiple users 
were affected by the same problem. And then, [Konrad](https://github.com/kwin) came up with a brilliant idea.

Today, Njord is "triggered" by repository ID (a configured repository ID makes Njord create, on the fly, a local
staging repository, that is initially empty). And this triggering caused Maven to suddenly end up with a Maven Central
that is literally empty. At the moment it tried to reach `central`, it saw big emptiness.

Why? Because `central` is not just any ID: it is also the ID of Maven's default remote repository, the one Maven
resolves all dependencies and plugins from. Once Njord took over `central`, it took over not only deployment, but
resolution as well, and replaced the real Maven Central with the empty staging repository. Every download from Central
then failed, and so did the build.

But what if Njord would know the "intent", for which the given repository is to be used? Well, Resolver 2 exposes 
exactly that in the new [intent](https://github.com/apache/maven-resolver/blob/maven-resolver-2.0.14/maven-resolver-api/src/main/java/org/eclipse/aether/repository/RemoteRepository.java#L251-L259) method. In essence, Njord could know **when to overtake**, as figured by Konrad.

Spelled out: every remote repository Resolver 2 hands over carries its intent, whether it is used for resolving
(downloading) or for deploying (uploading). With this information Njord takes over a repository **only when it is
used for deploying**. When Maven resolves dependencies and plugins from `central`, Njord leaves it alone, and Maven
talks to the real Maven Central. When Maven deploys to `central`, Njord steps in and stages. This is what makes it
possible to use the same ID `central` for both purposes.

The fix landed in [PR #345](https://github.com/maveniverse/njord/pull/345) and is part of **Njord 0.10.1**.

## The Solution

So, in the end, I am aiming for the following configuration: the parent POM stays as shown above, with `central` as
release repository, and my settings should have entries like these:

```xml
    <server>
      <id>central</id>
      <configuration>
        <njord.serviceRedirect>sonatype-central-portal</njord.serviceRedirect>
      </configuration>
    </server>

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

The `central` server carries no credentials, it only tells Njord (using
[`njord.serviceRedirect`](/docs/njord/configuration/)) to use the `sonatype-central-portal` server configuration
and credentials when publishing.

And the warning is gone: using `central` for the release repository in distribution management means the
`sonatype-central-portal` credentials are no longer associated with `https://repo.maven.apache.org`, so Maven has
nothing to warn about.

## The Endgame

As a consequence, this setup requires Njord to know the remote repository intent. This intent is exposed only in
Resolver 2. Njord 0.10.1 itself still works with Resolver 1 (Konrad carefully used reflection), but the setup shown above
works only with Maven 3.10.x and 4.x, as Maven 3.9.x does not provide intent. Going forward, Njord is becoming a
Resolver 2-only library, usable only with the Maven 3.10.x and 4.x lineage.

And this is completely aligned with my global strategy: I wanted anyway to "lift" all of Maveniverse to Resolver 2, and
not spend any more time on the now-dead Resolver 1 and Maven 3.9 workarounds.

## Post Scriptum (15th December)

As Konrad pointed out, this setup needs more. It can work if you swap your settings per project that uses different service
(Central Portal vs ASF, etc) only. So, this story does not ends here...
