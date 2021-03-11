I tred to install the complete setup on OranPiOne+ with Armbian 20.11.6 Buster (with Linux 5.10.4-sunxi64).
The docker images were perfectly installed but I got issues to install the dependencies from "requirements.txt" : 
> Prettytable is not avaialble. this is not mandatory, but useful for the installation. 
> spidev is also not installed. this is maybe becasue the OrangePi does use something different or is not configured by default or in a different way. I tried to check on the web but I did not find the right info.
I also had to install Setuptool manually 
```
sudo apt-get install python3-setuptools 
pip3 install wheel 
sudo apt-get install libhdf5-dev 
```
I did not try the RPI0W. It may work with a lighter setup. But the wifi link is not great and the processing capability may be really bad VS a huge database. Running my Cost Of Use for one month take few seconds on a RPI4... May be dramatic for a PI0.
