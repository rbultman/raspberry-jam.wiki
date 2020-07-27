### Blynk App
This program runs on a Raspberry Pi and can be used to control a jam session via a [Blynk](https://blynk.io/) app.  This program connects to the Blynk server and communicates with the Blynk app on your smart phone.

Note that although the Blynk app itself is free, in order to run the Blynk project you will need to spend around $6.  Blynk uses the concept of "energy".  You get a certain amount of energy for free when you download the app.  Each UI element that you add to you project uses up a certain amount of this energy.  As the UI that you create for your project gets more complex, you will use up your free energy and will need to buy more.  The additional energy needed to run the Blynk project will cost around $6.

You will either need to use ssh to connect to your headless pi or use a keyboard and monitor directly connected to it in order to use the Blynk app.

### Update the Pi
```
sudo apt update
sudo apt upgrade
```

### Install Dependencies
The following dependencies must be installed:
```
sudo apt-get install git wiringpi libecasoundc-dev
```

### Get the Raspberry Jam Source Code
First, move the existing installation:
```
mv raspberry-jam raspberry-jam-old
```

Then, clone the repo:
```
git clone https://github.com/rbultman/raspberry-jam
```

Or, use wget:
```
wget https://github.com/rbultman/raspberry-jam/archive/develop.zip
unzip develop.zip
mv raspberry-jam-develop raspberry-jam
```

### Building
To build the application:
```
cd raspberry-jam/blynk-app
make
```

You can do a clean build with the following:
```
make clean
make
```

If the build completes successfully, you will see the blynk binary.


***

# Deprecated Below...

### Installing the Blynk Library
First, install the Blynk library on the pi. This can be done either using git or wget on the pi.

Using git:
```
git clone https://github.com/blynkkk/blynk-library
```
Using wget:
```
wget https://github.com/blynkkk/blynk-library/archive/master.zip
unzip master.zip
mv blynk-library-master blynk-library
```

### Installing Other Dependencies
The following dependencies must also be installed:
```
sudo apt-get install wiringpi libecasoundc-dev
```

### Installing the Program
Get the raspberry-jam repo onto the pi either with git or wget.

Using git:
```
git clone https://github.com/rbultman/raspberry-jam
```

Using wget:
```
wget https://github.com/rbultman/raspberry-jam/archive/develop.zip
unzip develop.zip
mv raspberry-jam-develop raspberry-jam
```

Copy the necessary files:
```
cp raspberry-jam/blynk-app/* blynk-library/linux/
```

### Building
To build the application:
```
cd blynk-library/linux/
make clean all target=raspberry
```

If the build completes successfully, you will see the blynk binary.

### Installing the Blynk App
Download the Blynk app from your smart phone app store.

### Get the Blynk project.
A Blynk project is shared with others via a QR code.  The QR code for this Blynk project is:
![](https://github.com/rbultman/raspberry-jam/blob/develop/blynk-app/clone_193242721.png)

Once the project is installed, go to the project settings page and email the project auth token to yourself.  You will need this to run the program on the pi.

### Running the Program
On the pi:
```
cd ~/blynk-library/linux/
./blynk --token=<your token here>
```

Run the project in the Blynk app by pressing the "play button", the sideways triangle in the top menu bar.

### Using the Program


### Address Book
An example address book is included in this repo.  The format of the file is 
important.  The first line of the file is a header to illustrate how each
subsequent line in the file should be formatted.  The format is very simple:
```
username,ipaddress
```
There should be 4 users in the file.  If you won't have 4 users in your
address book, just include dummy lines.

When the progam starts, the users.csv file is read and it its contents are
used to populate the address book drop-down in the Blynk app.

Currently all users in a "jam" must use the same address book having the same names in the same order.  Currently the file must be edited manually on the pi using nano or vi, or transferred to a PC using scp or winscp and edited there.


