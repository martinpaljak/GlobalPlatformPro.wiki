# Building GlobalPlatformPro from source
Building GlobalPlatformPro from the source is simple and straightforward. JDK 11 LTS (or newer) is required.

    git clone https://github.com/martinpaljak/GlobalPlatformPro
    cd GlobalPlatformPro
    ./mvnw verify
    # use ./tool/target/gp.jar

## Installing necessary dependencies

### Debian/Ubuntu
```shell
apt-get install --no-install-recommends libccid openjdk-11-jdk git
```

### Fedora/CentOS
```shell
yum install pcsc-lite-ccid java-11-openjdk-devel git
service pcscd start # start PC/SC service
```

### FreeBSD
```shell
pkg install devel/libccid java/openjdk11 devel/git
```



### Included/used open source projects

 * [BouncyCastle](https://www.bouncycastle.org/download/bouncy-castle-java/) for various cryptographic and utility purposes (MIT)
 * [JOpt Simple](http://pholser.github.io/jopt-simple/) for parsing the command line (MIT)
 * [apdu4j](https://github.com/martinpaljak/apdu4j) for APDU access/logging/replaying (MIT)
 * [ber-tlv](https://github.com/evsinev/ber-tlv) by [@evsinev](https://github.com/evsinev) for TLV parsing and generation (Apache)
 * [Launch4j](http://launch4j.sourceforge.net/) for generating the .exe (BSD/MIT)
 

## Maven dependency and API

> [!NOTE]
> Maven Central publishing is discontinued.

Releases are published to [`https://mvn.javacard.pro/maven/`](https://mvn.javacard.pro/maven/). To use it, add the repository to your `pom.xml`:

```xml
<repositories>
    <repository>
        <id>javacard-pro</id>
        <url>https://mvn.javacard.pro/maven/</url>
    </repository>
</repositories>
```
Then add the dependency (check the version from [release area](https://github.com/martinpaljak/GlobalPlatformPro/releases)):
```xml
<dependency>
    <groupId>com.github.martinpaljak</groupId>
    <artifactId>globalplatformpro</artifactId>
    <version>20.01.23</version>
</dependency>
```

> [!WARNING]
> There are **NO** guarantees on the stability of the API.

The focus of GlobalPlatformPro the command line utility. Efforts are made so that any refactorings needed should only get easier to understand and implement by time, as the library evolves.

 * General rules:
   * Expect `RuntimeException`-s when things go unexpectedly wrong
   * `CardException`-s when link layer fails
   * `GPException`-s when protocol layer fails

## Design principles
 * focus on real life and practical daily use cases
 * KISS, YAGNI, DWIM, no-NIH
 * APDU-chat over anything (`BIBO` - Bytes In, Bytes Out) to (most probably real) devices
 * thin and self-contained, re-usable, easy to integrate
 * easily readable, auditable and secure codebase (less is more)
