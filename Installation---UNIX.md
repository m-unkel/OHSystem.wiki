# Installation Guide - UNIX OS

### Download/Install needed header, libraries & files
**First we need to install the needed headers:**
* For Ubuntu or debian:

`apt-get install screen bzip2 tar build-essential g++ libmysql++-dev wget unzip libbz2-dev libgmp3-dev git`
* For CentOS:

`yum install screen bzip2 tar build-essential g++ libmysql++-dev wget unzip libbz2-dev libgmp3-dev git`

**Now download boost libs and install them**
* First go to home:

`cd /home`
* download boost:

`wget http://downloads.sourceforge.net/project/boost/boost/1.54.0/boost_1_54_0.tar.bz2`
* untar boost:

`tar xjf boost_1_54_0.tar.bz2`
* and install the boost libs:

`cd boost_1_54_0`

`./bootstrap.sh --with-libraries=filesystem,program_options,system,regex,thread,date_time --libdir=/usr/lib/`

`./bjam`

`./bjam install`

**Now we can clone the project and install it:**
* clone the project:

`cd /home`

`git clone git@github.com:OHSystem/ohsystem.git`
* copy now the folder ohsystem/openstats to your web folder and follow the install guide until you finished this.

* now install the bot by following this commands:

`cd /home/ohsystem/ghost++/bncsutil/src/bncsutil`

`make`

`make install`

`cd /home/ohsystem/ghost++/StormLib/stormlib`

`make`

`make install`

`cd /home/ohsystem/ghost++/ghost`

`make`
* copy the bot to the bot root direction:

`cp ghost++ ../`

* now the bot can be configured by modifying the **default.cfg**, after this you can start and let the bot running in the background:

`cd ../`

`screen -dmS bot ./ghost++`