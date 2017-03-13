# TOAST TK Examples

Toast comes with a set of examples that you can find in the [Example Project Home Page](https://github.com/synaptix-labs/toast-tk-examples). 

# Integrate Toast in a Maven Project

This part explains how to integrate toast in an existing project.

1) Toast is built with `Java8`. It's the JDK required in the target project.  
2) Update the project `pom.xml` with the repository and the toast runtime depedency:

- **Toast Runtime dependency**
```
<dependency>
  <groupId>io.toast-tk</groupId>
  <artifactId>toast-tk-runtime</artifactId>
  <version>0.1.4</version>
</dependency>
```
3) Create a scenario: [wiki page](https://github.com/synaptix-labs/toast-tk-engine/wiki/how-to-create-a-scenario)  
4) Create required ActionAdapters and Actions: [wiki page](https://github.com/synaptix-labs/toast-tk-engine/wiki/how-to-declare-new-actions)