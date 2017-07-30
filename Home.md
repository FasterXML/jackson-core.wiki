# Jackson Core: Streaming

## Licensing

Project is licensed under Apache License 2.0 (http://www.apache.org/licenses/LICENSE-2.0.txt) like all official Jackson components.

FasterXML also explicitly allows users to alternatively license component under [Lesser GPL (LGPL) 2.1](http://www.gnu.org/copyleft/lesser.html) up to and including version 2.2.
If so, they may want to repackage artifacts to reflect their choice of license to use.

## Documentation

Streaming API defines sets of simple on/off features:

* [JsonFactory.Feature](JsonFactory-Features)
* [JsonGenerator.Feature](JsonGenerator-Features)
* [JsonParser.Feature](JsonParser-Features)

## Javadocs

### 2.x

* [2.9](http://FasterXML.github.com/jackson-core/javadoc/2.9/)
* [[2.8 | http://FasterXML.github.com/jackson-core/javadoc/2.8/]]
* [[2.7 | http://FasterXML.github.com/jackson-core/javadoc/2.7/]]
* [[2.6 | http://FasterXML.github.com/jackson-core/javadoc/2.6/]]
* [[2.5 | http://FasterXML.github.com/jackson-core/javadoc/2.5/]]
* [[2.4 | http://FasterXML.github.com/jackson-core/javadoc/2.4/]]
* [[2.3 | http://FasterXML.github.com/jackson-core/javadoc/2.3.0/]]
* [[2.2 | http://FasterXML.github.com/jackson-core/javadoc/2.2.0/]]
* [[2.1 | http://FasterXML.github.com/jackson-core/javadoc/2.1.1/]]
* [[2.0 | http://FasterXML.github.com/jackson-core/javadoc/2.0.6/]]

### 1.x

(note: Jackson 1.x did NOT separate javadocs by component, so this includes ALL parts, streaming parser, mapper/databind, extensions)

* [1.9](http://FasterXML.github.com/jackson-core/javadoc/1.9/)

### Related

* [FasterXML Jackson Wiki](http://wiki.fasterxml.com/JacksonHome) has documentation for all Jackson 1.x modules (much of which is still relevant for 2.x as well)
* [Jackson-docs](https://github.com/FasterXML/jackson-docs) is the Jackson 2.x documentation hub
* [Jackson Github portal](../jackson) contains links to all official Jackson components

### External

* [CowTalk Blog](http://cowtowncoder.com/blog/blog.html) is a Blog specialized on Jackson
* [Jackson Users](http://jackson-users.ning.com) is a Jackson users' discussion forum

## Download

### Stable versions

Note: designation in parenthesis indicates whether new patch releases may be issued for branch -- typically we try to keep 2 open branches.

* 2.9 (open)
    * [2.9.0](http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.9.0/jackson-core-2.9.0.jar) (30-Jul-2017)
* 2.8 (open)
    * [2.8.9](http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.8.9/jackson-core-2.8.9.jar) (12-Jun-2017)
* 2.7 (open)
    * [2.7.9](http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.7.9/jackson-core-2.7.9.jar) (04-Feb-2017)
* 2.6 (closed)
    * [2.6.6](http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.6.6/jackson-core-2.6.6.jar) (05-Apr-2016)
* 2.5 (closed)
    * [2.5.5](http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.5.5/jackson-core-2.5.5.jar) (05-Dec-2015)
* 2.4 (closed)
    * [2.4.6](http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.4.6/jackson-core-2.4.6.jar) (23-Apr-2015)
* 2.3 (theoretically open -- long-term, last minor version with Scala 2.9 support)
 * [2.3.5](http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.3.5/jackson-core-2.3.5.jar ) (13-Jan-2015)
* 2.2
 * [2.2.4](http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.2.4/jackson-core-2.2.4.jar ) (10-Jun-2014)
* 2.1
 * [2.1.5](http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.1.5/jackson-core-2.1.5.jar ) (02-May-2013)
* 2.0
 * [[2.0.6 | http://repo1.maven.org/maven2/com/fasterxml/jackson/core/jackson-core/2.0.6/jackson-core-2.0.6.jar ]] (05-Sep-2012)

### Snapshots

Snapshots can be found from Sonatype Maven Snapshot repository:

```xml
<snapshotRepository>
  <id>sonatype-nexus-snapshots</id>
  <name>Sonatype Nexus Snapshots</name>
  <url>https://oss.sonatype.org/content/repositories/snapshots</url>
</snapshotRepository>
```

### Older versions (1.x)

For earlier (1.x) Jackson versions, go to the [[Old Download page | http://wiki.fasterxml.com/JacksonDownload]]
