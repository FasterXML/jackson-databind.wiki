# Jackson Core: Databind

## Licensing

Project is licensed under Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0.txt) like all official Jackson components.

## Documentation

### Reference manual

* [Databind-specific annotations](Databind-Annotations) (beyond core annotations)
* On/off features:
    * [MapperFeature](Mapper-Features)
    * [DeserializationFeature](Deserialization-Features)
    * [SerializationFeature](Serialization-Features)
    * [DatatypeFeature](DatatypeFeatures) (2.14+)
         * [EnumFeature](EnumFeatures)
         * [JsonNodeFeature](JsonNodeFeatures)

## Javadocs

### 2.x

* [2.14](https://fasterxml.github.io/jackson-databind/javadoc/2.14/)
* [2.13](https://fasterxml.github.io/jackson-databind/javadoc/2.13/)
* [2.12](https://fasterxml.github.io/jackson-databind/javadoc/2.12/)
* [2.11](https://fasterxml.github.io/jackson-databind/javadoc/2.11/)
* [2.10](https://fasterxml.github.io/jackson-databind/javadoc/2.10/)
* [2.9](https://fasterxml.github.io/jackson-databind/javadoc/2.9/)
* [2.8](https://fasterxml.github.io/jackson-databind/javadoc/2.8/)
* [2.7](https://fasterxml.github.io/jackson-databind/javadoc/2.7/)
* [2.6](https://fasterxml.github.io/jackson-databind/javadoc/2.6/)
* [2.5](https://fasterxml.github.io/jackson-databind/javadoc/2.5/)
* [2.4](https://fasterxml.github.io/jackson-databind/javadoc/2.4/)
* [2.3](https://fasterxml.github.io/jackson-databind/javadoc/2.3/)
* [2.2](https://fasterxml.github.io/jackson-databind/javadoc/2.2/)
* [2.1](https://fasterxml.github.io/jackson-databind/javadoc/2.1/)
* [2.0](https://fasterxml.github.io/jackson-databind/javadoc/2.0/)

### 1.x

(note: Jackson 1.x did NOT separate javadocs by component, so this includes ALL parts, streaming parser, mapper/databind, extensions)

* [1.9](http://FasterXML.github.io/jackson-databind/javadoc/1.9/)

## External

* [Cowtowncoder Blog on Medium](https://cowtowncoder.medium.com/) has many Jackson- and Java-related entries
* [old CowTalk Blog (<= 2013)](https://cowtowncoder.com/blog/blog.html) has many Jackson-related entries

## Download

The most convenient method for using Jackson is to use Maven repositories and build/deploy system that can access versions there. But here are quick links to publish directories for cases where manual jar installation is necessary.

### Stable versions

Note: designation in parenthesis indicates whether new patch releases may be issued for branch -- typically we try to keep 2 open branches.

* [2.14.0](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.14.0/jackson-databind2.14.0.jar) (November 2022) (open branch)
* [2.13.4](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.13.4/jackson-databind-2.13.4.jar) (September 2022) (open branch)
* [2.12.7](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.12.7/jackson-databind-2.12.7.jar) (May 2022) (closed branch)
* [2.11.4](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.11.4/jackson-databind-2.11.4.jar) (December 2020) (closed branch)
* [2.10.5](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.10.5/jackson-databind-2.10.5.jar) (July 2020) (closed branch) 
* [2.9.10](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.9.10/jackson-databind-2.9.10.jar) (September 2019) (closed branch)
* [2.8.9](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.8.9/jackson-databind-2.8.9.jar) (June 2017) (closed branch)
* [2.7.9](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.7.9/jackson-databind-2.7.9.jar) (February 2017) (closed branch)
* [2.6.7](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.6.7/jackson-databind-2.6.7.jar) (June 2016) (closed branch)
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
