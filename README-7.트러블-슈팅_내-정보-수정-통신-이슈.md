# 🚨 내 정보 수정 통신 이슈 - jaeyoon00

## 🛠️ 문제상황
내 정보 수정 페이지에서 수정을 하면 xcode에서 통신 성공하는 로그는 찍히지만 서버에서 반응이 없는 문제가 발생함
페이지 별로 뜯어보니 <br/>
수정 된 데이터가 postman을 통해서 확인해보았을 때 get이 되지 않음을 확인하고 단순 페이지 리로드 이슈가 아닌 통신 문제임을 파악함

## 🧠 트러블 원인 추론

**내 정보를 수정 하고 조회하는 api는 다음과 같았다**
<img width="1293" alt="스크린샷 2024-07-01 오전 9 44 28" src="https://github.com/encore-full-stack-5/IOS_TODO_FE/assets/163789199/7338fc88-566e-421b-a6a8-431517d79773">

**put 요청을 보냈을 때 아래와 같이 로그는 찍혔지만 서버에서 조회가 안되는 상황**
```
Request JSON String: {"userPublicScope":false, 
"image":"https:\/\/storage.googleapis.com\/download\/storage\/v1\/b\/bootjar_gcs\/o\/b5e7f348-73d6-407c-b869-b5a2caa2431b.jpg?generation=1719745734621465&alt=media","nickname":"ㅁㅁㅁㅁㅁ"}
Full Response: success(Optional(13 bytes))
Success response data: Optional(13 bytes)
```

완전히 서버와 통신이 안되는걸까 고민하던 중 이미지만 put, get이 되는 것을 확인함 <br/>
-> nickname, email, userPublicScope는 myinfoedit페이지에서 수정하지만 image는 mypage에서 수정한다는 차이가 있었음 <br/>
이로인해 통신 코드보다는 JSON 형식의 소통 방식에 문제가 있을 수 있다고 판단하고 다시 api를 참고하여 nickname, email, userPublicScope, image를 하나씩 점검하기 시작함

## 💡 해결 방법
```
//content-Type 수정
let headers: HTTPHeaders = [
        "Authorization": "Bearer \(token)",
        "Content-Type": "multipart/form-data"
    ]

// multipartFormData 사용
 AF.upload(multipartFormData: { multipartFormData in
        if let nickname = nickname {
            multipartFormData.append(Data(nickname.utf8), withName: "nickname")
        }
        if let password = password {
            multipartFormData.append(Data(password.utf8), withName: "password")
        }
        if let profileImageUrl = UserDefaults.standard.string(forKey: "profileImageUrl"),
           let url = URL(string: profileImageUrl),
           let imageData = try? Data(contentsOf: url) {
            multipartFormData.append(imageData, withName: "image", fileName: "profile.jpg", mimeType: "image/jpeg")
        }
        multipartFormData.append(Data("\(userPublicScope)".utf8), withName: "userPublicScope")
    }, to: "http://34.121.86.244:80/users/me", method: .put, headers: headers)
    .validate(statusCode: 200..<300)
    .response { response in
        print("Full Response: \(response)")
        switch response.result {
        case .success(let value):
            print("Success response data: \(String(describing: value))")
            self.delegate?.didUpdateUserInfo() // 수정 후 델리게이트 메서드 호출
            self.dismiss(animated: true, completion: nil)
        case .failure(let error):
            if let data = response.data, let errorString = String(data: data, encoding: .utf8) {
                print("Error Response Data: \(errorString)")
            }
            print("Request error: \(error)")
            print("token: \(token)")
        }
    }
}
```
이미지가 성공적으로 PUT 요청에 의해 업데이트 되는 반면 닉네임, 이메일, userPublicScope 정보가 업데이트 되지 않는 문제를 해결하기 위해 점검 하던 중 JSON 형식으로 요청을 보낸 <br/>
데이터를 온전히 적용하지 못한다는 것을 확인하였음 <br/>
테스트로 Postman에 넣어봤던 데이터는 수정에 성공했기에 서버 문제는 아니라고 판단했고 <br/>
Postman에서는 form-data 형식을 사용하여 요청을 보내고 있었음  <br/>
따라서 Alamofire에서도 동일하게 form-data 형식으로 요청을 보내도록 코드를 수정했다 <br/>

수정한 코드는 더이상 JSON 형식이 아닌 multipart/form-data 형식으로 데이터를 전송하게 되었지만 그래도 오류로그를 반환 하였음 <br/>
오류로그를 분석 결과 서버는 이미지 데이터를 문자열로 처리하려고 할 때 변환 오류가 발생하는 것을 재파악 <br/>
이미지 데이터는 MultipartFile 형식이어야 하는데, 문자열로 변환하려고 해서 오류가 발생한 것이었다 <br/>

이미지를 문자열로 전송하는 대신에 실제 이미지 파일을 MultipartFile로 전송하도록 수정해했고 editButtonTapped 함수에 이를 적용하여 <br/>
이미지를 MultipartFile 형식으로 전송하며, 다른 필드들은 텍스트 형식으로 전송하게 처리 하였음

## 👀 오류 결론 <br/>
원인은 PUT 요청 시 이미지 데이터를 처리하는 방식에 있었습니다. <br/>
이전에는 이미지를 String으로 전송하려 했지만, 실제로는 multipart/form-data 형식으로 전송해야 했습니다. <br/>
이를 위해 URLSession을 사용하여 이미지를 비동기적으로 로드하고, multipartFormData를 사용하여 이미지를 포함한 데이터를 전송하는 방식으로 변경했습니다. <br/>
이로 인해 서버에서 데이터를 제대로 수신하고 처리할 수 있게 되었습니다. <br/>
<img width="268" alt="스크린샷 2024-07-01 오전 10 23 06" src="https://github.com/encore-full-stack-5/IOS_TODO_FE/assets/163789199/8bd04473-ac6a-4d6e-96eb-c6a90f60185c">

