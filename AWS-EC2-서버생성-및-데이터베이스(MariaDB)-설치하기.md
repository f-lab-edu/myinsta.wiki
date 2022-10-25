# 정의
* Amazon Web Service에서 제공하는 원격 서버

# EC2 Server Set up
1. AWS 계정 생성
2. Key-pair 생성
* ![](https://user-images.githubusercontent.com/16884433/197421489-c9282ad6-7535-4d8f-a302-7a9c81290891.png)
* key-pair란 원격 서버 접속을 위해 .pem나 .ppk의 확장자를 가지는 사용자 인증을 위한 키를 생성하는 과정
* https://www.openssh.com/
* https://www.putty.org/
* SSH를 사용하여 서버에 접속시 접속시 mac에서는 pem을 이용하여 접속, window에서는 ppk를 이용하여 접속한다.
3. 보안그룹 생성
* ![](https://user-images.githubusercontent.com/16884433/197421484-570b8f11-3af1-47da-9629-e7bc862984c1.png)
* 외부에서 접속을 가능하도록할 IP를 정의가능 
* 내 컴퓨터에서만 접속 가능하도록 할수있음
4. 서버 생성후 접속

# Access EC2 Server
1. SSH 접속 프로그램 다운로드
2. chmod 400 key-pair-name.pem 실행
* ![](https://user-images.githubusercontent.com/16884433/197422609-a168dd90-e3cc-48c4-8934-4ba8271db8fc.png)
3. ssh 명령어 사용하여 접속하기
* ![](https://user-images.githubusercontent.com/16884433/197422608-1325bc95-2b6f-42a4-9ccf-ae1c8089fa59.png)

# DB installing( MariaDB )
1. sudo apt update ( 설치 가능한 패키지 리스트 업데이트 )
* ![](https://user-images.githubusercontent.com/16884433/197424578-2214666f-57f8-4796-9244-dbaeac61290a.png)
2. sudo apt install mariadb-server( MariaDB 설치해주기 )
* ![](https://user-images.githubusercontent.com/16884433/197424594-6eef01fb-70db-439a-93af-e2e2af5c337c.png)
3. sudo apt install mariadb-client( MariaDB 사용 툴 설치해 주기 )
* ![](https://user-images.githubusercontent.com/16884433/197424606-35264153-7e30-494f-8076-9645fd6370ee.png)
4. 설치 완료후 myslq_secure_installation을 통해 데이터베이스 접속 계정 보안 관리 해주기
* ![](https://user-images.githubusercontent.com/16884433/197424641-ceb2a60d-2749-475f-93ff-a33d49cbbb43.png)
* ![](https://user-images.githubusercontent.com/16884433/197424647-c988f175-4f23-4aec-ae9f-19cb84b87af4.png)
* root_user 암호 생성, 익명 계정 및 테스트 데이터베이스 인스턴스삭제, 워크벤치를 사용할것 이므로 원격 접속을 허용 해둔 설정.

# MySQL WorkBench를 통하여 접속하기
1. Oracle 계정 생성후 MySQL workbench download
* https://dev.mysql.com/downloads/workbench/
2. MySQL Workbench Connnection Setup
* ![](https://user-images.githubusercontent.com/16884433/197440764-cccae3cd-2c14-4069-b0a6-23489f0575dc.png)
3. Connect
* ![](https://user-images.githubusercontent.com/16884433/197440925-a85a654c-cdc6-46ac-8875-79109be98991.png)

# MariaDB 개발용 계정 생성하기
1. MariaDB root 계정으로 실행
* ![](https://user-images.githubusercontent.com/16884433/197752431-cd98c341-7c0b-45c2-901e-90d226ddc30a.png)
2. 계정 생성
* ![](https://user-images.githubusercontent.com/16884433/197752711-2f130e85-3492-4123-966a-ae632e9ae4a7.png)
3. 권한 부여
* ![](https://user-images.githubusercontent.com/16884433/197752774-27cee5fb-ee80-484f-b703-12ba7173636e.png)
4. 생성된 계정 확인
* ![](https://user-images.githubusercontent.com/16884433/197752813-3263b0b3-f45b-467d-a34b-19f240d6c6c7.png)
5. 부여된 권한 확인
* ![](https://user-images.githubusercontent.com/16884433/197752865-6af02b65-bb5c-449a-9416-a24f5f6c668e.png)

# 참조 링크 
* https://docs.aws.amazon.com/ko_kr/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html
* https://mariadb.com/kb/en/installing-mariadb-deb-files/
* https://mariadb.com/kb/en/mysql_secure_installation/
* https://mariadb.com/kb/en/create-user/
* https://mariadb.com/kb/en/grant/
