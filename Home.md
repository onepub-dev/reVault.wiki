DVault provides a very simple to use tool for encrypting files and directories.

DVault has no dependencies and uses RSA public key encryption (Strong encryption).

When you encrypt a file or directory with DVault it creates a single self contained 'vault' file.

The vault file contains the encrypted files along with the original keys so it is essentially full self contained.

DVault uses a pass phrase to protected your private key, however you only need your pass phrase when decryption a vault.

DVault supports Linux, Mac OSX and Windows.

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

DVault will ask you for a pass phrase which is used to secure your private key.

IF YOU FORGET YOUR PASS PHRASE YOU ARE SCREWED. Store it somewhere safely.

When you initialise DVault it generates a public/private key pair and stores them in your home directory in a file called `.dvault`.

If you need to automate the initialisation of DVault then we support a number of ways to pass in the pass phrase.

In order from most secure to least secure:

| Method | Description | Example | Notes
| ---- | ---- | ----------------------------------------------------------------- | ----
|ask| dvault will prompt the user for the pass phrase | `dvault init` or `dvault -p=ask init`| This is the default method and the most secure.
| stdin | Pipe the passphrase in via standard in | `echo 'my pass phrase' \| dvault -p=stdin init` | Using echo as this example does actually makes this the least secure. You should have your application write directly to stdin rather than spawning a process with the pass phrase on the cli.
|env| Pass the passphrase via the environment variable DVAULT_PASSPHRASE | `export DVAULT_PASSPHRASE="my pass phrase";dvault -p=env init` 
|arg| Pass the passphrase via a command argument | `dvault -p=arg -P="my pass phrase" init` | If you use the -P option you don't actually need to provide the -p=arg option as its assumed. You can't use the -P option with any other -p option.


