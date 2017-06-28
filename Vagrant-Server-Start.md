서버 동작

1. C:\Users\hub_dev_1\Desktop\Dev\Pever\Git\server\luida-server\vagrant 폴더로 들어와 git bash 실행

2. vagrant up(서버 시작)

3. vagrant ssh(서버 접속)

4. cd luida (luida 폴더 이동)

5. git pull origin master (최신버전으로 업데이트)

6. sudo pip3 install -r requirements.txt (필요한 패키지 설치)

7. python3 app.py(웹서버 실행)

8. 컨트롤 C (웹서버 종료)

9. sudo shutdown -h now (서버 종료. 꼭 하기)

10. vagrant halt (서버 종료. 꼭 하기)


<mysql 접속>
 mysql -u luida(아이디) -p luida(비번)
<접속 종료>
 \q

<명령어>
cd ~ 홈이동
history | grep 검색할 단어
sudo 가 앞에 붙으면 관리자 권한으로 실행