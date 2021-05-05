Welcome to the RobotPiHEIG docs!

La clé privée ne doit pas être protégée par un mdp, car on ne veut pas avoir à l'entrer à chaque fois.

openssl req -x509 -sha384 -nodes -days 3650 -newkey rsa:4096 -keyout private.key -out certificate.crt
no/des=My public key does not need to be protected with a password

openssl ecparam -list_curves  <br/>
  secp224r1 : NIST/SECG curve over a 224 bit prime field  <br/>
  secp256k1 : SECG curve over a 256 bit prime field  <br/>
  secp384r1 : NIST/SECG curve over a 384 bit prime field  <br/>
  secp521r1 : NIST/SECG curve over a 521 bit prime field  <br/>
  prime256v1: X9.62/SECG curve over a 256 bit prime field  <br/>

[maude@localhost Server]$ openssl ciphers -v | grep 1.3 <br/>
TLS_AES_256_GCM_SHA384  TLSv1.3 Kx=any      Au=any  Enc=AESGCM(256) Mac=AEAD<br/>
TLS_CHACHA20_POLY1305_SHA256 TLSv1.3 Kx=any      Au=any  Enc=CHACHA20/POLY1305(256) Mac=AEAD<br/>
TLS_AES_128_GCM_SHA256  TLSv1.3 Kx=any      Au=any  Enc=AESGCM(128) Mac=AEAD<br/>
TLS_AES_128_CCM_SHA256  TLSv1.3 Kx=any      Au=any  Enc=AESCCM(128) Mac=AEAD<br/>

