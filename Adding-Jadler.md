### Adding Jadler to Your Project

The easiest way to add Jadler to a Maven based project is putting the ```jadler-all``` dependency to the ```pom.xml``` file:

```xml
<dependency>
    <groupId>net.jadler</groupId>
    <artifactId>jadler-all</artifactId>
    <version>0.9.5</version>
    <scope>test</scope>
</dependency>
```

The [jadler-all](https://github.com/jadler-mocking/jadler/blob/master/jadler-all/pom.xml) artifact automatically adds all Jadler components.

###  Fine Tuning the Jadler Inclusion
Instead of adding all Jadler components automatically to your project you can just specify the modules you really need. Jadler consists of following modules:

* ```jadler-core``` - base Jadler module, mandatory for Jadler usage
* ```jadler-jetty``` - [Jetty](http://www.eclipse.org/jetty/) based implementation of an [http stub server](https://github.com/jadler-mocking/jadler/blob/master/jadler-core/src/main/java/net/jadler/stubbing/server/StubHttpServer.java). This dependency is necessary if the default Jetty based stub server is intended to be used.

To add both modules to a Maven based projects just put the following dependencies to the ```pom.xml``` file:

```xml
<dependency>
    <groupId>net.jadler</groupId>
    <artifactId>jadler-core</artifactId>
    <version>0.9.5</version>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>net.jadler</groupId>
    <artifactId>jadler-jetty</artifactId>
    <version>0.9.5</version>
    <scope>test</scope>
</dependency>
```

### Jadler & JUnit 
It comes as no surprise that Jadler will be very often used in conjunction with [JUnit](http://junit.org/). However there's a catch when using JUnit prior the 4.11 version since it has few Hamcrest classes coming from the old 1.1 version embedded ( _inlined_ ) while Jadler requires the newest 1.3 version.

To include JUnit prior 4.11 to your Maven project use the ```junit-dep``` artifact instead of the more common ```junit```:

```xml
<dependency>
    <groupId>net.jadler</groupId>
    <artifactId>jadler-all</artifactId>
    <version>0.9.5</version>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>junit</groupId>
    <artifactId>junit-dep</artifactId>
    <version>4.10</version>
    <exclusions>
        <exclusion>
            <groupId>org.hamcrest</groupId>
            <artifactId>hamcrest-core</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

More on the topic can be found in [What's up with the JUnit and Hamcrest Dependencies?](http://java.dzone.com/articles/whats-junit-and-hamcrest).