# Projekte für STARDUST

## Anforderungen an die Projekte

* min. 4 Jahre alt
* min. 20 KLOC
* ähnliche Technologien
* Testumgebung einfach aufzusetzen
* Coverage pro Testfall messbar
* Coverage relativ schnell erfassbar

## Festlegung auf Technologien der Projekte

* Java, da es viele qualitiv hochwertige und weit eingesetzte Projekte gibt
* Maven, um Erstellung der Testumgebung zu vereinfachen
* JUnit, da am weitesten verbreitet

## Mögliche Frameworks/Tools

### Aufsetzung der Testumgebung

* Travis lokal laufen lassen, um Testumgebung aufzusetzen

    * PRO Viele Projekt abgedeckt,
    * CONTRA aber vermutlich mehr im Javascript/Ruby-Bereich
    * CONTRA Nicht ganz trivial einzurichten

* Maven-Projekt auschecken und `mvn verify` ausführen

    * PRO Sehr einfach
    * CONTRA evtl. nicht alle Abhängigkeiten installiert (native Pakete ...) - do research!



## Projekte

| Projekt | Since | Size | SCM | Issues |
| -------- | -------- | -------- | -------- | -------- |
| [Apache Commons](http://commons.apache.org/) | 2002 | 275 files | [https://github.com/apache/commons-lang](Github) | [Jira](https://issues.apache.org/jira/browse/LANG) |

*  
    * Age: since 2002
    * Size: 275 code files in lang, many more components
    * Bugtracker: Jira, https://issues.apache.org/jira/browse/LANG

* Google Guava 
    * Age: since 2009
    * Size: ?
    * Bugtracker: Google Code, https://code.google.com/p/guava-libraries/issues/list
    * Source Code: SVN, https://code.google.com/p/guava-libraries/source/browse/

* log4j http://logging.apache.org/log4j
    * Age: since 1996, version 2.0 since 2014
    * Size: ?
    * Bugtracker 1.2: Bugzilla, https://issues.apache.org/bugzilla/describecomponents.cgi?product=Log4j
    * Bugtarcker 2.x: Jira, https://issues.apache.org/jira/browse/LOG4J2/

* h2
    * Bugtracker: Google Code, https://code.google.com/p/h2database/issues/list (but only bugs reported by third parties)
    * Source Code: SVN, https://code.google.com/p/h2database/source/browse/

* Maven
    * Age: since 2003
    * Size: ?
    * Bugtracker: Jira, http://maven.apache.org/issue-tracking.html
    * Source Code: Git, http://maven.apache.org/source-repository.html

* Ehcache 2.x
    * Age: ?
    * Size: ?
    * Source Code: SVN, http://ehcache.org/code/source-repository
    * Bug Tracker: Jira, https://jira.terracotta.org/jira/browse/EHC/

* Glassfish
    * Age: since 2006
    * Size: ?
    * Source Code: SVN, https://java.net/projects/glassfish/sources/svn/show
    * Bug Tracker: Jira, https://java.net/jira/browse/GLASSFISH

* Weld
    * Age: since 2008
    * Size: ?
    * Source Code: Git, https://github.com/weld/core
    * Bug Tracker: Jira, https://issues.jboss.org/browse/WELD

* Hibernate
    * Age: in git since 2007
    * Size: ?
    * Source Code: Git, https://github.com/hibernate/hibernate-orm
    * Bug Tracker: Jira, https://hibernate.atlassian.net/browse/HHH