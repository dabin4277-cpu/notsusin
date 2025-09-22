# Gene Bioscience Unsubscribe Site (Netlify) - Daum 메일용

## 배포 방법
1. 이 폴더 전체를 ZIP으로 압축하거나 Netlify 대시보드에서 **Add new site → Deploy manually**를 선택하여 폴더를 드래그앤드롭합니다.
2. 배포가 완료되면 예: `https://your-site-name.netlify.app` 도메인이 생성됩니다.

## 메일 푸터 링크 (다음 메일)
다음 메일은 수신자 이메일 변수 치환을 지원하지 않으므로 아래처럼 **쿼리스트링 없이** 링크를 사용하세요.
```
https://your-site-name.netlify.app/unsubscribe.html
```

## 파일
- `index.html` : 안내/미리보기
- `unsubscribe.html` : 이메일 입력창 포함 수신거부 페이지 (GAS 연동)
- `assets/logo.jpg` : 로고
- `netlify.toml` : 선택적 보안 헤더

## 수정 포인트
- `unsubscribe.html`의 고객센터 연락처, 리다이렉트 URL 조정
