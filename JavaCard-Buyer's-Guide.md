# JavaCard Buyer's Guide &middot; `2024`

> [!TIP]
> **TL;DR**: head straight to the **[Shopping List!](#shopping-list)**

JavaCard is an *almost-a-commodity* software platform for creating small applications that run inside a smart card chip. Such applications usually deal with handling of cryptographic keys or otherwise processing cryptographic secrets. While somewhat an open platform with public documentation, a lot is still proprietary and/or covered with broad NDA-s.

> [!NOTE]
> This is a cheat sheet for buying blank, **developer-friendly JavaCard-s from the Internet**. It comes **AS-IS**, with no endorsements nor warranty!

## What to ask / look out for
 * **JavaCard version**: 3.0.4 should be the minimum these days, as this is what is supported by newer SDK-s. Cards with 3.1 are also slowly becoming available and 3.2 specification is published but probably not available in real life production chips before a year or so. **Bigger is better**, but for actual rollout check the necessary features, algorithms and maybe try to aim for 2.2.2-compatible code. Keep in mind that API compatibility does not relate to algorithm availability!
 * **GlobalPlatform version**: 2.2(.1) and 2.3(.1) are common. This relates to loading your application to the card (for which also 2.1.1 is sufficient) but 2.2 adds SCP03 support, which uses AES keys instead of 3DES. In addition to version and SCP algorithm, make sure that the card supports (and is pre-configured to use!) necessary features like RMAC or security domains or delegated management.
 * **EEPROM size**: 64K, 72K, 128K, 144K and bigger sizes are common. **Bigger is better**, but when actually rolling out your card, choose a size that is with optimal price/size depending on actual requirements.
 * **Supported algorithms**: JavaCard version number does not mean that all algorithms documented in the relevant API are available. Consult vendor documentation or [JCAlgTest](https://www.fi.muni.cz/%7Exsvenda/jcalgtest/) by [@petrs](https://github.com/petrs) to select a good candidate based on project needs.
 * **GlobalPlatform default keys** (or **test keys**, with the value `404142434445464748494A4B4C4D4E4F` or `40..4F` for short): only if you get default test keys (or otherwise known keys) shall you be able to load applications to the card. You **shall not be able to load your application to the card without the keys**. *Always* be sure to ask for test keys for sample cards! If a key diversification scheme is used, get a reference to the method (EMV and VISA2 are known) and source for the derivation data!
 * **Contact/Contactless interface**: for creating NFC applications you want to get a card with **dual interface** or even contactless-only. Pay attention to ISO 14443 ***A*** vs ***B***! Pick 14443-A if not sure.
 * **Proximity cards**: for opening doors, usually a different chip with a separate antenna is present on the card for this single purpose (especially for 125kHz). But a vendor can usually combine necessary physical access cards with a suitable JavaCard chip module. For Mifare Classic and DESFire emulation option is available with some chips.
 * **Common Criteria / FIPS / EMVCo validation**: most *serious* smart cards have some form of certification. CC EAL5+ and FIPS 140 level 3 being common for the JavaCard part. **Bigger is better** but keep in mind, that "the use of a validated cryptographic module in a computer or telecommunications system does not guarantee the security of the overall system." (excerpt from FIPS 140-2)
 * **GlobalPlatform lifecycle**: should be OP_READY, but keep in mind that certain pre-personalization steps (like changin physical characteristics of the chip) may only be done before this state and are usually proprietary. Keep this in mind when actually rolling out.
 * **SIM cards**: many if not all SIM (UICC) cards are JavaCard. Mapping guidelines exist, but SIM related functionality is usually independent of the programmable JavaCard part. SIM toolkit and similar packages must be available on the SIM.
 * **Guidance documentation**: this is the part that usually requires a) a NDA and probably b) a business contract. 

> [!IMPORTANT]
> See the [[Keys]] page for more information on Global Platform Secure Channel keys.

## Manufacturers
See also: [Java Card Forum](http://javacardforum.com/)

Known manufacturers of JavaCard compatible smart cards, in alphabetical order:

 * [Excelsecu](https://www.excelsecu.com)
 * [Feitian](https://www.ftsafe.com/)
 * [Giesecke & Devrient](https://www.gi-de.com/)
 * [IDEMIA](https://www.idemia.com/) _(ex Oberthur, Morpho)_
 * [Infineon](https://www.infineon.com/)
 * [NXP (JCOP)](https://www.nxp.com/) _(ex Athena)_
 * [STMicroelectronics](https://www.st.com)
 * [Thales](https://www.thalesgroup.com/en/markets/digital-identity-and-security) _(ex Gemalto, Axalto, Schlumberger)_

# Shopping List
Availability of various JavaCard-s for mere mortals is _**MUCH**_ better than it was when this guide was first created. GlobalPlatformPro works with virtually any JavaCard available on the free market today (or will work as soon as I get my hands on a new item), as long as you know the keys and other parameters.

- link
  - description
- link
  - description

> [!NOTE]
> There's a considerable number of different sellers on aliexpress, ebay and the likes, with various cards and different levels of services and technical support. Be sure to do your due diligence before!

## Shops that sell JavaCard-s
Also in small quantities. In alphabetical order:

 * [CardLogix](https://www.cardlogix.com) (US)
 * [CryptoShop](http://www.cryptoshop.com/) (AT)
 * [MoTechno](http://www.motechno.com/) (DE)
 * [SmartcardFocus](http://www.smartcardfocus.com/) (UK, US)
 * [SmartcardSource](http://www.smartcardsource.com/) (CA)

## Similar documents
 * OpenDNSSEC 2012 [HSM Buyers' Guide](https://wiki.opendnssec.org/display/DOCREF/HSM+Buyers%27+Guide)
   * Similar overview from 2010 ([PDF](http://www.opendnssec.org/wp-content/uploads/2011/01/A-Review-of-Hardware-Security-Modules-Fall-2010.pdf))

## Need help ?

Contact Martin @ [javacard.pro](https://javacard.pro)