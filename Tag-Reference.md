# Tag Reference

Complete reference of all Hackvertor tags organized by category.

## Encoding Tags

Tags for encoding data into various formats.

### Base Encoding

| Tag | Description | Example |
|-----|-------------|---------|
| `base64` | Base64 encode | `<@base64>Hello</@base64>` → `SGVsbG8=` |
| `base64url` | URL-safe Base64 | `<@base64url>Hello!</@base64url>` → `SGVsbG8h` |
| `base32` | Base32 encode | `<@base32>Hello</@base32>` → `JBSWY3DP` |
| `base58` | Base58 encode | `<@base58>Hello</@base58>` → `9Ajdvzr` |

### URL Encoding

| Tag | Description | Example |
|-----|-------------|---------|
| `urlencode` | Standard URL encode | `<@urlencode>Hello World!</@urlencode>` → `Hello+World%21` |
| `urlencode_all` | Encode all characters | `<@urlencode_all>ABC</@urlencode_all>` → `%41%42%43` |
| `urlencode_not_plus` | URL encode without + for spaces | `<@urlencode_not_plus>a b</@urlencode_not_plus>` → `a%20b` |
| `burp_urlencode` | Burp-style URL encode | `<@burp_urlencode>test</@burp_urlencode>` |

### HTML Encoding

| Tag | Description | Example |
|-----|-------------|---------|
| `html_entities` | HTML entity encode | `<@html_entities><script></@html_entities>` → `&lt;script&gt;` |
| `html5_entities` | HTML5 named entities | `<@html5_entities>text</@html5_entities>` |
| `hex_entities` | Hex HTML entities | `<@hex_entities>ABC</@hex_entities>` → `&#x41;&#x42;&#x43;` |
| `dec_entities` | Decimal HTML entities | `<@dec_entities>ABC</@dec_entities>` → `&#65;&#66;&#67;` |

### Hex Encoding

| Tag | Description | Example |
|-----|-------------|---------|
| `hex` | Hex encode | `<@hex>ABC</@hex>` → `414243` |
| `ascii2hex` | ASCII to hex with optional separator | `<@ascii2hex(' ')>ABC</@ascii2hex>` → `41 42 43` |
| `sql_hex` | SQL hex format | `<@sql_hex>test</@sql_hex>` |

### Escape Sequences

| Tag | Description | Example |
|-----|-------------|---------|
| `hex_escapes` | \xNN format | `<@hex_escapes>A</@hex_escapes>` → `\x41` |
| `unicode_escapes` | \uNNNN format | `<@unicode_escapes>A</@unicode_escapes>` → `\u0041` |
| `octal_escapes` | \NNN format | `<@octal_escapes>A</@octal_escapes>` → `\101` |
| `css_escapes` | CSS \NNNNNN format | `<@css_escapes>A</@css_escapes>` → `\000041` |

### Other Encoding

| Tag | Description | Example |
|-----|-------------|---------|
| `utf7` | UTF-7 encode with exclusion pattern | `<@utf7('[A-Za-z0-9]')>Hello!</@utf7>` → `Hello+ACE-` |
| `quoted_printable` | Quoted-printable encode | `<@quoted_printable>test=</@quoted_printable>` |
| `js_string` | JavaScript string escape | `<@js_string>Hello"World</@js_string>` → `Hello\"World` |
| `json_escape` | JSON string escape | `<@json_escape>Hello"World</@json_escape>` → `Hello\"World` |
| `json_string_escape` | JSON string escape (alias) | `<@json_string_escape>Hello"World</@json_string_escape>` → `Hello\"World` |
| `to_charcode` | Character codes | `<@to_charcode>ABC</@to_charcode>` |
| `php_chr` | PHP chr() format | `<@php_chr>test</@php_chr>` |
| `php_non_alpha` | PHP non-alphanumeric | `<@php_non_alpha>code</@php_non_alpha>` |
| `powershell_encode` | PowerShell encoding | `<@powershell_encode>command</@powershell_encode>` |

---

## Decoding Tags

Tags for decoding data back to original format. Most start with `d_`.

### Base Decoding

| Tag | Description | Example |
|-----|-------------|---------|
| `d_base64` | Base64 decode | `<@d_base64>SGVsbG8=</@d_base64>` → `Hello` |
| `d_base64url` | URL-safe Base64 decode | `<@d_base64url>SGVsbG8h</@d_base64url>` → `Hello!` |
| `d_base32` | Base32 decode | `<@d_base32>JBSWY3DP</@d_base32>` → `Hello` |
| `d_base58` | Base58 decode | `<@d_base58>9Ajdvzr</@d_base58>` → `Hello` |

