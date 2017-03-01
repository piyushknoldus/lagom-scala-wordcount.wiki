Tools Integrated : -

**1) Sbt-Depedency-Graph**

It helps in visualizing your project's dependencies.

It helps to show the 'dependencyTree': an ASCII tree representation of the project's dependencies .

Here you can run the command **sbt dependencyGraph** to shows an ASCII graph of the project's dependencies on the sbt console .



**2) Sbt-ScalaStyle**

Scalastyle examines your Scala code and indicates potential problems with it. If you have come across Checkstyle for Java, then you’ll have a good idea what scalastyle is. Except that it’s for Scala obviously.

In this project you can run the command **sbt scalastyle** from sbt console . The output is created at the target folder of your project directory.


**3) Sbt-Scapegoat**

sbt-scapegoat is a plugin for SBT that integrates the scapegoat static code analysis library . 
Scala static code analyzer, what is more colloquially known as a code lint tool or linter. Scapegoat works in a similar vein to Java's FindBugs or checkstyle, or Scala's Scalastyle.

A static code analyzer is a tool that flag suspicious language usage in code. This can include behavior likely to lead or bugs, non idiomatic usage of a language, or just code that doesn't conform to specified style guidelines.


In this project you can run the command **sbt scapegoat** from sbt console . The output is created at the <target-scala_version-/scapegoat-report/scapegoat.html> folder of your project directory.


**4) Sbt-Coverage**

sbt-scoverage is a plugin for SBT that integrates the scoverage code coverage library. 
scoverage is a free Apache licensed code coverage tool for scala that offers statement and branch coverage. scoverage is available for sbt, maven, and gradle.

In this project you can run the command  **sbt clean coverage test** followed by **sbt coverageReport** from the console .


**5) Sbt-CPD (Copy-Paste-Detector)**

This SBT plug-in enables you to analyze your code with the help of the great PMD Copy/Paste Detector tool. It defines a cpd sbt action for that purpose.

In this project you can run the command  **sbt cpd** from the console .