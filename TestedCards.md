# Tested cards
> **NOTICE**: a JavaCard shall be listed here as "supported" if and only if:
> * It is available from some verified online shop, in small quantities (like 1, 3, 5 or 10)
> * Comes with default keys or otherwise known keys and OP_READY state
> * Has been verified as working for at least a "load-install-lock-uninstall-unlock" cycle

## G&D
### SmartCafe Expert 3.2 (JC 2.2.1, GP 2.1.1)
* http://www.smartcardfocus.com/shop/ilp/id~521/smartcafe-expert-3-2-72k/p/index.shtml
* http://www.smartcardfocus.com/shop/ilp/id~523/smartcafe-expert-3-2-144k-dual/p/index.shtml

notes:
* By default require EMV diversification (`gp -l -key-kdf emv`)

### SmartCafe Expert 6.0 (JC 3.0.1, GP 2.2)
* http://www.smartcardfocus.com/shop/ilp/id~684/smartcafe-expert-6-0-80k-dual-/p/index.shtml

notes:
* SCP03, with default keys being diversified by EMV (3DES) but resulting keys being AES-128
* Thus use `-key-kdf emv` to view the content of the card

## NXP (JCOP series)
* http://www.motechno.com/javacard3.0.html
* http://www.cryptoshop.com/products/smartcards/jcop-31-v2-4-1-72k.html
* http://www.cryptoshop.com/products/smartcards/j2a081-v2-4-1-jcop-21.html
* http://www.smartcardfocus.com/shop/ilp/id~685/j3a041-40k/p/index.shtml
* http://www.smartcardfocus.com/shop/ilp/id~688/j3d081-80k/p/index.shtml
* [JCOP v2.4.1 NXP J3A080 Dual Interface Card (10 pcs.) 110€](https://www.united-access.com/javacard)

## Gemalto
### IDCore 10
* http://www.cryptoshop.com/gemalto-idcore-10-gemalto-top-im-gx4.html

notes:
* Usual keying options is `-key <motherkey> -key-kdf visa2`

### IDCore 3010
 * http://www.cryptoshop.com/gemalto-top-dm-cc.html

### Feitian
* http://www.smartcardfocus.com/shop/ilp/id~711/javacos-a40-dual-interface-java-card-64k/p/index.shtml
* http://www.smartcardfocus.com/shop/ilp/id~712/javacos-a22-dual-interface-java-card-150k/p/index.shtml
* Most other cards and tokens

## Tested cards without a confirmed shop link
* Oberthur Cosmo v7 (JC 2.2.2/GP2.1.1)
* Athena IDProtect (JC 2.2.2/GP2.1.1)
* [Gemalto TOP IM FIPS CY2 £14.00](http://smartware2u.com/products/30-gemalto-top-im-fips-cy2.aspx)

## More information about different cards
 * http://www.fi.muni.cz/~xsvenda/jcsupport.html
