# Welcome to the RobotPiHEIG docs!

La clé privée ne doit pas être protégée par un mdp, car on ne veut pas avoir à l'entrer à chaque fois.

https://www.scottbrady91.com/OpenSSL/Creating-Elliptical-Curve-Keys-using-OpenSSL
````
# find your curve
openssl ecparam -list_curves

# generate a private key for a curve
openssl ecparam -name prime256v1 -genkey -noout -out private-key.pem

# generate corresponding public key
openssl ec -in private-key.pem -pubout -out public-key.pem

# optional: create a self-signed certificate
openssl req -new -x509 -key private-key.pem -out cert.pem -days 360
````
````
openssl ecparam -list_curves  
  secp224r1 : NIST/SECG curve over a 224 bit prime field 
  secp256k1 : SECG curve over a 256 bit prime field  
  secp384r1 : NIST/SECG curve over a 384 bit prime field  
  secp521r1 : NIST/SECG curve over a 521 bit prime field  
  prime256v1: X9.62/SECG curve over a 256 bit prime field  

[maude@localhost Server]$ openssl ciphers -v | grep 1.3 <br/>
TLS_AES_256_GCM_SHA384  TLSv1.3 Kx=any      Au=any  Enc=AESGCM(256) Mac=AEAD
TLS_CHACHA20_POLY1305_SHA256 TLSv1.3 Kx=any      Au=any  Enc=CHACHA20/POLY1305(256) Mac=AEAD
TLS_AES_128_GCM_SHA256  TLSv1.3 Kx=any      Au=any  Enc=AESGCM(128) Mac=AEAD
TLS_AES_128_CCM_SHA256  TLSv1.3 Kx=any      Au=any  Enc=AESCCM(128) Mac=AEAD
````

## Serveur
The functions SSL_CTX_set_ecdh_auto() and SSL_set_ecdh_auto() can be used to make a server always choose the most appropriate curve for a client.

## Client
Keystores de test
https://github.com/openjdk/jdk/tree/master/test/jdk/javax/net/ssl/etc

## Tests
https://github.com/drwetter/testssl.sh


Il est possible de tester uniquement notre serveur avec le client fourni par openSSL:
openssl s_client -connect ip:port

Ajout du certificat comme certif autorisé (pour le client - java):
keytool -import -v -trustcacerts -alias robotpi -file <path-to-srv>/Server/src/robotpi.pem -keystore cacerts -keypass changeit -storepass changeit

Tester si la cipher-suite choisie est disponible sur le PI: openssl ciphers -v | grep -i TLS_AES_256_GCM_SHA384