Welcome to the cryptocurrency-analysis wiki!


# Install JDK 1.8 in Ubuntu

To install jdk in ubuntu, first of all, you need to add webupd8team Java PPA repository in your system. After that install, Oracle Java 8 using following a set of commands.

    $ sudo add-apt-repository ppa:webupd8team/java
    $ sudo apt-get update
    $ sudo apt-get install oracle-java8-installer

After install jdk 1.8 you can check if it is ok

    stacksavings@stacksavings:~$ java -version 

    java version "1.8.0_131"
    Java(TM) SE Runtime Environment (build 1.8.0_131-b11)
    Java HotSpot(TM) 64-Bit Server VM (build 25.131-b11, mixed mode)

# Install maven 3.0

To install maven 3.0 in ubuntu you have the follow steps

    sudo apt-get purge maven maven2 maven3
    sudo add-apt-repository ppa:andrei-pozolotin/maven3
    sudo apt-get update
    sudo apt-get install maven3

After you have make a symbol links

    sudo ln -s /usr/share/maven3/bin/mvn /usr/bin/mvn

