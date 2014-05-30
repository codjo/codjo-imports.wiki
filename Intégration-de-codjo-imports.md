## Installation

Cette page décrit comment installer et configurer la librairie d'import dans votre application.

### Configuration datagen
Inclusion de la définition ```datagen``` du module dans le ```pom.xml``` du projet
```xml
<build>
  <plugins>
    <plugin>
      <groupId>net.codjo.maven.mojo</groupId>
      <artifactId>maven-datagen-plugin</artifactId>
      <configuration>
        <includes>
          <include>
            <groupId>net.codjo.import</groupId>
            <artifactId>codjo-import-server</artifactId>
            <classifier>datagen</classifier>
          </include>
          ...
        </includes>
      </configuration>
    </plugin>
  </plugins>
</build>
```

### Configuration SQL

Il ne faut pas oublier de mettre les grants sur les tables de configuration : 
{noformat}
grant select, insert, delete, update, references on PM_IMPORT_SETTINGS to ...
grant select, insert, delete, update, references on PM_FIELD_IMPORT_SETTINGS to ...
{noformat}

### Configuration serveur
Déclaration de la dépendance dans le ```pom.xml``` du projet
```xml
<dependency>
    <groupId>net.codjo.import</groupId>
    <artifactId>codjo-import-server</artifactId>
</dependency>
```
Installation du plugin
```java
import net.codjo.import.server.plugin.ImportServerPlugin;
...
ServerCore server = new ServerCore();
...
server.addPlugin(ImportServerPlugin.class);
...
```

### Configuration client
Déclaration de la dépendance dans le ```pom.xml``` du projet
```xml
<dependency>
    <groupId>net.codjo.imports</groupId>
    <artifactId>codjo-imports-gui</artifactId>
</dependency>
```

Installation du plugin
```java
import net.codjo.imports.gui.plugin.ImportGuiPlugin;
...
MadGuiCore gui = new MadGuiCore();
...
gui.addPlugin(ImportGuiPlugin.class);
...
```

**Paramétrage du menu pour l'assistant**
Dans le ```menu.xml```: 
```
<menu plugin="net.codjo.imports.gui.plugin.ImportGuiPlugin" actionId="ImportWizard"/>
```

**Paramétrage du menu pour les IHM de paramétrage**
Dans le ```menu.xml```: 
```
<menu plugin="net.codjo.imports.gui.plugin.ImportGuiPlugin" actionId="ImportAction"/>
```

### Configuration Batch

Déclaration de la dépendance dans le ```pom.xml``` du projet
```xml
<dependency>
    <groupId>net.codjo.imports</groupId>
    <artifactId>codjo-imports-batch</artifactId>
</dependency>
```
Installation du plugin
```java
import net.codjo.imports.server.plugin.ImportBatchPlugin;
...
BatchCoreserver = new BatchCore();
...
server.addPlugin(ImportBatchPlugin.class);
...
```
