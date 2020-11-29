# Jackson Core: Databind

## Licensing

Project is licensed under Apache License 2.0 (http://www.apache.org/licenses/LICENSE-2.0.txt) like all official Jackson components.

## Documentation

### Reference manual

* [Databind-specific annotations](Databind-Annotations) (beyond core annotations)
* On/off features:
    * [Mapper](Mapper-Features)
    * [Deserialization](Deserialization-Features)
    * [Serialization](Serialization-Features)

## Javadocs

### 2.x

* [2.12](http://FasterXML.github.com/jackson-databind/javadoc/2.12/)
* [2.11](http://FasterXML.github.com/jackson-databind/javadoc/2.11/)
* [2.10](http://FasterXML.github.com/jackson-databind/javadoc/2.10/)
* [2.9](http://FasterXML.github.com/jackson-databind/javadoc/2.9/)
* [2.8](http://FasterXML.github.com/jackson-databind/javadoc/2.8/)
* [2.7](http://FasterXML.github.com/jackson-databind/javadoc/2.7/)
* [2.6](http://FasterXML.github.com/jackson-databind/javadoc/2.6/)
* [2.5](http://FasterXML.github.com/jackson-databind/javadoc/2.5/)
* [2.4](http://FasterXML.github.com/jackson-databind/javadoc/2.4/)
* [2.3](http://FasterXML.github.com/jackson-databind/javadoc/2.3/)
* [2.2](http://FasterXML.github.com/jackson-databind/javadoc/2.2/)
* [2.1](http://FasterXML.github.com/jackson-databind/javadoc/2.1/)
* [2.0](http://FasterXML.github.com/jackson-databind/javadoc/2.0/)

### 1.x

(note: Jackson 1.x did NOT separate javadocs by component, so this includes ALL parts, streaming parser, mapper/databind, extensions)

* [1.9](http://FasterXML.github.com/jackson-databind/javadoc/1.9/)

## External

* [CowTalk Blog](http://cowtowncoder.com/blog/blog.html) has many Jackson-related entries

## Download

The most convenient method for using Jackson is to use Maven repositories and build/deploy system that can access versions there. But here are quick links to publish directories for cases where manual jar installation is necessary.

### Stable versions

Note: designation in parenthesis indicates whether new patch releases may be issued for branch -- typically we try to keep 2 open branches.

* [2.12.0](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.12.0/jackson-databind-2.12.0.jar) (29-Nov-2020) (open branch)
* [2.11.3](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.11.3/jackson-databind-2.11.3.jar) (02-Oct-2020) (open branch)
* [2.10.5](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.10.5/jackson-databind-2.10.5.jar) (21-Jul-2020) (open branch) 
* [2.9.10](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.9.10/jackson-databind-2.9.10.jar) (September 2019) (open branch, until December 31, 2020)
* [2.8.9](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.8.9/jackson-databind-2.8.9.jar) (12-Jun-2017) (closed branch)
* [2.7.9](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.7.9/jackson-databind-2.7.9.jar) (04-Feb-2017) (closed branch)
* [2.6.7](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.6.7/jackson-databind-2.6.7.jar) (05-Jun-2016) (closed branch)
* for older releases, check out http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind directly

### Snapshots

Snapshots can be found from Sonatype Maven Snapshot repository:

```xml
<snapshotRepository>
  <id>sonatype-nexus-snapshots</id>
  <name>Sonatype Nexus Snapshots</name>
  <url>https://oss.sonatype.org/content/repositories/snapshots</url>
</snapshotRepository>
```
