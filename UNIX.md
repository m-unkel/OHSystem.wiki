Welcome to the BE4M.de´s ReWorked OHSystem/GHost++ WC3 Hosting Bot wiki!

# Compiling
### Requirements
      * libboost-all-dev
      * build-essential
      * libmysql++-dev
      * libbz2-dev
      * libgmp3-dev
      * gcc-4.7
      * g++-4.7

1. sudo apt-get install libboost-all-dev build-essential libmysql++-dev libbz2-dev libgmp3-dev gcc-4.7 g++-4.7
2. cp ghost/config/* ../
2. cd ghost/src/
3. make
4. cp ./ghost++ ../../../
5. cd ../../../

# Run
1. Edit the config file default.cfg (nano ./default.cfg)
2. run bot (./ghost++)