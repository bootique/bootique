<!--
  Licensed to ObjectStyle LLC under one
  or more contributor license agreements.  See the NOTICE file
  distributed with this work for additional information
  regarding copyright ownership.  The ObjectStyle LLC licenses
  this file to you under the Apache License, Version 2.0 (the
  "License"); you may not use this file except in compliance
  with the License.  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing,
  software distributed under the License is distributed on an
  "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
  KIND, either express or implied.  See the License for the
  specific language governing permissions and limitations
  under the License.
  -->


# UPGRADE INSTRUCTIONS

_Upgrade instructions to earlier versions, up to and including 3.0, are available [here](UPGRADE-3.0.md)_

## 4.0-M8

### [bootique-jetty #144](https://github.com/bootique/bootique-jetty/issues/144) Static resource "resourceBase" renamed to "baseResource"

Following Jetty 12.1, the static servlet parameter that points to the folder with static files has been renamed from
`resourceBase` to `baseResource`. For consistency, Bootique's own config and API that set the same thing were renamed
as well:

| Deprecated                                        | Replacement                                       |
|---------------------------------------------------|---------------------------------------------------|
| `jetty.servlets.<name>.params.resourceBase`       | `jetty.servlets.<name>.params.baseResource`       |
| `jetty.staticResourceBase`                        | `jetty.baseResource`                              |
| `MappedServlet.ofStatic(..).resourceBase(..)`     | `MappedServlet.ofStatic(..).baseResource(..)`     |

The old names still work, but the config ones print a deprecation warning on startup, and are ignored if the new name
is also set. Rename them in your configs (including the `bq.jetty.*` properties set via the environment or system
properties) and code:

```yaml
# before
jetty:
  staticResourceBase: "classpath:com/example/docroot"
  servlets:
    myservlet:
      params:
        resourceBase: "classpath:com/example/docroot"

# after
jetty:
  baseResource: "classpath:com/example/docroot"
  servlets:
    myservlet:
      params:
        baseResource: "classpath:com/example/docroot"
```

### [bootique-jetty #145](https://github.com/bootique/bootique-jetty/issues/145) Jetty processes requests on virtual threads

Jetty now processes requests on virtual threads by default. Since the thread pool no longer limits how many requests
run at once, a Jetty `QoSHandler` does it instead: up to `jetty.maxRequestCount` requests are processed concurrently,
and up to `jetty.maxSuspendedRequestCount` more wait for their turn without holding a thread. The thread pool settings
are deprecated:

| Property                         | Default | Notes                                                                        |
|----------------------------------|---------|------------------------------------------------------------------------------|
| `jetty.maxRequestCount`          | 200     | New. Max requests processed concurrently                                     |
| `jetty.maxSuspendedRequestCount` | 1024    | New. Max requests waiting for their turn                                     |
| `jetty.maxThreads`               | 200     | Deprecated. Used as `maxRequestCount` if that is not set                     |
| `jetty.minThreads`               | 4       | Deprecated. Ignored                                                          |
| `jetty.platformThreads`          | `false` | Deprecated. `true` switches back to platform threads (a temporary fallback)  |

If you set `jetty.maxThreads`, its value carries over as the request limit, so no config changes are required. Still,
you should rename it to `jetty.maxRequestCount`, as it now prints a deprecation warning on startup.

Things to watch for:

* Previously, requests over the limit waited in an unbounded queue. Now, once `maxSuspendedRequestCount` requests are
  waiting, new requests are rejected right away with status 503.
* On Java 21–23, a virtual thread that blocks inside a `synchronized` block holds its platform carrier thread (fixed in
  Java 24, JEP 491). Some older libraries, e.g. MySQL Connector/J 8.x, do this, which may stall request processing under
  load. Connector/J 9.x and HikariCP 6.x are fine. Upgrade such libraries, run on Java 24+, or set
  `jetty.platformThreads: true`.
* With `bootique-jetty-instrumented`, the `ThreadPool.Size` and `ThreadPool.Utilization` metrics (and the
  `poolUtilizationThresholds` health check based on them) now report the number of requests in progress and its ratio
  to `maxRequestCount`, instead of the thread pool stats.
* The `ThreadPool.QueuedRequests` metric, its health check and the `jetty.health.queuedRequestsThresholds` config,
  deprecated in 4.0-M2, are no longer deprecated. They now report the number of waiting requests (default thresholds:
  warning at 3, critical at 15). In the platform threads mode, the metric still reports zero.

### [bootique-logback #80](https://github.com/bootique/bootique-logback/issues/80) Runtime shutdown no longer stops the Logback context

