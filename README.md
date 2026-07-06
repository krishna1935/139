Guide to Setup Jenkins inside Docker

Setup Docker Volume and Network

docker network create jenkins
docker volume create jenkins-data

Run Jenkins Container

docker run -d --name jenkins-server \
  --network jenkins \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins-data:/var/jenkins_home \
  jenkins/jenkins:lts


