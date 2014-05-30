## Installation

Cette page décrit comment installer un (ou des) socle(s) dans votre application.

### Configuration serveur
Déclaration de la dépendance dans le ```pom.xml``` du projet et éventuellement du script de lancement unix
```xml
<dependencies>
  <dependency>
      <groupId>net.codjo.plugin</groupId>
      <artifactId>codjo-plugin-server</artifactId>
  </dependency>
  <dependency>
      <groupId>net.codjo.plugin</groupId>
      <artifactId>codjo-plugin-common</artifactId>
  </dependency>
  ...
</dependencies>
...
<build>
    <plugins>
        <plugin>
            <groupId>net.codjo.maven.mojo</groupId>
            <artifactId>maven-delivery-plugin</artifactId>
            <configuration>
                <descriptorId>server</descriptorId>

                <includes>
                    <include>
                        <groupId>net.codjo.plugin</groupId>
                        <artifactId>codjo-plugin-server</artifactId>
                        <classifier>server</classifier>
                        <type>sh</type>

                        <output>server.sh</output>
                    </include>
                </includes>
            </configuration>
        </plugin>
		...
    </plugins>
</build>

```
Démarrage du socle
```java
import net.codjo.plugin.common.CommandLineArguments;
import net.codjo.plugin.server.ServerCore;
...

public static void main(String[[]] arguments) {
  ServerCore server = new ServerCore();
  ...
  server.addPlugin(...);
  ...
  server.startAndExitIfFailure(new CommandLineArguments(arguments));
}
```

### Configuration client
{note:title=Under construction}
Voir la librairie mad qui permet de construire aussi un client gui (avec un menu...).
{note}
Déclaration de la dépendance dans le ```pom.xml``` du projet et éventuellement du script de lancement unix
```xml
<dependencies>
  <dependency>
      <groupId>net.codjo.plugin</groupId>
      <artifactId>codjo-plugin-gui</artifactId>
  </dependency>
  ...
</dependencies>
```

Démarrage du socle
```java
import net.codjo.plugin.gui.GuiCore;
...

public static void main(String[[]] arguments) {
  GuiCore gui = new GuiCore();
  ...
  gui.addPlugin(...);
  ...
  guiCore.show(arguments);
}
```

### Configuration Batch

Déclaration de la dépendance dans le ```pom.xml``` du projet et éventuellement des scripts de lancement unix des batchs connus (import et export)
```xml
<dependency>
    <groupId>net.codjo.plugin</groupId>
    <artifactId>codjo-plugin-batch</artifactId>
</dependency>
<dependency>
    <groupId>net.codjo.plugin</groupId>
    <artifactId>codjo-plugin-common</artifactId>
</dependency>

<build>
<plugins>
  <plugin>
    <groupId>net.codjo.maven.mojo</groupId>
    <artifactId>maven-delivery-plugin</artifactId>
    <configuration>
      <descriptorId>batch</descriptorId>
      <includes>
        <include>
          <groupId>net.codjo.plugin</groupId>
          <artifactId>codjo-plugin-batch</artifactId>
          <classifier>import</classifier>
          <type>ksh</type>
          <output>import.ksh</output>
        </include>
        <include>
          <groupId>net.codjo.plugin</groupId>
          <artifactId>codjo-plugin-batch</artifactId>
          <classifier>export</classifier>
          <type>ksh</type>
          <output>export.ksh</output>
        </include>
      </includes>
    </configuration>
    </plugin>
</plugins>
</build>
```

Démarrage du socle
```java
import net.codjo.plugin.batch.BatchCore;
import net.codjo.plugin.common.CommandLineArguments;

public static void main(String[[]] args) throws Exception {
  CommandLineArguments arguments = new CommandLineArguments(args);
  BatchCoreserver = new BatchCore();
  ...
  batch.addPlugin(...);
  ...
  batch.start();
  batch.executeAndExit();
}
```
