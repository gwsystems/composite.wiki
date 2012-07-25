# Intro
This is a modified version of libccv which can be compiled with dietlibc-0.29.<br />
In current version, only bbfdetect is comfirmed working correctly.<br />
This version is forked from the unstable branch of ccv.

You can get the source and more information here: https://github.com/patriot7/ccv

# Compile
1. // get the code<br />
   $ cd ~/research<br />
   $ git clone git://github.com/patriot7/ccv.git<br />

2. // build the library<br />
   $ cd ./ccv/lib<br />
   // as the configuration has been included in the modified version, we can skip the config step<br />
   $ make<br />

3. // now we only have bbfdetect works so we just need to build<br />
   $ cd ../bin<br />
   $ make bbfdetect<br />

# Run
4. // run the progarm ./bbfdetect <Your Image contains Faces> ../samples/face | ./bbfdraw.rb <Your Image contains Faces> output.png<br />
   // as libpng and libjpeg was not compiled in the lib, now we can only process BMP files, for example, we have included an example photo.bmp in bin/<br />
   $  ./bbfdetect.bin ./photo.bmp ../samples/face | ./bbfdraw.rb ./photo.bmp output.png<br />
   // the ruby script will circle out the faces in the output.png<br />

# strace output
https://github.com/patriot7/ccv/blob/unstable/bin/starce.output