On shutdown, a Bootique runtime used to stop the Logback `LoggerContext`, which is a JVM-wide singleton owned by SLF4J.
Now it only stops the appenders that Bootique created from the `log` config. This makes no difference for apps
configured via Bootique `log` config. But if you set `log.useLogbackConfig: true` and configure appenders in your own
Logback config file, Bootique no longer stops them on shutdown. If you need them flushed and stopped when the app exits
(e.g., if you use `AsyncAppender`), add Logback's standard shutdown hook to your config:

```xml
<configuration>
    <shutdownHook/>
    ...
</configuration>
```

## 4.0-M6

### [bootique #385](https://github.com/bootique/bootique/issues/385) Long CLI options can no longer be spelled with a single dash

Bootique now follows the POSIX / GNU `getopt_long` rule: a double dash introduces a full option name, while a single
dash introduces one or more single-char short names. Previously a full name behind a single dash was accepted as well,
so `-server` worked as a synonym of `--server`. It no longer does. `-server` is now read as a cluster of short
options, i.e. `-s -e -r -v -e -r`.

Check your launch scripts for any places where an option is spelled with a single dash and more than
one character:

```bash
# before
java -jar myapp.jar -server -config=myconfig.yml

# after
java -jar myapp.jar --server --config=myconfig.yml
```

## 4.0-M4

### [bootique-jetty #137](https://github.com/bootique/bootique-jetty/issues/137) CORS is now built into `bootique-jetty`, `bootique-jetty-cors` is deprecated

Jetty 12 CORS support no longer requires extra dependencies. As a result, CORS is now configured directly in `bootique-jetty`
under the new `jetty.cors` config block, and the separate `bootique-jetty-cors` module (with its
`jettycors` config) is deprecated. CORS is only installed in the request handling chain when at least
one `jetty.cors.urlPatterns` entry is configured, so applications that don't use it incur no overhead.

To migrate, drop the `bootique-jetty-cors` dependency and move config from `jettycors` to `jetty.cors`.
Note a few differences:

* CORS is activated by the presence of at least one `urlPatterns` entry (rather than by the mere
  presence of the config block). To apply CORS to the entire context, set `urlPatterns` to `/*`.
* The properties that were comma-separated strings — `allowedOrigins`, `allowedTimingOrigins`,
  `allowedMethods`, `allowedHeaders`, and `exposedHeaders` — are now YAML lists
* `allowCredentials` now defaults to `false` (previously `true`). If your app relied on credentialed
  cross-origin requests, set `allowCredentials: true` explicitly — and narrow `allowedOrigins` to
  specific origins, since `*` combined with credentials is insecure (Jetty logs a warning for it).

```yaml
# before (bootique-jetty-cors)
jettycors:
  allowedOrigins: "https://example.com"
  allowedMethods: "GET,POST,HEAD"

# after (bootique-jetty)
jetty:
  cors:
    urlPatterns:
      - "/*"
    allowedOrigins:
      - "https://example.com"
    allowedMethods:
      - "GET"
      - "POST"
      - "HEAD"
```

### [bootique #379](https://github.com/bootique/bootique/issues/379) `junit-jupiter-params` is now included with `bootique-junit`

`bootique-junit` now bundles `junit-jupiter-params` as a compile dependency. If you declared `junit-jupiter-params`
explicitly in your build file alongside `bootique-junit`, you can remove it.

### Upgrade to JUnit 6

We switched to JUnit 6. It is mostly compatible with JUnit 5, and there are no real changes to the code. Still we had a
lot of references to "junit5" in the code base (previously that helped to differentiate it from JUnit 4). As a part of 
the JUnit 6 switch, we renamed them all to just "jnuit". E.g., `bootique-junit5` module became `bootique-junit`, 
`bootique-jetty-junit5` -> `bootique-jetty-junit`, etc. You will need to rename those in your build files (`pom.xml`, 
`build.gradle` and such):

```xml
   <dependency>
       <groupId>io.bootique.jetty</groupId>
-      <artifactId>bootique-jetty-junit5</artifactId>
+      artifactId>bootique-jetty-junit</artifactId>
   </dependency>
```
And then you will also need to rename `junit5` package name in test imports to just `junit`. E.g.:

```java
-import io.bootique.jetty.junit5.JettyTester;
+import io.bootique.jetty.junit.JettyTester;
```

### [bootique-linkmove #71](https://github.com/bootique/bootique-linkmove/issues/71) LinkMove 4 modules

New `bootique-linkmove4` and `bootique-linkmove4-rest` modules integrate LinkMove 4 and Cayenne 5. The
LinkMove 3 modules (`bootique-linkmove3`, `bootique-linkmove3-json`, `bootique-linkmove3-rest`) are
deprecated. To switch:

