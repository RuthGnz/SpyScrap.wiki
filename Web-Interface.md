# Web Interface 

It's beautiful the GUI you can use to interact with the SpyScrap core.

![alt text](https://github.com/RuthGnz/SpyScrap/blob/master/GUI.png)


## Installation

Docker and docker-compose must be installed first.

```bash
cd web
docker-compose up
```
Once the images are built, open the browser:
```
http:\\localhost
```
**For searching in Tinder you must put the database.db file created using the CLI in the volume inside the folder:**

```
SpyScrap\web\data
```
You will also find in this folder the results of all your searches on the web interface.

## Usage & Results Examples

### Tinder

Tinder is an special case for SpyScrap since you can search directly on the app. You must have used the CLI first to get the sqlite database and put it inside the docker volume on the GUI as the usage instructions indicates.

![](https://github.com/RuthGnz/SpyScrap/blob/master/wiki/08-wiki.png)

However, once you have that configured you can start looking for people by name or by company, even you can put an image and wait if the person you are searching is on the social network.

### Google
![](https://github.com/RuthGnz/SpyScrap/blob/master/wiki/09-wiki.png)
### Yandex
![](https://github.com/RuthGnz/SpyScrap/blob/master/wiki/10-wiki.png)
### Final Score
![](https://github.com/RuthGnz/SpyScrap/blob/master/wiki/11-wiki.png)

