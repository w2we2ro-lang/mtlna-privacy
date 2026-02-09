# MTLNA Counter 개인정보처리방침 배포 가이드

이 폴더의 파일을 공개 웹페이지(HTTPS)로 배포해 Google Play Console의 “개인정보처리방침 URL” 요구사항을 충족할 수 있습니다.

## GitHub Pages로 배포 (최소 단계)
1. GitHub에 새 저장소를 생성합니다.
2. 이 `privacy/` 폴더 안의 파일들을 저장소 루트에 업로드합니다.
   - `index.html`
   - `privacy_policy.md`
   - `README.md`
3. 저장소에서 **Settings → Pages**로 이동합니다.
4. **Branch**를 `main`으로 선택하고 저장합니다.
5. 배포가 완료되면 아래 형식의 URL이 생성됩니다.
   - 예시: `https://<username>.github.io/<repo>/`

## 다른 배포 विकल्प
- Notion에서 페이지를 작성한 뒤 **웹에 게시(Publish)** 기능으로 공개 링크를 만들 수 있습니다.
- Google Sites로 페이지를 만들어 **게시(Publish)** 하면 공개 URL을 얻을 수 있습니다.

## 결과 확인 체크리스트
- [ ] HTTPS로 접속되는가?
- [ ] 로그인 없이 열리는가?
- [ ] 빈 페이지가 아닌가?
- [ ] Google Play Console “개인정보처리방침 URL”에 그대로 붙여넣을 수 있는가?