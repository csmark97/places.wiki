# Week 7, 15-oct
## 2018

### Docker

* Telepítés
![image](https://user-images.githubusercontent.com/36475822/47648652-eb998500-db7a-11e8-8438-d152f8f1c6c4.png)

* Verziószám csekkolása

`docker --version`

![image](https://user-images.githubusercontent.com/36475822/47649168-abd39d00-db7c-11e8-94ce-298e7d470e03.png)

* Hello World image

`docker run hello-world`

![image](https://user-images.githubusercontent.com/36475822/47649248-f228fc00-db7c-11e8-8e5e-461f88d39037.png)

* Néhány alap command

A letöltött docker image-ek listázása --> `docker image ls` 

Containerek listázása --> `docker container ls --all`

Help --> > docker --help

![image](https://user-images.githubusercontent.com/36475822/47649330-3fa56900-db7d-11e8-9a21-7f864a757c4d.png)

### Build és run kipróbálása példaprogrammal (python)

Nem a Places alkalmazást használtam hozzá, hanem a Docker hivatalos oldalán is megtalálható 'friendlyhello' programot használtam. 

* Build: 
`docker build -t friendlyhello .` 

![image](https://user-images.githubusercontent.com/36475822/47972105-fc755980-e098-11e8-94a8-b673c7c82836.png)

* Run:
`docker run -p 4000:80 friendlyhello`

![image](https://user-images.githubusercontent.com/36475822/47972123-3e9e9b00-e099-11e8-9f72-01f1e7cfdd5f.png)

A run parancs után a localhost:4000-en fut a program.

![image](https://user-images.githubusercontent.com/36475822/47972130-5b3ad300-e099-11e8-94a0-4a8ee6467302.png)

* Leállítás:

![image](https://user-images.githubusercontent.com/36475822/47972153-9f2dd800-e099-11e8-9544-d983c96b55f8.png)

* Segítség:

https://docs.docker.com/get-started/part2/#run-the-app