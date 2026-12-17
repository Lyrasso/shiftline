запускается в Docker через Nginx.



&#x20;Что нужно установить



\- Git

\- Docker Desktop (должен быть запущен)



&#x20;Запуск



1\. Склонировать репозиторий:



&#x20;  git clone https://github.com/Lyrasso/shiftline.git

&#x20;  cd shiftline



2\. Собрать образ (команды выполнять из корня проекта):



&#x20;  docker build -t shiftline:1.0 .



3\. Запустить контейнер:



&#x20;  docker run -d --name shiftline -p 8080:80 shiftline:1.0



4\. Открыть в браузере: http://127.0.0.1:8080



