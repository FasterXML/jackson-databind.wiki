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

### Developer-oriented

* [(Json)Deserializer Discovery (Jackson 2.x)](Deserializer-Discovery-2.x)

## Javadocs

* v2.x Javadoc for [jackson-databind](https://www.javadoc.io/doc/com.fasterxml.jackson.core/jackson-databind/latest)
* v1.x Javadoc for [jackson-mapper-asl](https://www.javadoc.io/doc/org.codehaus.jackson/jackson-mapper-asl/1.9.13) (previous name for this component)

## External

* [Cowtowncoder Blog on Medium](https://cowtowncoder.medium.com/) has many Jackson- and Java-related entries
* [old CowTalk Blog (<= 2013)](https://cowtowncoder.com/blog/blog.html) has many Jackson-related entries

## Download

The most convenient method for using Jackson is to use Maven repositories and build/deploy system that can access versions there. But here are quick links to publish directories for cases where manual jar installation is necessary.

### Stable versions

(DEPRECATED)

Note: designation in parenthesis indicates whether new patch releases may be issued for branch -- typically we try to keep 2 open branches.

* [2.21.0](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.21.0/jackson-databind-2.21.0.jar) (Jan 2026) (open branch, LTS)
* [2.20.2](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.20.2/jackson-databind-2.20.2.jar) (Jan 2026) (open branch)
* [2.19.4](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.19.4/jackson-databind-2.19.4.jar) (Oct 2025) (closed branch)
* [2.18.5](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.18.5/jackson-databind-2.18.5.jar) (Oct 2025) (open branch, LTS)
* [2.17.3](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.17.3/jackson-databind-2.17.3.jar) (Nov 2024) (closed branch)
* [2.16.2](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.16.2/jackson-databind-2.16.2.jar) (Mar 2024) (closed branch)
* [2.15.4](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.15.4/jackson-databind-2.15.4.jar) (Feb 2024) (closed branch)
* [2.14.3](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.14.3/jackson-databind-2.14.3.jar) (May 2023) (closed branch)
* [2.13.5](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.13.5/jackson-databind-2.13.5.jar) (Jan 2023) (closed branch)
* [2.12.7](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.12.7/jackson-databind-2.12.7.jar) (May 2022) (closed branch)
* [2.11.4](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.11.4/jackson-databind-2.11.4.jar) (December 2020) (closed branch)
* [2.10.5](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.10.5/jackson-databind-2.10.5.jar) (July 2020) (closed branch) 
* [2.9.10](https://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind/2.9.10/jackson-databind-2.9.10.jar) (September 2019) (closed branch)
* for older releases, check out http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-databind directly

### Snapshots

Snapshots can be found from Sonatype Maven Snapshot repository:

```xml
  <repository>
    <id>central-snapshots</id>
    <name>Sonatype Central Portal (snapshots)</name>
    <url>https://central.sonatype.com/repository/maven-snapshots</url>
    <releases><enabled>false</enabled></releases>
    <snapshots><enabled>true</enabled></snapshots>
  </repository>
```
