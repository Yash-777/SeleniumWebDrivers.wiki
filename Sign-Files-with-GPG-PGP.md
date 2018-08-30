#### Working with [PGP Signatures](https://central.sonatype.org/pages/working-with-pgp-signatures.html) <sup>[Maven basics](https://opensource.ncsa.illinois.edu/confluence/display/~lambert8/Maven)</sup>

> [How to config GPG and sign artifact with it](https://github.com/sevntu-checkstyle/dsm-maven-plugin/wiki/How-to-config-GPG-and-sign-artifact-with-it)

---

**Sign Files with GPG/PGP** « [GnuPG binary releases](https://www.gnupg.org/download/l)
<br />All files deployed need to be signed with GPG/PGP and a .asc file containing the signature must be included for each file. 
	Working with PGP Signatures « https://central.sonatype.org/pages/working-with-pgp-signatures.html

```cmd
C:\Users\yashwanth.m>gpg --version
gpg (GnuPG) 2.2.8
libgcrypt 1.8.3
Copyright (C) 2018 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Home: C:/Users/yashwanth.m/AppData/Roaming/gnupg
Supported algorithms:
Pubkey: RSA, ELG, DSA, ECDH, ECDSA, EDDSA
Cipher: IDEA, 3DES, CAST5, BLOWFISH, AES, AES192, AES256, TWOFISH,
        CAMELLIA128, CAMELLIA192, CAMELLIA256
Hash: SHA1, RIPEMD160, SHA256, SHA384, SHA512, SHA224
Compression: Uncompressed, ZIP, ZLIB, BZIP2
```

Generating a Key Pair «
A key pair allows you to sign artifacts with GPG and users can subsequently validate that artifacts have been signed by you. You can generate a key with
	
```
C:\Users\yashwanth.m>gpg --gen-key
gpg (GnuPG) 2.2.8; Copyright (C) 2018 Free Software Foundation, Inc.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Note: Use "gpg --full-generate-key" for a full featured key generation dialog.

GnuPG needs to construct a user ID to identify your key.

Real name: Yashwanth
Email address: yashwanth.merugu@gmail.com
You selected this USER-ID:
	"Yashwanth <yashwanth.merugu@gmail.com>"

Change (N)ame, (E)mail, or (O)kay/(Q)uit? o

<< Enter your-jira-pwd to passphrase for gpg key>>

We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
gpg: key ADFF18D60ABF0188 marked as ultimately trusted
gpg: directory 'C:/Users/yashwanth.m/AppData/Roaming/gnupg/openpgp-revocs.d' created
gpg: revocation certificate stored as 'C:/Users/yashwanth.m/AppData/Roaming/gnupg/openpgp-revocs.d\3C6DB3525DD164CC66B4BA9CADFF18D60ABF0188.rev'
public and secret key created and signed.

pub   rsa2048 2018-08-29 [SC] [expires: 2020-08-28]
	  3C6DB3525DD164CC66B4BA9CADFF18D60ABF0188
uid                      Yashwanth <yashwanth.merugu@gmail.com>
sub   rsa2048 2018-08-29 [E] [expires: 2020-08-28]
```

> gpg: key **ADFF18D60ABF0188** marked as ultimately trusted

Distributing Your Public Key

```cmd
C:\Users\yashwanth.m>gpg --keyserver hkp://pool.sks-keyservers.net --send-keys ADFF18D60ABF0188
gpg: sending key ADFF18D60ABF0188 to hkp://pool.sks-keyservers.net

C:\Users\yashwanth.m>gpg --keyserver hkp://pool.sks-keyservers.net --recv-keys ADFF18D60ABF0188
gpg: key ADFF18D60ABF0188: "Yashwanth <yashwanth.merugu@gmail.com>" not changed
gpg: Total number processed: 1
gpg:              unchanged: 1

C:\Users\yashwanth.m>gpg --keyserver hkp://keyserver.ubuntu.com --send-keys ADFF18D60ABF0188
gpg: sending key ADFF18D60ABF0188 to hkp://keyserver.ubuntu.com

C:\Users\yashwanth.m>gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys ADFF18D60ABF0188
gpg: key ADFF18D60ABF0188: "Yashwanth <yashwanth.merugu@gmail.com>" not changed
gpg: Total number processed: 1
gpg:              unchanged: 1
```

```
C:\Users\yashwanth.m>gpg --full-generate-key
gpg (GnuPG) 2.2.8; Copyright (C) 2018 Free Software Foundation, Inc.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Please select what kind of key you want:
   (1) RSA and RSA (default)
   (2) DSA and Elgamal
   (3) DSA (sign only)
   (4) RSA (sign only)
Your selection? 1
RSA keys may be between 1024 and 4096 bits long.
What keysize do you want? (2048) 2048
Requested keysize is 2048 bits
Please specify how long the key should be valid.
         0 = key does not expire
      <n>  = key expires in n days
      <n>w = key expires in n weeks
      <n>m = key expires in n months
      <n>y = key expires in n years
Key is valid for? (0) 10m
Key expires at 06/25/19 18:55:29 India Standard Time
Is this correct? (y/N) y

GnuPG needs to construct a user ID to identify your key.

Real name: Yashwanth Merugu
Email address: yashwanth.merugu@gmail.com
Comment: GPG Secrect key data.
You selected this USER-ID:
    "Yashwanth Merugu (GPG Secrect key data.) <yashwanth.merugu@gmail.com>"

Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? n
Real name: Yashwanth
You selected this USER-ID:
    "Yashwanth (GPG Secrect key data.) <yashwanth.merugu@gmail.com>"

Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? o
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
gpg: key 5CCCC5D3EC5FFA5B marked as ultimately trusted
gpg: revocation certificate stored as 'C:/Users/yashwanth.m/AppData/Roaming/gnupg/openpgp-revocs.d\B419B32BFD806D4FD76687035CCCC5D3EC5FFA5B.rev'
public and secret key created and signed.

pub   rsa2048 2018-08-29 [SC] [expires: 2019-06-25]
      B419B32BFD806D4FD76687035CCCC5D3EC5FFA5B
uid                      Yashwanth (GPG Secrect key data.) <yashwanth.merugu@gmail.com>
sub   rsa2048 2018-08-29 [E] [expires: 2019-06-25]
```

> gpg: key **5CCCC5D3EC5FFA5B** marked as ultimately trusted

Distributing Your Public Key

```cmd
C:\Users\yashwanth.m>gpg --keyserver hkp://pool.sks-keyservers.net --send-keys 5CCCC5D3EC5FFA5B
gpg: sending key 5CCCC5D3EC5FFA5B to hkp://pool.sks-keyservers.net

C:\Users\yashwanth.m>gpg --keyserver hkp://pool.sks-keyservers.net --recv-keys 5CCCC5D3EC5FFA5B
gpg: key 5CCCC5D3EC5FFA5B: "Yashwanth (GPG Secrect key data.) <yashwanth.merugu@gmail.com>" not changed
gpg: Total number processed: 1
gpg:              unchanged: 1
```

---

> The passphrase is an extra level of protection.

Listing Keys «
Once key pair is generated, we can list them along with any other keys installed:
```cmd
C:\Users\yashwanth.m>gpg --list-keys
C:/Users/yashwanth.m/AppData/Roaming/gnupg/pubring.kbx
-------------------------------------------------------------
pub   rsa2048 2018-08-29 [SC] [expires: 2020-08-28]
      3C6DB3525DD164CC66B4BA9CADFF18D60ABF0188
uid           [ultimate] Yashwanth <yashwanth.merugu@gmail.com>
sub   rsa2048 2018-08-29 [E] [expires: 2020-08-28]
```

The line starting with **pub** shows the the keyid (rsa2048), and the creation date (2018-08-29) of the public key.

Signing a File «
To create an ASCII formatted signature for any file, run the following gpg command:
```cmd
C:\Users\yashwanth.m>gpg -ab E:/Browser.java

C:\Users\yashwanth.m>gpg --verify E:/Browser.java.asc
gpg: assuming signed data in 'E:/Browser.java'
gpg: Signature made 08/29/18 18:31:35 India Standard Time
gpg:                using RSA key 3C6DB3525DD164CC66B4BA9CADFF18D60ABF0188
gpg: Good signature from "Yashwanth <yashwanth.merugu@gmail.com>" [ultimate]
```


Distributing Your Public Key «

```
C:\Users\yashwanth.m\AppData\Roaming\gnupg\private-keys-v1.d\
```

https://github.com/rvm/rvm/issues/3544
```
C:\Users\yashwanth.m>gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
gpg: key 3804BB82D39DC0E3: 98 signatures not checked due to missing keys
gpg: key 3804BB82D39DC0E3: public key "Michal Papis (RVM signing) <mpapis@gmail.com>" imported
gpg: marginals needed: 3  completes needed: 1  trust model: pgp
gpg: depth: 0  valid:   2  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 2u
gpg: next trustdb check due at 2019-06-25
gpg: Total number processed: 1
gpg:               imported: 1
```

----

 * [GPG Configuration files](https://www.gnupg.org/documentation/manuals/gnupg/GPG-Configuration.html)