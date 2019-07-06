This page shows the regular expressions used when creating items in this archive.

By using the first expression, all the components of a copied string can be matched. The second expression is used to replace the structure of the string copied above to transform the string into an item of table.

`(.*)\nサイズ:(.*)\s(G|M)B\s\((.*)\sバイト\)\nディスク上のサイズ:(.*)\s(G|M)B\s*.\((.*)\sバイト\)\nMD5:(.*)\nSHA1:(.*)\n(https?.+/((\d{1,2}\.){3}\d{1,2})/([a-zA-Z_]+)/(\d{4})(\d{2})(\d{2})\d{6}/.+)`

`|Flyme $11$13|$1|$14/$15/$16|$2GB ($4 Bytes)|$5GB ($7 Bytes)|$8|$9|<$10>|`