* Rename your dependencies in the build files:

```xml
   <dependency>
       <groupId>io.bootique.linkmove</groupId>
-      <artifactId>bootique-linkmove3</artifactId>
+      <artifactId>bootique-linkmove4</artifactId>
   </dependency>
```

* The JSON extractor is now bundled in `bootique-linkmove4`, so there is no separate `bootique-linkmove4-json`.
  Drop the `bootique-linkmove3-json` dependency — JSON sources work out of the box:

```xml
   <!-- no longer needed - JSON support is part of bootique-linkmove4 -->
-  <dependency>
-      <groupId>io.bootique.linkmove</groupId>
-      <artifactId>bootique-linkmove3-json</artifactId>
-  </dependency>
```

* Rename `v3` to `v4` in your imports, e.g. `import io.bootique.linkmove.v4.LinkMoveModule;`.

* As `bootique-linkmove4` is built on Cayenne 5, your target app must use `bootique-cayenne50` (and project
  XML files must be upgraded to the Cayenne 5 format via CayenneModeler).


## 4.0-M3

### Upgrade to Testcontainers 2.x

Public test modules that depend on Testcontainers were upgraded to the new major version - 2.0.x. This may require 
changes in a couple of places:
* Testcontainers finally removes JUnit 4 transitive dependency, so if you mistakenly imported JUnit 4 classes in 
JUnit 5 tests you will get compile errors. It should be easy to clean them up, switching to JUnit 5 alternatives. 
* Testcontainers module artifact IDs got a "testcontainers-" prefix. E.g., `org.testcontainers:mysql` became 
`org.testcontainers:testcontainers-mysql`. Be aware of that if you are adding Testcontainers dependencies directly
in addition to what's added via Bootique.

### [bootique-shiro #50](https://github.com/bootique/bootique-shiro/issues/50)
_Only applies if you are upgrading from `4.0-M2`._ The structure of `shirojwt` configuration was changed to support 
more than one authorized server:

```yaml
# Old format
shirojwt:
  audience: a1
  jwkExpiresIn: 1hr
  jwkLocation: https://example.org/keys.json
```
```yaml
# New format
shirojwt:
  jwkExpiresIn: 1hr
  trustedServers:
    server1:
      audience: a1
      jwkLocation: https://example.org/keys.json
```
You can add as many servers under `trustedServers` as needed.


## 4.0-M2

### [bootique-jetty #129](https://github.com/bootique/bootique-jetty/issues/129)

* After Jetty 12 upgrade we stopped collecting the `ThreadPool.QueuedRequests` metric. While Jetty still provides 
"queueSize" property, the number it returns 
is not the same as the number of requests waiting in the queue, as it combines in the same count both requests and some 
internal "jobs". So we can no longer report this accurately. Instead, this metric will always report "0" (and will be 
removed later in 5.x). This also affects the corresponding health check (which will always succeed now). Our 
recommendation is to stop watching this metric and watch `ThreadPool.Utlization` instead.

* `RequestMDCItem` callback methods changed to take `org.eclipse.jetty.server.Request` as a parameter instead of 
`ServletContext` and `ServletRequest`, as now it is invoked outside the scope of the "servlet" objects. This change 
will only affect your code if you implemented custom "MDC items", but otherwise should be transparent.

### [bootique-job #135](https://github.com/bootique/bootique-job/issues/135)

If you managed canceling and restarting
job triggers via `ScheduledJob`, you will get compilation errors and will need to switch to a cleaner new API
described in this task (such as `scheduler.cancelTriggers(..)`, etc.)

### [bootique-shiro #48](https://github.com/bootique/bootique-shiro/issues/48)
_Only applies if you are upgrading from `4.0-M1`._ JWKS and audience properties are now configured in the upstream 
`bootique-shiro-jwt` module. You need to rename `shirowebjwt` top-level configuration key to `shirojwt`.

### [bootique-jersey #100](https://github.com/bootique/bootique-jersey/issues/100): 
WADL application descriptor is now disabled by default to avoid potential security issues. In the unlikely event that 
WADL is needed, it can be re-enabled like this:

Add JAXB implementation dependency:
```xml
<dependency>
    <groupId>com.sun.xml.bind</groupId>
    <artifactId>jaxb-impl</artifactId>
    <version>4.0.5</version>
</dependency>
```
Explicitly "un-disable" WADL in Jersey:
```java
JerseyModule.extend(b).setProperty("jersey.config.server.wadl.disableWadl", false);
```

