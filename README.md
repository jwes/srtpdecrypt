# srtpdecrypt

Decrypts SRTP Audio streams from .pcap files when given the key material. Audio codecs G.711, G.722, SILK/8000 and SILK/16000 are supported.

The crypto suites AES_CM_128_HMAC_SHA1_80 (40 character key) and AES_256_CM_HMAC_SHA1_80 (64 character key) are supported; the suite is detected automatically from the key length. The MKI and authentication tag lengths can be supplied as optional arguments (default: no MKI, 10 byte HMAC_SHA1_80 tag).

For details see the How_to_compile.txt and How_to_decrypt.txt files. 

For dependencies and limitations see the Wiki from this srtpdecrypt repository.

Please send questions and feedback to jacquy@posteo.de.
