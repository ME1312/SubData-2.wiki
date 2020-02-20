This page goes over how to use SubData.

### SubData via Maven
You may want to use Maven to handle the dependency for you. If so, here's the code you need to make it happen.
```
<repositories>
    <repository>
        <id>ME1312.net</id>
        <url>https://dev.ME1312.net/maven</url>
    </repository>
</repositories>
<dependencies>
    <dependency>
        <groupId>net.ME1312.SubData</groupId>
        <artifactId>ServerAPI</artifactId>
        <version>00w00a</version>
    </dependency>
</dependencies>
```
`artifactId` can be replaced with the location and access level you choose.<br>
`version` can be replaced with the [build version](https://dev.me1312.net/jenkins/job/SubData/) of your choice.
<br>
[![](https://img.shields.io/badge/dynamic/xml.svg?label=latest%20build&url=https%3A%2F%2Fdev.me1312.net%2Fmaven%2Fnet%2FME1312%2FSubData%2FServer%2Fmaven-metadata.xml&query=%2F%2Fversioning%2Frelease&colorB=blue)](https://dev.me1312.net/jenkins/job/SubData/)<br>

# API-Level Tasks
**Access Level:** `ServerAPI`, `ClientAPI`<br>
**Documentation (Server):** [https://dev.me1312.net/jenkins/job/SubData/javadoc/ServerAPI/](https://dev.me1312.net/jenkins/job/SubData/javadoc/ServerAPI/)<br>
**Documentation (Client):** [https://dev.me1312.net/jenkins/job/SubData/javadoc/ClientAPI/](https://dev.me1312.net/jenkins/job/SubData/javadoc/ClientAPI/)<br><br>

## Working with Packets and Messages

### Deciding how to send your data
**Packets vs. Messages:**<br>
The first thing to do when working with Packets and Messages is to decide which one to use: a packet or a message. If you're the app developer and you need speed, then the more efficient packet is for you. Otherwise, if you're a plugin/mod developer who needs compatibility with other plugins/mods, the more versatile message is for you.

**Sending different types of data:**<br>
Luckily, Packets and Messages both have a similar API style despite their differences, but the next choice is a little tougher: Which type of packet/message should you be using? Well, that depends on what you're looking to send.

`MessageOut`: Sends no data (but still performs an action when received)<br>
`MessageStreamOut`: Sends a raw data stream (good for sending custom or large data types)<br>
`MessageObjectOut<Key>`: Sends a [Galaxi](https://github.com/ME1312/GalaxiEngine) [`ObjectMap<>`](https://dev.me1312.net/jenkins/job/GalaxiEngine/javadoc/GalaxiUtil/net/ME1312/Galaxi/Library/Map/ObjectMap.html) via [MessagePack](https://msgpack.org) (best choice in most scenarios)<br>

For `ObjectMap<>`, the following types are supported as keys:<br>
&nbsp; &nbsp; **->** `String` (easiest to use)<br>
&nbsp; &nbsp; **->** `Double`<br>
&nbsp; &nbsp; **->** `Integer` (recommended)<br>
&nbsp; &nbsp; **->** `Boolean` (limit: 2 values)<br>

### Sending and Receiving Packets/Messages
> // We're still writing this part of the docs<br>
> // Sorry about that!

# Implementation-Level Tasks
**Access Level:** `Server`, `Client`<br>
**Documentation (Server):** [https://dev.me1312.net/jenkins/job/SubData/javadoc/Server/](https://dev.me1312.net/jenkins/job/SubData/javadoc/Server/)<br>
**Documentation (Client):** [https://dev.me1312.net/jenkins/job/SubData/javadoc/Client/](https://dev.me1312.net/jenkins/job/SubData/javadoc/Client/)<br><br>