### URL/HTML Decoding

| Tag | Description | Example |
|-----|-------------|---------|
| `d_url` | URL decode | `<@d_url>Hello%20World</@d_url>` → `Hello World` |
| `d_html_entities` | HTML entity decode | `<@d_html_entities>&lt;script&gt;</@d_html_entities>` → `<script>` |
| `d_html5_entities` | HTML5 entity decode | `<@d_html5_entities>&copy;</@d_html5_entities>` |

### Other Decoding

| Tag | Description | Example |
|-----|-------------|---------|
| `d_utf7` | UTF-7 decode | `<@d_utf7>+AKM-</@d_utf7>` → `£` |
| `d_js_string` | JavaScript string unescape | `<@d_js_string>Hello\"World</@d_js_string>` |
| `json_unescape` | JSON string unescape | `<@json_unescape>Hello\"World</@json_unescape>` |
| `d_css_escapes` | CSS unescape | `<@d_css_escapes>\000041</@d_css_escapes>` → `A` |
| `d_octal_escapes` | Octal unescape | `<@d_octal_escapes>\101</@d_octal_escapes>` → `A` |
| `hex2ascii` | Hex to ASCII | `<@hex2ascii>414243</@hex2ascii>` → `ABC` |
| `d_quoted_printable` | Quoted-printable decode | `<@d_quoted_printable>=3D</@d_quoted_printable>` |

### Auto Decode

| Tag | Description |
|-----|-------------|
| `auto_decode` | Automatically detect and decode |
| `auto_decode_no_decrypt` | Auto decode without decryption attempts |

---

## Hash Tags

Cryptographic hash functions.

### MD Family

| Tag | Description | Example |
|-----|-------------|---------|
| `md2` | MD2 hash | `<@md2>test</@md2>` |
| `md4` | MD4 hash | `<@md4>test</@md4>` |
| `md5` | MD5 hash | `<@md5>test</@md5>` → `098f6bcd4621d373cade4e832627b4f6` |

### SHA Family

| Tag | Description | Example |
|-----|-------------|---------|
| `sha1` | SHA-1 hash | `<@sha1>test</@sha1>` → `a94a8fe5ccb19ba61c4c0873d391e987982fbbd3` |
| `sha224` | SHA-224 hash | `<@sha224>test</@sha224>` |
| `sha256` | SHA-256 hash | `<@sha256>test</@sha256>` |
| `sha384` | SHA-384 hash | `<@sha384>test</@sha384>` |
| `sha512` | SHA-512 hash | `<@sha512>test</@sha512>` |

### SHA-3 Family

| Tag | Description |
|-----|-------------|
| `sha3` | SHA-3 default |
| `sha3_224` | SHA3-224 |
| `sha3_256` | SHA3-256 |
| `sha3_384` | SHA3-384 |
| `sha3_512` | SHA3-512 |

### Other Hashes

| Tag | Description |
|-----|-------------|
| `ripemd128` | RIPEMD-128 |
| `ripemd160` | RIPEMD-160 |
| `ripemd256` | RIPEMD-256 |
| `ripemd320` | RIPEMD-320 |
| `whirlpool` | Whirlpool hash |
| `tiger` | Tiger hash |
| `gost3411` | GOST 34.11 |
| `sm3` | SM3 hash |

### Skein Family

Multiple variants available: `skein_256_128`, `skein_256_160`, `skein_256_224`, `skein_256_256`, `skein_512_128`, `skein_512_160`, `skein_512_224`, `skein_512_256`, `skein_512_384`, `skein_512_512`, `skein_1024_384`, `skein_1024_512`, `skein_1024_1024`

---

## HMAC Tags

Hash-based Message Authentication Codes.

| Tag | Arguments | Example |
|-----|-----------|---------|
| `hmac_md5` | secret | `<@hmac_md5('key')>message</@hmac_md5>` |
| `hmac_sha1` | secret | `<@hmac_sha1('key')>message</@hmac_sha1>` |
| `hmac_sha224` | secret | `<@hmac_sha224('key')>message</@hmac_sha224>` |
| `hmac_sha256` | secret | `<@hmac_sha256('key')>message</@hmac_sha256>` |
| `hmac_sha384` | secret | `<@hmac_sha384('key')>message</@hmac_sha384>` |
| `hmac_sha512` | secret | `<@hmac_sha512('key')>message</@hmac_sha512>` |

