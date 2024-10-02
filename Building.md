# Building GlobalPlatformPro from source
Building GlobalPlatformPro from the source is simple and straightforward. JDK 11 LTS (or newer) is required.

    git clone https://github.com/martinpaljak/GlobalPlatformPro
    cd GlobalPlatformPro
    ./mvnw verify
    # use ./tool/target/gp.jar


### Included/used open source projects

 * [BouncyCastle](https://www.bouncycastle.org/download/bouncy-castle-java/) for various cryptographic and utility purposes (MIT)
 * [JOpt Simple](http://pholser.github.io/jopt-simple/) for parsing the command line (MIT)
 * [apdu4j](https://github.com/martinpaljak/apdu4j) for APDU access/logging/replaying (MIT)
 * [ber-tlv](https://github.com/evsinev/ber-tlv) by [@evsinev](https://github.com/evsinev) for TLV parsing and generation (Apache)
 * [Launch4j](http://launch4j.sourceforge.net/) for generating the .exe (BSD/MIT)
 

## Maven dependency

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
