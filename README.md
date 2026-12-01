# Duolingo Renewal - GitHub Pages 배포 가이드

## 자동 배포 방법 (GitHub Actions)

1. GitHub에서 새 저장소(Repository)를 생성합니다.
2. 이 프로젝트 파일을 저장소에 푸시합니다 (`main` 또는 `master` 브랜치).
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<아이디>/<저장소이름>.git
   git push -u origin main
   ```
3. GitHub 저장소 페이지에서 **Settings** → **Pages** 메뉴로 이동합니다.
4. **Build and deployment** → **Source**를 **GitHub Actions**로 선택합니다.
5. `Actions` 탭에서 **Deploy to GitHub Pages** 워크플로우가 완료되면 발급된 URL(`https://<아이디>.github.io/<저장소이름>/`)로 바로 접속할 수 있습니다.

## 수동 빌드 (선택 사항)

로컬에서 정적 파일(`dist/`)을 직접 생성해 업로드하려면 아래 명령어를 실행하세요.

```bash
npm install
npm run build:gh-pages
```
