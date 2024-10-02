[![LGPL-3.0 licensed](https://img.shields.io/badge/license-LGPL-blue.svg)](https://github.com/martinpaljak/GlobalPlatformPro/blob/master/LICENSE)
&nbsp;[![Latest release](https://img.shields.io/github/release/martinpaljak/GlobalPlatformPro.svg)](https://github.com/martinpaljak/GlobalPlatformPro/releases/latest)
&nbsp;[![Maven version](https://img.shields.io/maven-metadata/v?label=javacard.pro%20version&metadataUrl=https%3A%2F%2Fjavacard.pro%2Fmaven%2Fcom%2Fgithub%2Fmartinpaljak%2Fglobalplatformpro%2Fmaven-metadata.xml)](https://gist.github.com/martinpaljak/c77d11d671260e24eef6c39123345cae)
&nbsp;[![Build status](https://github.com/martinpaljak/globalplatformpro/workflows/Build%20robot/badge.svg?branch=master)](https://github.com/martinpaljak/globalplatformpro/actions)

# GlobalPlatformPro - _the_ Swiss Army Knife for JavaCard-s

👉 Load and manage applets on compatible JavaCards from command line or from your Java project with a [Do What I Mean](http://en.wikipedia.org/wiki/DWIM) approach ([testimonials](./docs/Testimonials.md)).

> GPPro provides an **easy to use** and **high level** interface that most of the time **JustWorks<sup>(TM)</sup>**, is **flexible** and **[100% open source](#license)**!

> [!TIP]
> Building JavaCard applets is equally pleasing with **[ant-javacard](https://github.com/martinpaljak/ant-javacard)**

Use it? Add a ⭐ &nbsp;&nbsp; Like it? **[Become a sponsor](https://github.com/sponsors/martinpaljak)**!

## NEWS
 * [JavaCard Buyer's Guide](https://github.com/martinpaljak/GlobalPlatformPro/wiki/JavaCard-Buyer%27s-Guide) has been updated to 2024
 * GlobalPlatformPro [received a small recognition](https://github.com/martinpaljak/martinpaljak/blob/master/README.md#news) from Google Open Source as a Peer Bonus. (Thanks, [@konstantint](https://github.com/konstantint)!)


#### Jump to ...
* [Download](#get-it-now)
* [Usage](#usage)
* [Supported cards](#supported-cards)
* [Contact & support](#contact)
* [Similar projects](#similar-projects)
* [About & legal](#about)


### Get it now!
* Download latest pre-built .JAR or .EXE from [release area](https://github.com/martinpaljak/GlobalPlatformPro/releases)
* Requires JDK-11

#### Homebrew

```shell
brew install martinpaljak/brew/gppro --HEAD # installs the master branch
```

#### Source

[Build it yourself](https://github.com/martinpaljak/GlobalPlatformPro/wiki/Building), it is really easy:

```shell
git clone https://github.com/martinpaljak/GlobalPlatformPro
cd GlobalPlatformPro
./mvnw package
```


### License

 * [LGPL-3.0](https://github.com/martinpaljak/GlobalPlatformPro/blob/master/LICENSE) for derived code and MIT/LGPL3 for original code.

## Contact
* **For technical support:**
   * Re-run your failing command with `-d -v -i` switches and send the output, information about your card and applet/CAP
   * **Only plaintext** logs. **NO** screenshots, pictures, word documents. **NO** generic questions about java/linux/windows/globalplatform. Questions about jcshell/gpshell/gpj/something else **shall be ignored**.
   * If unsure, first read about [asking questions](http://www.catb.org/esr/faqs/smart-questions.html)
   * For "How do I ... ?" questions [start a thread in discussions](https://github.com/martinpaljak/GlobalPlatformPro/discussions/categories/q-a)
 * Generic enquiries
   * E-mail martin@martinpaljak.net
 * For reporting bugs and issues (ask for help and questions in discussions)
   * [File an issue](https://github.com/martinpaljak/GlobalPlatformPro/issues/new)
   * Better yet - open a pull request!
   * Security issues - see [SECURITY.md](https://github.com/martinpaljak/.github/blob/master/SECURITY.md))
 * Please **donate**!
   * See [sponsors page](https://github.com/sponsors/martinpaljak) or e-mail martin@martinpaljak.net directly

#### Legal disclaimer
 The casual: trademarks to their owners, copyrights to authors, software patents to hell, legal letters to ~~/dev/null~~ PGP key 0x1d86f74c7b9dd593. Everything is provided AS-IS AND THERE IS A CONSTANT RISK OF DEATH FROM SUDDEN LIGHTNING. Writing in all caps made it look like serious, didn't it?

----
[JavaCardPro](http://javacard.pro)
