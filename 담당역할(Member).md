# :pushpin:  회원가입
DAO : [MemberDAO](https://github.com/HISHJ/wosin_prj/blob/main/group2_prj/src/main/java/kr/co/sist/dao/MemberDAO.java)
<br>
<br>

### :heavy_check_mark: 회원가입
- ID를 PK로 설정하여 중복 가입을 막기 위해 Ajax를 사용하여 사용자가 ID를 입력 시 이미 가입된 아이디인지 아닌지 입력하는 동시에 Text를 뿌려준다.
- jQuery를 사용하여 비밀번호칸에 적힌 문자와 비밀번호확인칸에 적힌 문자가 같은지 입력하는 동시에 Text로 뿌려준다.
- 주소 API를 연동하여 사용자의 주소를 입력할 수 있게 해준다.
- 회원가입 버튼 클릭시 board form에 있는 내용을 post방식으로 signup_process.jsp로 전송한다.
- 동시에 동일한 아이디가 입력되어도 한 개만 DB에 추가할수 있게 해준다. 
- ID,PW,회원의 중요한 정보를 암호화 한 다음 DB에 추가한다. 
- 회원가입 완료 페이지로 이동한다.

### :desktop_computer: code

[signup.jsp](https://github.com/HISHJ/wosin_prj/blob/main/group2_prj/src/main/webapp/signUp/signup.jsp)
[signup_process.jsp](https://github.com/HISHJ/wosin_prj/blob/main/group2_prj/src/main/webapp/signUp/signup_process.jsp)
[id_dup2.jsp(아이디중복검사)](https://github.com/HISHJ/wosin_prj/blob/main/group2_prj/src/main/webapp/signUp/id_dup2.jsp)