---

## Encryption Tags

### AES

| Tag | Arguments | Description |
|-----|-----------|-------------|
| `aes_encrypt` | key, transformation, IV | AES encryption |
| `aes_decrypt` | key, transformation, IV | AES decryption |

Example:
```
<@aes_encrypt('16bytesecretkey!','AES/CBC/PKCS5Padding','16bytesiv1234567')>plaintext</@aes_encrypt>
```

### XOR

| Tag | Arguments | Description |
|-----|-----------|-------------|
| `xor` | key | XOR with key |
| `xor_decrypt` | key | XOR decrypt (same as xor) |
| `xor_getkey` | known plaintext | Attempt to recover XOR key |

### Classical Ciphers

| Tag | Arguments | Description | Example |
|-----|-----------|-------------|---------|
| `rotN` | rotation | Caesar cipher | `<@rotN(13)>Hello</@rotN>` → `Uryyb` |
| `rotN_bruteforce` | - | Try all rotations | `<@rotN_bruteforce>Uryyb</@rotN_bruteforce>` |
| `atbash_encrypt` | - | Atbash cipher | `<@atbash_encrypt>hello</@atbash_encrypt>` → `svool` |
| `atbash_decrypt` | - | Atbash decrypt | `<@atbash_decrypt>svool</@atbash_decrypt>` → `hello` |
| `substitution_encrypt` | alphabet | Substitution cipher | |
| `substitution_decrypt` | alphabet | Substitution decrypt | |
| `affine_encrypt` | a, b | Affine cipher | |
| `affine_decrypt` | a, b | Affine decrypt | |
| `rail_fence_encrypt` | rails | Rail fence cipher | |
| `rail_fence_decrypt` | rails | Rail fence decrypt | |

### Cryptanalysis

| Tag | Description |
|-----|-------------|
| `is_like_english` | Score how English-like text is |
| `index_of_coincidence` | Calculate IoC |
| `guess_key_length` | Estimate key length for Vigenère |

---

## String Tags

String manipulation functions.

### Case Conversion

| Tag | Description | Example |
|-----|-------------|---------|
| `uppercase` | Convert to uppercase | `<@uppercase>hello</@uppercase>` → `HELLO` |
| `lowercase` | Convert to lowercase | `<@lowercase>HELLO</@lowercase>` → `hello` |
| `capitalise` | Capitalize first letter | `<@capitalise>hello world</@capitalise>` → `Hello world` |
| `uncapitalise` | Lowercase first letter | `<@uncapitalise>Hello</@uncapitalise>` → `hello` |

### String Operations

| Tag | Arguments | Description | Example |
|-----|-----------|-------------|---------|
| `reverse` | - | Reverse string | `<@reverse>Hello</@reverse>` → `olleH` |
| `length` | - | String length | `<@length>Hello</@length>` → `5` |
| `substring` | start, length | Extract substring | `<@substring(0,5)>Hello World</@substring>` → `Hello` |
| `replace` | search, replace | Replace text | `<@replace('o','0')>Hello</@replace>` → `Hell0` |
| `regex_replace` | pattern, replace | Regex replace | `<@regex_replace('[0-9]','X')>abc123</@regex_replace>` → `abcXXX` |
| `find` | pattern | Find matches | `<@find('[0-9]+')>abc123def</@find>` |
| `repeat` | count | Repeat string | `<@repeat(3)>A</@repeat>` → `AAA` |
| `unique` | - | Remove duplicates | `<@unique>aabbcc</@unique>` |
| `split_join` | split, join | Split and rejoin | `<@split_join(',','-')>a,b,c</@split_join>` → `a-b-c` |
| `from_charcode` | - | Char codes to string | `<@from_charcode>65,66,67</@from_charcode>` → `ABC` |
| `pretty_json` | - | Format JSON with indentation | `<@pretty_json>{"a":1}</@pretty_json>` |
| `json2form` | - | Convert JSON to form data | `<@json2form>{"a":"1","b":"2"}</@json2form>` → `a=1&b=2` |

### Whitespace

| Tag | Arguments | Description |
|-----|-----------|-------------|
| `space` | count | Generate spaces |
| `newline` | count | Generate newlines |
| `remove_output` | - | Remove tag output |

---

## Conversion Tags

Number base and format conversions.

### Number Base Conversion

