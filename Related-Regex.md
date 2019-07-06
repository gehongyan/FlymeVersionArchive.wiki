This page shows the regular expressions used when creating items in this archive.

In this archive, all the contents are collected based on [Flyme Update Archives - ReaMEIZU](https://reameizu.com/category/flyme-update/) and [Flyme 系统更新](https://www.flyme.cn/firmware.html).

A Flyme Update Info block can be found as a style of:
```
Meizu 15 Plus
サイズ:1.63 GB (1,751,270,236 バイト)
ディスク上のサイズ:1.63 GB (1,751,318,528 バイト)
MD5:612cbcaa89800abb32cb415f924aaefd
SHA1:16058013c1d2bb82411aed04780ca552b4fd2299
http://dl-res.flymeos.com/Firmware/Flyme/15_Plus/7.0.3.1/intl/20180720142208/924aaefd/update.zip
```
By using the first expression, all the components of a copied string can be matched. The second expression is used to replace the structure of the string copied above to transform the string into an item of tables.

`(.*)\nサイズ:(.*)\s(G|M)B\s\((.*)\sバイト\)\nディスク上のサイズ:(.*)\s(G|M)B\s*.\((.*)\sバイト\)\nMD5:(.*)\nSHA1:(.*)\n(https?.+/((\d{1,2}\.){3}\d{1,2})/([a-zA-Z_]+)/(\d{4})(\d{2})(\d{2})\d{6}/.+)`

`|Flyme $11$13|$1|$14/$15/$16|$2GB ($4 Bytes)|$5GB ($7 Bytes)|$8|$9|<$10>|`

After transformed, the string is changed into:

`|Flyme 7.0.3.1intl|Meizu 15 Plus|2018/07/20|1.63GB (1,751,270,236 Bytes)|1.63GB (1,751,318,528 Bytes)|612cbcaa89800abb32cb415f924aaefd|16058013c1d2bb82411aed04780ca552b4fd2299|<http://dl-res.flymeos.com/Firmware/Flyme/15_Plus/7.0.3.1/intl/20180720142208/924aaefd/update.zip>|`

By editing the improper information, the string could be inserted into the tables.
