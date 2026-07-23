# Prerequisites
* [Java 21](https://www.oracle.com/java/technologies/downloads/) OR [Java 25](https://www.oracle.com/java/technologies/downloads/) (see [Additional Launch Options](https://github.com/TheStaticVoid/StaTech-Industry/wiki/%5BNEW%5D-Installation-(1.21.1-NeoForge)#additional-launch-options))
* StaTech Industry Server Files. 
    * Find the latest pack release [here](https://www.curseforge.com/minecraft/modpacks/statech-industry-2/files)
    * Scroll down on the file details and find the Server Files download
* [NeoForge](https://neoforged.net/) 
    * Click MC 1.21.1 
    * NeoForge version 21.1.241
    * Then click `Click Here to Download Installer` 

# Linux
1. Create a new directory to store your files. 

    `mkdir statech-server`

2. Download the StaTech Industry Server Files. You can use a similar command to as below. Retrieve the server file link from CurseForge

```
    curl -OJ https://mediafilez.forgecdn.net/files/####/###/StaTech-2+#.#.#+Server+Files.zip
```

3. Unzip the file into your server folder. Use the `unzip` command. Install it with your package manager of choice if you don't have it.

```
    unzip StaTech-2+#.#.#+Server+Files.zip -d ./statech-server
```

4. Change directory to the folder you just created

```
    cd statech-server
```

5. Download the NeoForge server jar. Use the exact command as below to avoid getting the wrong version:

```
    wget https://maven.neoforged.net/releases/net/neoforged/neoforge/21.1.241/neoforge-21.1.241-installer.jar
```

6. Run the installer:

```
    java -jar /path/to/neoforge-installer.jar --installServer
```

7. Start the server. It will shut down shortly:

```
    ./run.sh
```

7. Open the `eula.txt` file and change:

    `eula=false` to `eula=true` to agree to the [Minecraft EULA](https://www.minecraft.net/en-us/eula) in operating the server.

8. Start the server again:

```
    ./run.sh
```


If you need to change the allocated RAM or other JVM args (`ZGC`, `CompactObjectHeaders`, etc.), you can use a text editor of your choice and tweak the values in the `user_jvm_args.txt` file.

# Recommended Resources
For more information on server installation and for instructions relating to other operating systems, check the [NeoForge documentation](https://docs.neoforged.net/user/docs/server/).

For more general server setup information, I learned a lot from [this](https://dev.to/samerickson/series/7168) series of articles, particularly the first 3 parts. Part 2 is especially recommended if self-hosting.