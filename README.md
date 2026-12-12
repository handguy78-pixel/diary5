# 행복셀러의 5년 일기

하루에 몇 줄씩 적어 두고, 1년 뒤·2년 뒤 같은 날에 예전의 나를 다시 만나는 일기장이에요.
Google로 로그인하면 내 일기는 나만 볼 수 있어요.

## 공개 주소

https://diary5-f60d4.web.app

## 보안 규칙

보안 규칙(`firestore.rules`)은 **콘솔 규칙 탭에 게시**해요. 명령으로 배포하지 않아요.
규칙 파일을 고치면 파일 내용을 Firebase 콘솔 → Firestore Database → 규칙 탭에 붙여 넣고 게시하세요.

## 화면 배포

```
firebase deploy --only hosting
```
