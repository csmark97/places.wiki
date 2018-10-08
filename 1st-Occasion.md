# Week 3, 17-sep
## 2018

### A devops lifecycle / toolchain áttekintése.
![devops](https://user-images.githubusercontent.com/36475822/46606404-418b8780-cafd-11e8-8407-3b6496acfbed.PNG)

### Cloud Native Computing Foundation
![cloudnativecomp](https://user-images.githubusercontent.com/36475822/46606511-be1e6600-cafd-11e8-9fec-b04da439ab3e.png)

### Gitflow Workflow
_A git flow egy olyan módszertan, ami meghatározza, milyen menetrend szerint kell az új funkciók fejlesztésének történnie._

**Komplett példa:**

![image](https://user-images.githubusercontent.com/36475822/46606564-eb6b1400-cafd-11e8-8b9e-cad4156f8a70.png)

**The overall flow of Gitflow is:**

1. A develop branch is created from master
2. A release branch is created from develop
3. Feature branches are created from develop
4. When a feature is complete it is merged into the develop branch
5. When the release branch is done it is merged into develop and master
6. If an issue in master is detected a hotfix branch is created from master
7. Once the hotfix is complete it is merged to both develop and master

