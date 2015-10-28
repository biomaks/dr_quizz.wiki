`git clone https://github.com/biomaks/dr_quizz.wiki.git application`

`cp application/Dockerfile .`

```
\folder
 - \application
 - Dockerfile
```


`docker build -t biomaks/dr_quizz:0.06 .`

`docker run -d --name dr_quizz -p 5000:5000 <image id> python run_prod.py`

`docker commit <container id> biomaks/dr_quizz:0.06`