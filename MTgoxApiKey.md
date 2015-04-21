This page describes how to generate the API key on MtGox and create the encrypted API/Secret key file which is required by the MtGoxHMAC.py module to enable trading with bcbookie.py.

Step 1: Generate the Advanced API Key on MtGox
Log into MtGox
Go to the security center link
Select advanced API key creation
Enter a key name and select the permissions: trade & get info
Click on create key; MtGox will generate the API key and Secret key
Step 2: Generate the encrypted API key file
Run the encrypt_api_key.py script. It will prompt you to enter the API Key and Secret Key along with a password. This password is used to encrypt the API/Secret key file on your computer.

Step 3: Running bcbookie.py
When you run bcbookie.py you will be prompted for the password used in step 2 to decrypt/load the API/Secret key data.

It's important to know, in case that that the user is looking to use ga-bitbot as a foundation to implement their own bot, that this prompt is actually coming from the MtGoxHMAC.py module which implements the python interface to the MtGox API.

Comment by arr...@gmail.com, Jan 26, 2013
i've error on step 3 Generating the encrypted API KEY file... Traceback (most recent call last):

File "encrypt_api_key.py", line 59, in <module>
encryptor = AES.new(hash_pass, AES.MODE_CBC)
File "/usr/lib/python2.7/dist-packages/Crypto/Cipher/AES.py", line 94, in new
return AESCipher(key, args, kwargs)
File "/usr/lib/python2.7/dist-packages/Crypto/Cipher/AES.py", line 59, in init
blockalgo.BlockAlgo?.init(self, AES, key, args, kwargs)
File "/usr/lib/python2.7/dist-packages/Crypto/Cipher/blockalgo.py", line 141, in init
self.cipher = factory.new(key, args, kwargs)
ValueError?: IV must be 16 bytes long
Comment by project member brian.mo...@gmail.com, Jan 31, 2013
The python crypto package recently broke backwards compatibility. The AES cipher used to auto initialize the 'initial value'(IV) but now requires explicit initialization.

The current download version of ga-bitbot will no longer work.

You have two options:

1) Download/Replace the following files: http://ga-bitbot.googlecode.com/git/encrypt_api_key.py http://ga-bitbot.googlecode.com/git/MtGoxHMAC.py

2) or pull the project from the git repository.

I plan on updating the download version in the next couple of weeks but the above will get you going in the meantime.

Comment by patrick....@gmail.com, Apr 1, 2013
FYI for anyone else running into this, the extremely silly simple solution is to use a password whose length is a multiple of 16 characters (16, 32, 48 etc). This fixed it for me.