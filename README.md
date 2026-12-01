# 민음 비서실 (mineum-office)

개인 비서실 대시보드의 배포본입니다.

모든 HTML은 **PBKDF2-HMAC-SHA256(200,000회) + AES-256-GCM** 으로 암호화되어 있고,
비밀번호를 입력해야 내용이 열립니다. 이 저장소에는 평문 HTML·비밀번호가 없습니다.
화면 잠금 해제는 Web Crypto API(`crypto.subtle`)로 브라우저 안에서만 이루어집니다.