| Tag | Arguments | Description | Example |
|-----|-----------|-------------|---------|
| `dec2hex` | regex pattern | Decimal to hex | `<@dec2hex('(\\d+)')>255</@dec2hex>` → `ff` |
| `dec2oct` | regex pattern | Decimal to octal | `<@dec2oct('(\\d+)')>8</@dec2oct>` → `10` |
| `dec2bin` | regex pattern | Decimal to binary | `<@dec2bin('(\\d+)')>10</@dec2bin>` → `1010` |
| `hex2dec` | regex pattern | Hex to decimal | `<@hex2dec('([a-f0-9]+)')>ff</@hex2dec>` → `255` |
| `oct2dec` | regex pattern | Octal to decimal | `<@oct2dec('([0-7]+)')>10</@oct2dec>` → `8` |
| `bin2dec` | regex pattern | Binary to decimal | `<@bin2dec('([01]+)')>1010</@bin2dec>` → `10` |
| `convert_base` | from, to, regex | General base conversion | |

### ASCII/Binary Conversion

| Tag | Description |
|-----|-------------|
| `ascii2bin` | ASCII to binary |
| `bin2ascii` | Binary to ASCII |
| `ascii2reverse_hex` | ASCII to reverse hex |
| `chunked_dec2hex` | Chunked decimal to hex |

---

## Math Tags

Mathematical operations and random generation.

### Range and Arithmetic

| Tag | Arguments | Description | Example |
|-----|-----------|-------------|---------|
| `range` | start, end, step | Generate range | `<@range(1,5,1)></@range>` → `1,2,3,4,5` |
| `total` | - | Sum numbers | `<@total>1,2,3</@total>` |
| `arithmetic` | value, op, sep | Apply operation | `<@arithmetic(10,'+',',')>5,10</@arithmetic>` |
| `zeropad` | separator, width | Zero-pad numbers | `<@zeropad(',',5)>42</@zeropad>` → `00042` |

### Random Generation

| Tag | Arguments | Description |
|-----|-----------|-------------|
| `random` | chars, length, unique | Custom random string |
| `random_num` | length | Random numbers |
| `random_hex` | length | Random lowercase hex |
| `random_hex_mixed` | length | Random mixed-case hex |
| `random_alpha_lower` | length | Random lowercase letters |
| `random_alpha_upper` | length | Random uppercase letters |
| `random_alpha_mixed` | length | Random mixed-case letters |
| `random_alphanum_lower` | length | Random lowercase alphanumeric |
| `random_alphanum_upper` | length | Random uppercase alphanumeric |
| `random_alphanum_mixed` | length | Random mixed alphanumeric |
| `random_unicode` | length | Random Unicode characters |
| `uuid` | - | Generate UUID |

---

## Compression Tags

Data compression and decompression.

| Tag | Arguments | Description |
|-----|-----------|-------------|
| `gzip_compress` | - | Gzip compression |
| `gzip_decompress` | - | Gzip decompression |
| `deflate_compress` | mode | Deflate (dynamic/fixed/store) |
| `deflate_decompress` | - | Deflate decompression |
| `bzip2_compress` | - | Bzip2 compression |
| `bzip2_decompress` | - | Bzip2 decompression |
| `brotli_decompress` | - | Brotli decompression |
| `zlib` | - | Zlib compression |
| `zlib_compress` | - | Zlib compression |
| `zipfile` | filename | Create ZIP archive | `<@zipfile('test.txt')>content</@zipfile>` |

---

## JWT Tags

JSON Web Token operations.

| Tag | Arguments | Description |
|-----|-----------|-------------|
| `jwt` | algorithm, secret | Create JWT |
| `jwt_get_payload` | - | Extract JWT payload |
| `jwt_get_header` | - | Extract JWT header |
| `jwt_verify` | secret | Verify JWT signature |

### JWT Example

```
<@jwt('HS256','my-secret-key')>{"sub":"user123","iat":1234567890}</@jwt>
```

Supported algorithms: `HS256`, `HS384`, `HS512`, `NONE`

---

## Variable Tags

Store and retrieve values.

| Tag | Arguments | Description |
|-----|-----------|-------------|
| `set_variableN` | persistent | Store value (N = 1,2,3...) |
| `get_variableN` | - | Retrieve value |
| `increment_var` | name | Auto-increment variable |
| `decrement_var` | name | Auto-decrement variable |

### Context Variables

