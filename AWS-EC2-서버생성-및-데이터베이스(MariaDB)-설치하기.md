# 정의
* Amazon Web Service에서 제공하는 원격 서버

# Set up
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

# 접속하기
1. SSH 접속 프로그램 다운로드
2. chmod 400 key-pair-name.pem 실행
* ![](https://user-images.githubusercontent.com/16884433/197422609-a168dd90-e3cc-48c4-8934-4ba8271db8fc.png)
3. ssh 명령어 사용하여 접속하기
* ![](https://user-images.githubusercontent.com/16884433/197422608-1325bc95-2b6f-42a4-9ccf-ae1c8089fa59.png)

# 데이터베이스(MariaDB 설치해주기)




* 참조 링크 https://docs.aws.amazon.com/ko_kr/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html
