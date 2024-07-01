# 내 정보 수정 통신 이슈

* 문제상황
내 정보 수정 페이지에서 수정을 하면 xcode에서 통신 성공하는 로그는 찍히지만 서버에서 반응이 없는 문제가 발생함
페이지 별로 뜯어보니 <br/>
수정 된 데이터가 postman을 통해서 확인해보았을 때 get이 되지 않음을 확인하고 단순 페이지 리로드 이슈가 아닌 통신 문제임을 파악함

* 트러블 원인 추론

**내 정보를 수정 하고 조회하는 api는 다음과 같았다**
<img width="1293" alt="스크린샷 2024-07-01 오전 9 44 28" src="https://github.com/encore-full-stack-5/IOS_TODO_FE/assets/163789199/7338fc88-566e-421b-a6a8-431517d79773">

**put 요청을 보냈을 때 아래와 같이 로그는 찍혔지만 서버에서 조회가 안되는 상황**
```
Request JSON String: {"userPublicScope":false, 
"image":"https:\/\/storage.googleapis.com\/download\/storage\/v1\/b\/bootjar_gcs\/o\/b5e7f348-73d6-407c-b869-b5a2caa2431b.jpg?generation=1719745734621465&alt=media","nickname":"ㅁㅁㅁㅁㅁ"}
Full Response: success(Optional(13 bytes))
Success response data: Optional(13 bytes)
```

완전히 서버와 통신이 안되는걸까 고민하던 중 이미지만 put, get이 되는 것을 확인함
-> nickname, email, userPublicScope는 myinfoedit페이지에서 수정하지만 image는 mypage에서 수정한다는 차이가 있었음
이로인해 통신 코드보다는 JSON 형식의 소통 방식에 문제가 있을 수 있다고 판단하고 다시 api를 참고하여 nickname, email, userPublicScope, image를 하나씩 점검하기 시작함

* 문제코드




* 해결 방법
