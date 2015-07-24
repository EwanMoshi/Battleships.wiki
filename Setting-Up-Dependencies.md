
Dependencies:

Lightweight Java Game Library (lwjgl 2.9.3)  
http://sourceforge.net/projects/java-game-lib/files/Official%20Releases/LWJGL%202.9.3/

PNG Decoder (PNGdecoder)  
http://forum.lwjgl.org/index.php?topic=3340.0

Slick Utils (slick-util)  
http://www.java2s.com/Code/Jar/s/Downloadslickutiljar.htm

If using Eclipse  
1. right click project  
2. build path -> add external archives  
3. select all these archives  
5. go into project build path  
6. select lwjgl.jar. click drop-down arrow and look for native library location. the lwjgl comes with a native folder. inside will be a whole bunch of folders for different operating systems. choose the folder for your operating system.  

The project also has JUnit tests, so you should import the JUnit 4 library.  
1. go into build path  
2. add library -> JUnit -> select JUnit 4 from dropdown -> OK  
