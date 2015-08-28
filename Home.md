#!/bin/bash
echo "##########################################"
echo "##            Bot installer!            ##" 
echo "##              by elipeF!              ##" 
echo "##########################################"
echo "# #   # ### #    ###  ##   ## ##  ###  # #"
echo "# # # # ##  #   #    #  #  # # #  ##   # #"
echo "#  # #  ### ###  ###  ##   #   #  ###  * #"
echo "##########################################"


wget --no-check-certificate https://raw.githubusercontent.com/elipeF/musicbot/master/botstart.sh
chmod 777 botstart.sh
touch ostatni.sh
chmod 777 ostatni.sh
apt-get update
apt-get upgrade
apt-get install wget
echo "Rozpoczynam 1 etap instalacji"
apt-get install pulseaudio
echo "."
echo ".."
echo "..."
echo "...."
echo "Gotowe!"
echo "Rozpoczynam 3 etap instalacji"
apt-get install screen xvfb libglib2.0-0 libpng12-0 libxcursor1 libxinerama1 \
  libxrandr2 libfontconfig1
wget --no-check-certificate https://raw.githubusercontent.com/elipeF/musicbot/master/Xvfb
sudo mv Xvfb /etc/init.d
sudo chmod 755 /etc/init.d/Xvfb
sudo useradd -r debian-xvfb
sudo /etc/init.d/Xvfb start
echo "."
echo ".."
echo "..."
echo "...."
echo "Gotowe!"
echo "Rozpoczynam 4 etap instalacji"
wget http://dl.4players.de/ts/releases/3.0.16/TeamSpeak3-Client-linux_x86-3.0.16.run
chmod u+x ./TeamSpeak3-Client-linux_x86-3.0.16.run
./TeamSpeak3-Client-linux_x86-3.0.16.run
rm -R ~/.ts3client
mkdir ~/.ts3client
cd ~/.ts3client
mkdir logs
mkdir chats
mkdir cache
wget https://www.dropbox.com/s/2edwv71y8ty0fic/settings_1.db
wget https://www.dropbox.com/s/m9fjdtw3rqqgpvk/settings_5.db
wget https://www.dropbox.com/s/8c5xor008upzqzx/settings.db
wget https://www.dropbox.com/s/wjf90ktk3pk6vzk/subscribemode.dat
wget https://www.dropbox.com/s/3shzrdihdy5l84d/ts3clientui_qt.secrets.conf
echo "."
echo ".."
echo "..."
echo "...."
echo "Gotowe!"
echo "Rozpoczynam 5 etap instalacji"
wget -q -O - http://apt.mopidy.com/mopidy.gpg | apt-key add -
wget -q -O /etc/apt/sources.list.d/mopidy.list http://apt.mopidy.com/mopidy.list
apt-get update
apt-get install mopidy
apt-get install mopidy-alsamixer
apt-get install python-pip
pip install Mopidy-MusicBox-Webclient
pip install Mopidy-Youtube
mopidy config
cd ~/.config/mopidy
rm -R mopidy.conf
wget --no-check-certificate https://raw.githubusercontent.com/elipeF/musicbot/master/mopidy.conf
mkdir /root/Music
echo "Generowanie config'u"
echo "."
echo ".."
echo "..."
echo "...."
echo "Gotowe!"
echo "Czekaj."
echo "Czekaj.."
echo "Czekaj..."
echo " "
echo " "
echo "####################################################################"
echo "#                                                                  #"
echo "#  Teraz pozostaje uruchomić bot'a ./botstart.sh                   #"
echo "#  Możesz polaczyć sie z botem przez www http://<ip>:6680          #"
echo "#  Jesli port jest odblokowany :)                                  #"
echo "#                                                                  #"
echo "#                     Bot by elipeF                                #"
echo "####################################################################"






#secred :>  