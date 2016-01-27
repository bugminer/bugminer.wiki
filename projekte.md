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

| Projekt | Since | Size | SCM | Issues | Notes
| -------- | -------- | -------- | -------- | -------- | -------- |
| [Apache Commons Lang](http://commons.apache.org/) | 2002 | 64 KLOC | [Github](https://github.com/apache/commons-lang) | [Jira](https://issues.apache.org/jira/browse/LANG) |
| [Google Guava](https://github.com/google/guava) | 2009 | 262 KLOC | [Github](https://github.com/google/guava) | [Google Code](https://code.google.com/p/guava-libraries/issues/list), now [Github](https://github.com/google/guava/issues) |
| [Weld](https://github.com/weld/core) | 2008 | 114 KLOC | [Github](https://github.com/weld/core) | [Jira](https://issues.jboss.org/browse/WELD) |
| [Hibernate ORM](https://github.com/hibernate/hibernate-orm) | 2007 | 481 KLOC Java + 52 KLOC XML | [Github](https://github.com/hibernate/hibernate-orm) | [Jira](https://hibernate.atlassian.net/browse/HHH) | Gradle |
| [JGit](http://www.eclipse.org/jgit) | 2009 | 144 KLOC | [Git](https://github.com/eclipse/jgit) | [Bugzilla](https://bugs.eclipse.org/bugs/buglist.cgi?query_format=advanced&short_desc_type=allwordssubstr&short_desc=&classification=Technology&product=JGit&long_desc_type=allwordssubstr&long_desc=&bug_file_loc_type=allwordssubstr&bug_file_loc=&status_whiteboard_type=allwordssubstr&status_whiteboard=&keywords_type=allwords&keywords=&bug_status=NEW&bug_status=ASSIGNED&bug_status=REOPENED&emailtype1=exact&email1=&emailtype2=substring&email2=&bugidtype=include&bug_id=&votes=&chfieldfrom=&chfieldto=Now&chfieldvalue=&cmdtype=doit&order=Reuse+same+sort+as+last+time&field0-0-0=noop&type0-0-0=noop&value0-0-0=)
| [Grizzly](https://grizzly.java.net/) | 2009 | 143 KLOC | [Git](https://grizzly.java.net/scm.html) (java.net account required), [inofficial mirror](https://github.com/GrizzlyNIO/grizzly-mirror) | [Jira](https://java.net/jira/browse/GRIZZLY) |
| [JUnit](https://github.com/junit-team/junit) | 2000 | 25 KLOC | [Github](https://github.com/junit-team/junit) | [Github](https://github.com/junit-team/junit/issues) |
| [spring framework](https://github.com/spring-projects/spring-framework) | 2008 | 491 KLOC | [Github](https://github.com/spring-projects/spring-framework) | [Jira](https://jira.spring.io/browse/SPR) | Gradle
| [elasticsearch](https://github.com/elasticsearch/elasticsearch) | 2010 | 412 KLOC | [Github](https://github.com/elasticsearch/elasticsearch) | [Github](https://github.com/elasticsearch/elasticsearch/issues)
| [Jenkins](http://jenkins-ci.org/) | 2006 | 105 KLOC | [Github](https://github.com/jenkinsci/jenkins) | [Jira](https://issues.jenkins-ci.org/browse/JENKINS)
| [Apache-Ivy](http://ant.apache.org/) | 2005 | 291 KLOC | [Git](https://git-wip-us.apache.org/repos/asf/ant-ivy.git) | [Jira](http://issues.apache.org/jira/browse/IVY)| ant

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