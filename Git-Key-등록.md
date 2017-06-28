## # 컴퓨터의 git key를 등록
 
 ssh-keygen -t rsa -b 4096 -C "yjlee@email.co.kr"
 
 홈으로 이동
 cd ~
 
 .ssh 폴더 이동
 cd .ssh
 
 실행해서 ssh_rsa 키 가져옴
 cat id_rsa.pub