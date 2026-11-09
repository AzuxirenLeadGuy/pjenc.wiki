
# TL;DR

So you want to use this project for writing notes protected by password? Ensure that you are running a system that has `python3` and `openssl` installed and accessible from the CLI path, along with a terminal text editor of your choice (say `nano`).

## Step 1: Clone this repository

Use git to clone this repository to act as your personal journal.

```
git clone https://github.com/AzuxirenLeadGuy/pjenc my-secret-notebook
```

This will clone this repository to a folder called `my-secret-notebook`. This will download the program to work with text files and encrypt/decrypt them as needed.

## Step 2: Setup the project.

Prepare a setup configuration for your project. Since your project will be encrypting files, you need to generate keys/password needed. The simplest (yet secure) approach is to use the symmetric cipher. You can do this with

```
python pjenc.py setup --editor=nano
```

If successful, this script will create a directory `.pjconfig`, which further contains a `config.json` file and a randomly generated secure password. Now we are ready to use this repository.

### Step 3: Edit files

Use the subcommand `edit` to create/edit a file

```
python pjenc.py edit my-file.txt
```

This command will prepare a temporary buffer which you can edit with your specified text editor. After saving the file and closing the editor, the file gets encrypted and saved as `my-file.txt`. In case the specified file already exists, the contents of the file is decrypted into the temporary buffer opened with the specified text editor, which can be further edited and saved again with encryption.

Users of UNIX based systems can make this script easier to run by making the file executable, i.e

```
chmod +x ./pjenc.py # Make this file executable

./pjenc.py setup --editor=nano # Simply run the python file. 
```

# Core Idea

The purpose of this project is to provide a helper script for working with a collection of notes(text files) and storing them as [encrypted files](https://en.wikipedia.org/wiki/Encryption). 

The first step in using this repository to create a custom setup, and specify the type of encryption. This script offers two types:
- [Symmetric](https://en.wikipedia.org/wiki/Symmetric-key_algorithm)(using `aes-256-cbc`) and 
- [Asymmetric](https://en.wikipedia.org/wiki/Public-key_cryptography)(using `EC25519`). 

At the end of the setup, a directory `.pjconfig` is created, containing `config.json`, which stores the details of the configuration, and additional files that store the key required to encrypt and decrypt the files. The private key file is always `pass.key`, and should not be shared in public. In case of the asymmetric cipher, the public key file is `public_key`. This decision of protecting the private key is reflected by adding the `pass.key` to the `gitignore` file. 

For users not familiar with advanced topics like [public key cryptography](https://en.wikipedia.org/wiki/Public-key_cryptography), I would advise to take the simpler approach and just use symmetric cipher. Otherwise, feel free to read through this [brief introduction](https://www.cloudflare.com/learning/ssl/how-does-public-key-encryption-work/) or a [detailed article](https://www.checktls.com/PublicKeyEncryption/) or this [video on youtube](https://www.youtube.com/watch?v=gDekzJpDDfI).

**WARNING**: Regardless of which ciphers you used, ensure that the keys are stored with appropriate backup. If the keys are lost, there is no feasible way to recover your data from the encrypted files.

When a file (say `my-file.txt`) needs to be edited, a temporary file (`.pjconfig/temp`) is created and is opened by the specified editor. If the requested file already exists, the encrypted contents is decrypted and dumped into this file before being opened by the editor. After the editor is closed, the saved file is encrypted and saved as the target file (i.e `my-file.txt`), and the temporary file is deleted.


# Usage

This project use `argparse` to indicate the arguments in use. 

```
$ python pjenc.py -h
usage: pjenc.py [-h] {setup,edit} ...

Secure file editor – encrypt/decrypt on‑the‑fly.

positional arguments:
  {setup,edit}
    setup       initialise temporary folder & key
    edit        edit a file in this journal

options:
  -h, --help    show this help message and exit
```

There are two commands to use, namely: `setup` and `edit`.

## Setup

Setup commands ensures that the following is initialised:
- `.pjconfig/config.json`: This file contains the common parameters required for encryption and decryption.
- `.pjconfig/pass.key` : The private key file .
- `.pjconfig/public_key`: The public key file, prepared only if symmetric key is not being used.

The `setup` command takes the following arguments:

- `-e`, `--editor` **`EDITOR`** : The text editor path/command to edit files
- `-o`, `--openssl_path` **`OPENSSL_PATH`** : The path/command for openssl. Default: `openssl`
- `-k`, `--key` {`generate-sym`, `enter-sym`, `generate-asym`, `use-existing` } : Specifies the creation/initialisation of keys

  - `generate-sym` : Generate a symmetric-cipher based key, saved as `pass.key`
  - `enter-sym` : Enter user input to create a symmetric-cipher based key, saved as `pass.key`
  - `generate-asym` : Generate a public key pair, with the private key as `pass.key` and the corresponding public key as `public_key`
  - `use-existing`: Expect key file `pass.key` or the pair `pass.key` and `public_key` files to exist already, and use them for this configuration.

## Edit

The `edit` command is quite straightforward: Use the edit command and the filename to edit, i.e

```
python pjenc.py edit my-secret-file.txt
```  

This proceeds with the following:
1. If the file exists already, the decrypted contents of the file will be inserted in a temporary buffer. Otherwise the file is new, and therefore an empty temporary buffer is created.
2. The specified editor is used to edit the temporary file
3. After the editor is closed (and the file is saved), the temporary file is encrypted, and stored as the intended file in the directory.