![DAO Wiki - Reliable](https://img.shields.io/badge/DAO_Wiki-Reliable-green.svg)

### Installation instructions

Detailled and up-to-date information on installing MIST can be found in the MIST repository on git: 
https://github.com/ethereum/mist. 
There are two "branches" of MIST: the first, the experimental MIST Browser (still in developement, current version 0.3.6) is an environment to launch DApps; the second is the MIST Wallet. You will need the MIST Wallet. 

### TL;DR version

1. Go to Download page: https://github.com/ethereum/mist/releases
1. Download the latest package of the MIST wallet for the operating system of your choice
1. Unzip the contents of the archive
1. Start the executable (Ethereum-Wallet)
1. Synchronize with the Main Network (Homestead)

![Main Network (Homestead)](https://cdn-images-1.medium.com/max/960/0*qqI5Y9u7bvNVRu5r.png)

### Initial run of MIST

After starting the executable, a splash screen will appear. You can click on "Skip peer search" to start the application directly, otherwise you will have to wait until geth downloads the entire blockchain database. Depending on your computer hardware and bandwidth this can take some hours.

### Morden

Current development is being done on the Morden blockchain, which is the official test-network of the Ethereum Foundation. Select the option via the menu at Develop > Network > Testnet(Morden). After some time, a progress bar appears and you can watch the synchronization progress as it downloads all missing blocks (about 825,000 at the time of this writing). So be patient!