
# Overview
DVault was designed to make protecting (encrypting) files and directories simple and secure.

When protecting a file DVault uses the terms 'lock' and 'unlock' to indicate the process of protecting (locking) a file and opening (unlocking) a file.

When you lock a file or directory with DVault it creates a single self contained 'vault' file.

DVault uses a passphrase to protected files, however you only need your passphrase when opening a vault.

DVault works as a simple interactive command line tool but is also designed to be called by other scripts.

DVault supports Linux, Mac OSX and Windows.
</br>
</br>


 > TECHNICAL GIBBERISH 
 >
 > For those interested, the gory technical details about RSA an AES are covered [below](#Technical-details).
 
 </br>
 </br>
 


## Locking a file
When you lock a file with DVault the original file is deleted and replaced with a new `.vault` file.

e.g.
important.txt becomes important.txt.vault.

When you unlock a file the vault is deleted and your original file is restored.

e.g.
important.txt.vault becomes important.txt

### Initialise DVault

After installing DVault you need to run a one time initialisation process:
```
dvault init
 > Enter passphrase:
 > Confirm passphrase:
 > Generating keys, this make take a couple of minutes.
 > Keys save to ~/.dvault
```

### Lock the file
To lock a file:
 
```
dvault lock important.txt
 > Stored and locked in important.txt.vault.
 ```

### Unlock the file

```
dvault unlock important.txt.vault
 > Passphrase:
 > Unlocked to important.txt
```

As a `.vault` file contains the original keys the vault can be copied to any machine and provided you know the passphrase you can always unlock the file.


## Send a vault to a friend
If you want to send an vault to a friend you can create a vault using a single use passphrase which you can share with a friend.

```
dvault share important.txt
  > Looks like you are going to share a vault with a friend.
  > When prompted enter a passphrase that you can give to your friend.
  > **** DO NOT USE YOUR NORMAL DVAULT PASSPHRASE ****
  > Enter passphrase:
  > Confirm passphrase:
  > Stored and locked in important.txt.vault
  > 
  > Call your friend and given them the passphase or send it to them via
  > some other secure means. 
  > **** DO NOT EMAIL OR TWEET THE PASSPHRASE ****
  > Email 'imporantant.txt.vault to your friend'
  > 
  > You may also want to send them the following instruction.
  > 
  > Please find the attached .vault file which contains the documents discussed.
  > To unlock the vault you will need to download and install DVault from
  > https://github.com/bsutton/dvault/wiki/Shared-Vault
  > The above link also contains instructions on how to unlock the vault.
  > I will ring with the required passphrase shortly.
```

# Installing DVault

There are a couple of ways you can install DVault:

DVault is written in dart so if you have dart installed you can install DVault by running:

```
pub global activate dvault
```

The DVault project also provides binaries for each of the supported platforms.

You can download the latest version from one of the following links:

Linux
Windows
Mac OSX


# Initialising DVault
Once you have installed DVault you need to initialise it:

```
dvault init
```

DVault will ask you for a passphrase which is used to secure your private key.

IF YOU FORGET YOUR PASSPHRASE YOU ARE SCREWED. Store it somewhere safely.

When you initialise DVault it generates a public/private key pair and stores them in your home directory in a file called `.dvault`.

If you need to automate the initialisation of DVault then we support a number of ways to pass in the passphrase.

In order from most secure to least secure:

| Method | Description | Example | Notes
| ---- | ---- | ----------------------------------------------------------------- | ----
|ask| dvault will prompt the user for the passphrase | `dvault init` or `dvault -p=ask init`| This is the default method and the most secure.
| stdin | Pipe the passphrase in via standard in | `echo 'my passphrase' \| dvault -p=stdin init` | Using echo as this example does actually makes this the least secure. You should have your application write directly to stdin rather than spawning a process with the passphrase on the cli.
|env| Pass the passphrase via the environment variable DVAULT_PASSPHRASE | `export DVAULT_PASSPHRASE="my passphrase";dvault -p=env init` 
|arg| Pass the passphrase via a command argument | `dvault -p=arg -P="my passphrase" init` | If you use the -P option you don't actually need to provide the -p=arg option as its assumed. You can't use the -P option with any other -p option.

# Reporting Security Vulnerabilities and Issues
Security Vulnerabilities should be emailed to:

bsutton at noojee dot com dot au.

All other issues should be raised via the standard github issue tracker.


# Vault file format
A DVault vault is a zip file.

You can use any zip tool to unzip the vault and inspect the contents.

Each file added to the vault is individually encrypted, so if need be, you can extract a single file from a vault.

If you encrypt a single file called 'important.txt' to a vault the structure of the vault file is:


```bash
dvault lock important.txt
> Stored and locked in imporant.txt.vault
```

Contents of important.txt.vault
```
/.dvault
/encrypted/important.txt
```

The .dvault file contains the keys used to encrypt/decrypt the contents of the vault and are protected by your passphrase.

If you add an entire directory to a vault the contents would be:

```bash
dvault unlocked /home
> Unlocked to home.vault
```
Contents of home.vault

```
/.dvault
/encrypted/home/fileone.txt
/encrypted/home/filetwo.txt
...
```

If the vault was created with the `--share` option then the contents of the file changes:


```bash
dvault encrypt --share important.txt
> Unlocked to  imporant.txt.vault
```

Contents of important.txt.vault
```
/.dvault
/.shared
/encrypted/important.txt
```

The presense of the `.shared` file tells DVault that this file has been shared between two parties and uses a single use passphrase. The decryption process is essentially the same however the messages displayed to the user change to provide some additional guidance to the reciever of the vault.

## .dvault format
The .dvault file is stored in your home directory and copied into each vault that you create.

The .dvault file contains the RSA Keys and a salted copy of your passphrase.
The RSA Private key is encrypted using your passphrase using AES as described in the [Technical Details](technical-details) section.

```
version:1
salt: <passphrase salt>
passphrase_hash: <hash of passphrase>
iv:<IV>
---- BEGIN DVAULT PRIVATE KEY ----
 <encrypted private key>
---- END DVAULT PRIVATE KEY ----

---- BEGIN DVAULT PUBLIC KEY ----
 <contents of public key>                    
---- END DVAULT PUBLIC KEY ----
```



# Technical details
DVault is intended to be `encryption for everyone` so we try to avoid technical terminology when describing how DVault works.

But for those that care, we provide the following details on how DVault works.

DVault init generates an RSA key pair which is stored in ~/.dvault.

On Linux and OSX the file permissions is set to 600.
On Windows: TODO what do we do on windows?

The private key is encrypted using a 128 bit AES key derived from the entered passphrase. The passphrase is stretched to the full 128 bits with the following algorithm. The interaction count left at the default value of 100.

The specific algorithm is:

```dart

  class StrongKey extends Key {
  StrongKey.fromPassPhrase(String passPhrase) : super.fromUtf8(passPhrase);

  Key secureStretch(Uint8List salt) {
    return stretch(256, iterationCount: 100000, salt: salt);
  }

  @override
  Key stretch(int desiredKeyLength, {int iterationCount = 100, Uint8List salt}) {
    final params = Pbkdf2Parameters(salt, iterationCount, desiredKeyLength);
    final pbkdf2 = PBKDF2KeyDerivator(Mac('SHA-512/HMAC'))..init(params);

    return Key(pbkdf2.process(bytes));
  }

  static Uint8List get generateSalt => SecureRandom(256).bytes;
}
```

DVault is based on [pointycastle](https://pub.dev/packages/pointycastle) which is a Dart port of the bouncycastle java encryption library.

The DVault code is open source and can be viewed at: [dvault](https://github.com/bsutton).

