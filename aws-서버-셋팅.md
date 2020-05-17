1. aws ec2 서버 생성 (ubuntu 16.04)

2. pem 파일 생성 후 다운로드 

3. puttygen 실행 → pem파일 load

->savePrivateKey 클릭(ppk 키생성)

4. filezilla(ftp) 상단 edit탭 클릭-> settings ->sftp에 add key file(ppk파일 경로)

→ ec2 서버 아이피 등록 및 키 경로 추가

5. putty 실행 -->putty configuration의 SSH 하위Auth 탭에 ppk 파일 경로등록

->session탭으로 이동 후 서버 아이피등록후 open 클릭 → 첫 접속 네임은 ubuntu

