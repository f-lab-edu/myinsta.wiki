# 정의
* Amazon Web Service에서 제공하는 원격 서버
# Set up
1. AWS 계정 생성
2. Key-pair 생성
* key-pair란 원격 서버 접속을 위해 .pem나 .ppk의 확장자를 가지는 사용자 인증을 위한 키를 생성하는 과정
* https://www.openssh.com/
* https://www.putty.org/
* SSH를 사용하여 서버에 접속시 접속시 mac에서는 pem을 이용하여 접속, window에서는 ppk를 이용하여 접속한다.
3. 보안그룹 생성
* 외부에서 접속을 가능하도록할 IP를 정의가능 
* 내 컴퓨터에서만 접속 가능하도록 할수있음
4. 서버 생성후 접속


* 참조 링크 https://docs.aws.amazon.com/ko_kr/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html
