Welcome to the com.castsoftware.uc.jee.envprofiles wiki!
# Introduction
This extension groups several existing environment profiles useful in the context of JEE analysis.
Each environment profiles is kept separate because the import depends on the application analyzed and on the AIP version used (several of these env profiles have been integrated in standard env profiles: JAXB in 8.2.0, Bean Validation in 8.2.3,...).

# Content

## Parametrization
1. EnvProf JBoss Seam parametrization - v2.1.0.aex
1. EnvProf JSE org.w3c.dom parametrization.aex
1. EnvProf SLF4J parametrization - v2.1.0.aex
1. EnvProf Spring 3.x add-on for simpleJDBC parametrization.aex

## Annotations to ignore
1. EnvProf Bean Validation (JSR 303) annotations to ignore.aex
1. EnvProf EasyMock annotations to ignore.aex
1. EnvProf JAXB annotations to ignore.aex
1. EnvProf JUnit 4.x annotations to ignore.aex
1. EnvProf Mockito 1.8.x annotations to ignore.aex
1. EnvProf PowerMock annotations to ignore.aex
1. EnvProf TestNG annotations to ignore.aex
1. EnvProf XStream annotations to ignore.aex

Detailed documentation is provided as individual PDF in folder *0. Documentation*

| Env. profile name             | classpath | param. | annot. | promoted in std AIP env profile since version |
| ---------------------------- |:---------:|:---------------:|:-----------:| :------------------------------------------|
| JBoss Seam parametrization      | -      | X               | -           | **JEE 1.0.3** |
| JSE org.w3c.dom parametrization | -      | X               | -           | **JEE 1.0.3** |
| SLF4J parametrization           | -      | X               | -           | **JEE 1.0.3** |
|EnvProf Spring 3.x add-on for simpleJDBC parametrization| -| X  | -       | **AIP 8.1.2** check for other branches|
| Bean Validation (JSR 303) annotations to ignore | -  | - | X             | **AIP 8.2.3** |
| EasyMock annotations to ignore                  | -  | - | X             | **JEE 1.0.3** |
| JAXB annotations to ignore                      | -  | - | X             | **AIP 8.2.0** |
| JUnit 4.x annotations to ignore                 | -  | - | X             | **JEE 1.0.2** |
| Mockito 1.8.x annotations to ignore             | -  | - | X             | **JEE 1.0.3** |
| PowerMock annotations to ignore                 | -  | - | X             | **JEE 1.0.3** |
| TestNG annotations to ignore                    | -  | - | X             | **JEE 1.0.3** |
| XStream annotations to ignore                   | -  | - | X             | **JEE 1.0.3** |

# CAST AIP compatibility

All AIP versions AIP 7.0.x to 8.2.x are supported.
As depicted in above table, all these Env. profiles have been **promoted** to JEE 1.0.2 or 1.0.3, part of AIp 8.3.x, so this collection of env. profiles becomes totally without purpose starting with **AIP 8.3.1 + JEE 1.0.3**. 

# Installation instructions

**Import** Edit Analysis Service, and use *tab Environment Profile / Import...* to import the .aex file(s) provided in folder *9. Env_Prof*.

**Add** the needed custom environment profile(s) at Application level :

**Edit** Application

go to **Frameworks panel**

in **Custom J2EE Environment profiles** , click **Add...** , and **select** the env profile(s) in the list.

# What results can you expect?

## With env profiles with NoLink parametrization :
These parametrization rules will prevent External Link engine (grep tool) to draw Use links towards DB objects whose name are found in argument's strings. This will avoid to overcrowd the list of dynamic links the AI admin has to validate in DLM (Dynamic Link Manager).

## With env profiles with useLink parametrization (Spring 3.x add-on for simpleJDBC parametrization):
These parametrization rules allow correct useLink from Java to the target DB objects for application using Spring simpleJdbcTemplate methods. Note that application can use both JdbcTemplate and simpleJdbcTemplate classes.

## With env profiles with annotations to ignore :
The JEE analysis log will be cleaner : ignored annotations are no longer reported as Warning, thus simplifying the reading.
