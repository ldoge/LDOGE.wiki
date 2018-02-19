LiteDoge is a digital asset that uses cryptography to secure the transactions and asset transfers. It uses a network of peer-to-peer nodes to verify and record transactions in a public distributed ledger.

LiteDoge wallet is a program that participates the p2p network as a full node by validating transactions and blocks from other full nodes. It’s also a wallet to store your LDOGEs, so you must take the same precautions you would when using any cryptocurrency wallet. This guide walks you trough the most basic stuff, but please take your time to educate yourself before using LiteDoge to any real financial transactions.

Download and install
Download LiteDoge Wallet for Windows

https://github.com/vashshawn/LDOGE/releases/download/v3.4.1.1/litedoge-qt.3.4.1.1.Win.zip

Download LiteDoge Wallet for Mac OS X

https://github.com/vashshawn/LDOGE/releases/download/v3.4.1.1/LiteDoge-Qt-Mac-v3.4.1.1.dmg

Linux installation guide

https://github.com/vashshawn/LDOGE/wiki/Ubuntu-Desktop-Wallet-Installation-Guide

After downloading and installing the wallet, program creates the data directories and wallet.dat, and begins downloading the LiteDoge blockchain. Location of the data directory depends on your operating system:

# Windows XP
C:\Documents and Settings\<put-your-username-here>\Application Data\LiteDoge\

# Windows Vista, Windows 7, Windows 8/8.1 and Windows 10
C:\Users\<put-your-username-here>\AppData\Roaming\LiteDoge\

# Linux
/home/<put-your-username-here>/.litedoge/

# Max OS X
/Users/<put-your-username-here>/Library/Application Support/LiteDoge/
Create a file called litedoge.conf in your data directory and add following lines to speed up syncing:

addnode=46.4.37.190
addnode=134.255.218.110
addnode=213.133.99.84
addnode=66.214.14.254
addnode=73.120.71.189
addnode=108.21.75.150
addnode=71.197.143.70
addnode=188.153.14.20
addnode=23.152.0.212
addnode=167.160.36.7
addnode=198.245.50.213
addnode=85.24.143.58
addnode=176.9.140.80
addnode=85.169.119.40
addnode=50.142.213.254
addnode=192.52.167.158
addnode=45.50.58.160
addnode=24.76.220.10
addnode=174.102.232.161
addnode=82.44.44.253
addnode=68.36.216.167
addnode=76.18.225.234
addnode=98.193.5.149
addnode=173.68.191.206
addnode=24.44.96.51
addnode=86.205.155.158
Now restart your wallet and leave it on!

Optional: Bootstrapping the blockchain
Download bootstrap.dat: https://mega.nz/#!DxICFL7C!ZHUTb0SDz3LPQq4PobHbrOF46RE8Q5ZgJbjb-MqIHJI

If you are in hurry, you can fast forward syncing by downloading the blockchain and bootstrapping it. Download the bootstrap.dat file and unpack it replacing everything except wallet.dat and litedoge.conf in your data directory, and restart the wallet. This time syncing should take only less than hour to complete!

When your wallet is fully synchronized, you can receive LDOGE and start staking.

Staking LiteDoge
New coins (LDOGE) are created as a reward for running a node in a process known as staking. You can earn LiteDoge by validating block transactions. Keep your coins for at least 8 hours in your wallet and they will be eligible for staking. The time needed to get stake reward depends on the number of coins you hold in your wallet.