### [bootique-cayenne #119](https://github.com/bootique/bootique-cayenne/issues/119)
Cayenne module configuration structure has changed. If you relied on the implicit default location of the project file 
(`cayenne-project.xml` on the classpath), you will need to add it explicitly:
```java
CayenneModule.extend(b).addLocation("classpath:cayenne-project.xml");
```
If you added Cayenne projects in Java code, you will need to heed the deprecation warnings switching to `addLocation(..)`
and use `classpath:` prefix for classpath-based resources:

```java
// old...
// CayenneModule.extend(b).addProject("org/example/cayenne-project.xml");
// new...
CayenneModule.extend(b).addLocation("classpath:org/example/cayenne-project.xml");
```
If you previously mixed `addProject(..)` in java code with YAML `cayenne.configs`, the presence of `addProject(..)`
would result in `cayenne.configs` being ignored. Currently, mixing `addLocation(..)` with `cayenne.locations` will 
result in the two being merged together. If you still want to suppress YAML locations (e.g. those coming from an external 
jar), you might define a config with an empty locations array:

```yaml
cayenne:
   locations: []
```

If you used `cayenne.maps` configuration, you will need to provide an explicit "cayenne-project.xml" location for all
those DataMaps. Though you will still have a way to link them with Bootique DataSources:

```yaml
cayenne:
   locations:
      - classpath:org/example/cayenne-project.xml
   mapDatasources:
      m1: ds1
      m2: ds2
```

### [bootique-jersey #101](https://github.com/bootique/bootique-jersey/issues/101) `@Singleton` annotations started to matter!!
When upgrading from the deprecated
resource registration `JerseyModule.extend(b).addResource(..)` to `addApiResource(..)`, remember that the old methods
effectively treated your API resources as singletons, regardless of whether classes (or their Bootique "provides"
methods) were annotated with `@Singleton` or not. `addApiResource(..)` will respect the resource scope, and suddenly you 
may end up with lots of per-request endpoints, taking a performance hit of their constant re-creation. Moreover, some
resources are occasionally stateful (e.g., in a test, you might have a request counter within a resource). Those will
break when they become per-request. So the safest upgrade approach would be to explicitly annotate those endpoints with `@Singleton`:

```java
@Singleton  // <-- you need this to be explicit
@Path("p")
public class MyApi {}

JerseyModule.extend(binder).addApiResource(MyApi.class);
```

```java
@Path("p")
public class MyOtherApi {}

public class MyModule implements BQModule {
    
    @Override
    public void configure(Binder b) {
        JerseyModule.extend(binder).addApiResource(MyOtherApi.class);
    }

    @Provides
    @Singleton // <-- you need this to be explicit
    MyOtherApi provideMe() {
        return new MyOtherApi();    
    }
}
```

## 4.0-M1

### Finalizing a switch to Jakarta
This affects the core and the majority of modules. "javax" based deprecated modules
were removed, and the names of the remaining modules containing `-jakarta` where shortened. E.g. `bootique-jetty` 
was removed, and `bootique-jetty-jakarta` was renamed back to `bootique-jetty`. What this means from the upgrade 
perspective is this:
* If you are still using the deprecated "javax" modules, you'll need to revisit the source code and change the import 
packages to `jakarta.xxx`. Your build files (`pom.xml` or gradle files) for the most part will stay unchanged.
* If you previously switched to 3.0 `jakarta` modules, the soyrce code will stay the same, but you will need to 
rename your Bootique dependencies in the build files, removing `-jakarta` from their names.
* Pay special attention to replacing `javax.inject` annotations with `jakarta.inject`. The old `javax.inject` stuff was
still working in 3.0, even in the context of Jakarta modules, but now it will be simply ignored.
* If you are using Bootique testing extensions, note that deprecated JUnit 4 integrations are removed, so we'll suggest
 switching to JUnit 5 and much more powerful JUnit 5 testing extensions.

### [bootique-jcache #15](https://github.com/bootique/bootique-jcache/issues/15)
JCache bootstrap procedure was rewritten
to be more "native" to Bootique. It will no longer use the static provider caches from `javax.cache.Caching`, and will
manage `CacheManager` in the scope of a single Bootique runtime. This affects the user-visible behavior in the following
ways:
* `javax.cache.spi.CachingProvider` system property will be ignored when bootstrapping the provider. This should not 
  be an issue with most popular providers, as the implicit provider loading from `META-INF/services/javax.cache.spi.CachingProvider`
  is fully supported and most popular third-party caches use it. But if you still need to specify the provider explicitly,
  use `jcache.provider` Bootique config.
* In an unlikely event that multiple Bootique runtimes (in tests or otherwise) relied on a shared cache state crossing
  runtime boundaries, this will no longer work, as the state is not shared (not in memory at least). Such code will need
  to be refactored.
