# TOAST TK Examples

Toast comes with a set of examples that you can find in the [Example Project Home Page](https://github.com/synaptix-labs/toast-tk-examples). 

# Integrate Toast in a Maven Project

This part explain how to integrate toast in an existing project.

1) Toast is built with `Java8`. It's the JDK required in the target project.  
2) Update the project `pom.xml` with the repository and the toast runtime depedency:
- **Synaptix Snapshot repository** (Toast is currently in SNAPSHOT Only)
```
<repository>
  <id>synaptix-snapshots-repository</id>
  <url>http://nexus.synaptix-labs.com/content/repositories/snapshots/</url>
</repository>
```

- **Toast Runtime dependency** (Toast is currently in SNAPSHOT Only)
```
<dependency>
  <groupId>com.synaptix.toast</groupId>
  <artifactId>toast-tk-runtime</artifactId>
  <version>1.0.0-SNAPSHOT</version>
</dependency>
```
3) Create a scenario: [<<wiki page>>](https://github.com/synaptix-labs/toast-tk-engine/wiki/how-to-create-a-scenario)
4) Create required ActionAdapters and Actions: [<<<wiki page>>](https://github.com/synaptix-labs/toast-tk-engine/wiki/how-to-declare-new-actions)