| Tag | Arguments | Description |
|-----|-----------|-------------|
| `context_request` | - | Get full request |
| `context_body` | - | Get request body (tags inside the body are converted, v2.2.51) |
| `context_url` | component | URL parts ($protocol, $host, $path, $query, $port) |
| `context_header` | name | Get header value |
| `context_param` | name | Get parameter value |

---

## Conditional Tags

Conditional logic in transformations.

| Tag | Arguments | Description |
|-----|-----------|-------------|
| `if_regex` | pattern, true_val, false_val | If regex matches |
| `if_not_regex` | pattern, true_val, false_val | If regex doesn't match |

---

## Condition Tags

Predicates for tag expressions, added in v2.2.65. See [Tag Syntax](Tag-Syntax) for the full expression rules.

| Tag | Arguments | Description |
|-----|-----------|-------------|
| `check` | tag name, exec key | Runs the named built-in or custom tag against the input and returns `true` or `false` |
| `isJson` | none | True when the input is a JSON object or array |
| `isNumeric` | none | True when the input is a decimal number, with an optional sign, fraction and exponent |

Combine checks with `&&` and `||`, and negate them with `!`:

```
<@check(isJson,'exec_key')>{"a":1}</@check> && <@base64>foo</@base64>
→ Zm9v

<@isNumeric>-1.5</@isNumeric>
→ true
```

`check` needs the code execution key because the tag it runs may be a custom tag. Operators are only treated as operators when a `check` tag is present, so payloads that contain `&&` or `!` as text are unaffected.

---

## Date/Time Tags

| Tag | Arguments | Description |
|-----|-----------|-------------|
| `timestamp` | - | Current Unix timestamp |
| `date` | format, timezone | Formatted date |
| `totp` | secret, digits, period, algorithm | Generate TOTP code |

Example:
```
<@totp('JBSWY3DPEHPK3PXP',6,30,'SHA1')></@totp>
```

---

## Network Tags

| Tag | Arguments | Description |
|-----|-----------|-------------|
| `ip` | format | Generate/format IP addresses |

---

## Fake Data Tags

Generate fake data using various providers. All accept an optional locale argument (e.g., `en-GB`).

Available providers: `address`, `ancient`, `animal`, `app`, `artist`, `avatar`, `aviation`, `book`, `bool`, `business`, `code`, `color`, `commerce`, `company`, `crypto`, `currency`, `date`, `demographic`, `educator`, `file`, `finance`, `food`, `hacker`, `idNumber`, `internet`, `job`, `lorem`, `military`, `music`, `name`, `nation`, `numerology`, `painting`, `person`, `phone`, `shakespeare`, `team`, `university`, `weather`

Example:
```
<@fake_name('en-US')></@fake_name>
<@fake_email></@fake_email>
```

---

## Language Tags

Execute code in various languages. Requires code execution key.

| Tag | Arguments | Description |
|-----|-----------|-------------|
| `python` | exec_key | Execute Python (Jython) |
| `javascript` | exec_key | Execute JavaScript (GraalVM) |
| `java` | exec_key | Execute Java (BeanShell) |
| `groovy` | exec_key | Execute Groovy |
| `ai` | prompt, exec_key | AI-powered transformation |

---

## System Tags

System operations. Requires code execution key.

| Tag | Arguments | Description |
|-----|-----------|-------------|
| `read_url` | exec_key | Fetch URL content |
| `read_file` | filepath, charset, enabled, exec_key | Read file from disk (charset defaults to ISO-8859-1 since v2.2.45, so binary files survive unchanged) |
| `system` | cmd, enabled, exec_key | Execute system command |

---

## XSS Tags

XSS payload generation helpers.

| Tag | Description |
|-----|-------------|
| `behavior` | IE behavior payload |
| `css_expression` | CSS expression payload |
| `datasrc` | Data source payload |
| `eval_fromcharcode` | eval(String.fromCharCode(...)) |
| `iframe_data_url` | iframe with data URL |
| `iframe_src_doc` | iframe srcdoc |
| `script_data` | Script with data |
| `uppercase_script` | Uppercase script tag |
| `template_eval` | Template literal eval |
| `throw_eval` | throw-based eval |

---

## Charset Tags

Character set conversion. Available charsets include all Java-supported character sets:

- UTF-8, UTF-16, UTF-16BE, UTF-16LE
- ISO-8859-1 through ISO-8859-15
- Windows-1250 through Windows-1258
- And many more...

Example:
```
<@charset_UTF-16>Hello</@charset_UTF-16>
```
