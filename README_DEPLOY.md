# KT wiz Futures Quest — Deploy Guide

아래 방법 중 편한 걸로 배포하면 인터넷 주소(URL)가 생깁니다.

## 1) GitHub Pages (무료, 영구 링크)
1. GitHub에서 새 리포지토리 생성 (예: `ktwiz-futures-site`)
2. 이 폴더의 모든 파일을 업로드 (또는 ZIP을 업로드 후 *Extract*)
3. GitHub → **Settings → Pages**
4. Source: `Deploy from a branch`, Branch: `main`(or `master`) / **root** 선택 → Save
5. 1~3분 뒤 접속: `https://<아이디>.github.io/ktwiz-futures-site/`

> 사용자 정의 도메인 연결: **Settings → Pages → Custom domain** 에 원하는 도메인 입력 후 CNAME 설정

## 2) Netlify (가장 간단, 드래그&드롭)
1. https://app.netlify.com/drop 접속
2. 이 폴더를 **그대로 드래그&드롭**
3. 즉시 임시 URL 발급 (예: `https://<랜덤-문자열>.netlify.app`)
4. **Site settings → Domain management** 에서 커스텀 도메인 연결 가능

## 3) Vercel (GitHub 연결형)
1. https://vercel.com → `New Project`
2. GitHub 리포 선택 (또는 Import)
3. Framework: **Other** (정적 사이트), Output: **root**
4. 배포 후 URL 확보 (예: `https://ktwiz-futures-site.vercel.app`)

---

### QR/링크 팁
- 실제 QR 코드에는 `https://<도메인>/qr.html` 을 넣으면 바로 인증 페이지로 이동합니다.
- 메인: `/index.html`, 퀘스트: `/quest.html`, 맛집: `/eats.html`, 관리자: `/admin.html`

### 캐시 무효화(업데이트 반영 안될 때)
- GitHub Pages: 리포에 커밋/푸시 → 잠시 후 반영
- Netlify/Vercel: **Redeploy** 버튼
