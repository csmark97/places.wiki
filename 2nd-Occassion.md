# Week 4, 24-sep
## 2018

### Automatikus build eszközök.
_Maven, Gradle._

**A projekthez hozzá lett adva: Maven.**

Függőségek a pom.xml fájlban. POM, azaz a Projekt Objektummodell (angolul: Project Object Model). Egy POM egy buildelendő projektet ír le és annak függőségeit. Az egyes lépéseket céloknak, angolul goal-oknak nevezik. Vannak előre definiált célok a tipikus feladatokra, mint például a kód fordítása és csomagolása, de a felhasználónak lehetősége van saját célokat is definiálni a projektspecifikus lépések végrehajtására.

**Egy Maven projekt életciklusa a következő goal-okból áll:**

![image](https://user-images.githubusercontent.com/36475822/46607103-fe7ee380-caff-11e8-9bd3-9deaafc8a18a.png)

Forrás: https://hu.wikipedia.org/wiki/Apache_Maven

### JUnit tesztelés
_JUnit egy egységteszt keretrendszer Java programozási nyelvhez._

**Tipikus konvenciók:**
* Test class name: [Unit_name]Test
* Test method name:
  * [Method]_[StateUnderTest]_[ExpectedBehavior]
  * [Method]_[WhatItDoes]_[IfTheseConditionsApply]
  * [TheFunctionalityUnderTest]

**JUnit annotációk:**
* @Test: Definition of a test method
* @Before: Invoked before every test cases.
* @After: Invoked after every test case.
* @BeforeClass: Invoked before all test cases found in a test class (thus, test cases may affect each other).
* @AfterClass: Invoked after all test cases found in a test class (e.g., deleting a global state).
* @Ignore: Omitting the given test case from execution.
* @Test(expected=IllegalArgumentException.class): A test case with this annotation only passes, when IllegalArgumentException is thrown.
* @Test(timeout=100): A test case with this annotation will fail when the execution requires more than 100 ms to finish.

**Kódfedettség mérése:**

EclEmma-t használtam hozzá. Próbáljunk meg jó teszteket írni. Olyan funkciókat teszteljünk, amelyek el is romolhatnak (nem getter, setter).
További eszközök a kódfesettség méréséhez: OpenCover, JaCoCo, Clover.



