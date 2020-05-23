DB 설치 및 와스 설치(ubuntu)


DB 설치(mariaDB)
```bash
 $ sudo netstat -antp | grep mysqlsudo vim /etc/mysql/mariadb.conf.d/50-server.cnfsudo service mysql restart

 $ create user 'user'@'localhost' identified by '1234';

 $ grant all privileges on *.* to 'user'@'%' identified by '1234'; # jdk, was 설치

 $ sudo add-apt-repository ppa:webupd8team/javasudo apt-get update

 $ sudo apt-get install openjdk-8-jdkjava -versionsudo apt-get install tomcat8ec2 
```
인스턴스 인바운드 규칙 8080 열것