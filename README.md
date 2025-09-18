# 🚀 홍길동의 포트폴리오 웹사이트

개발자 홍길동의 경력과 프로젝트를 소개하는 현대적인 포트폴리오 웹사이트입니다.

## ✨ 주요 기능

- **반응형 디자인**: 모든 디바이스에서 최적화된 사용자 경험
- **부트스트랩 5**: 현대적이고 깔끔한 UI 컴포넌트
- **부드러운 애니메이션**: 스크롤 기반 페이드인 효과
- **다크/라이트 테마**: 사용자 선호에 따른 테마 전환
- **타이핑 효과**: 히어로 섹션의 동적 텍스트 애니메이션
- **파티클 효과**: 배경의 인터랙티브한 시각 효과
- **접근성 지원**: 키보드 네비게이션 및 스크린 리더 지원

## 📁 프로젝트 구조

```
homepage/
├── index.html          # 메인 HTML 파일
├── styles.css          # 커스텀 CSS 스타일
├── script.js           # JavaScript 기능
└── README.md           # 프로젝트 설명서
```

## 🎯 섹션 구성

### 1. 홈 (Hero Section)
- 개인 소개 및 프로필 이미지
- 주요 기술 스택 표시
- CTA 버튼 (프로젝트 보기, 연락하기)

### 2. 소개 (About Section)
- 개인 경력 및 전문성 소개
- 핵심 기술 영역 (웹 개발, 모바일 앱, 교육)

### 3. 강의경력 (Lectures Section)
- 강의 경험 및 교육 기관
- 사용된 기술 스택
- 강의 기간 및 성과

### 4. 프로젝트 (Projects Section)
- 제작한 앱 및 웹사이트 소개
- 프로젝트별 기술 스택
- 데모 및 GitHub 링크

### 5. 연락처 (Contact Section)
- 이메일, 전화번호, 위치 정보
- 소셜 미디어 링크

## 🛠️ 기술 스택

- **HTML5**: 시맨틱 마크업
- **CSS3**: 커스텀 스타일링 및 애니메이션
- **JavaScript (ES6+)**: 인터랙티브 기능
- **Bootstrap 5**: UI 프레임워크
- **Bootstrap Icons**: 아이콘 라이브러리

## 🚀 사용법

1. **파일 다운로드**
   ```bash
   git clone https://github.com/yourusername/homepage.git
   cd homepage
   ```

2. **웹 서버 실행**
   - 로컬 서버를 사용하거나
   - GitHub Pages에 배포

3. **개인화**
   - `index.html`에서 개인 정보 수정
   - `styles.css`에서 색상 및 스타일 조정
   - 프로젝트 이미지 및 링크 업데이트

## 📱 반응형 지원

- **데스크톱**: 1200px 이상
- **태블릿**: 768px - 1199px
- **모바일**: 767px 이하

## 🎨 커스터마이징

### 색상 변경
`styles.css`의 CSS 변수를 수정하여 색상을 변경할 수 있습니다:

```css
:root {
    --primary-color: #007bff;    /* 주요 색상 */
    --secondary-color: #6c757d;  /* 보조 색상 */
    --success-color: #28a745;    /* 성공 색상 */
    /* ... */
}
```

### 개인 정보 수정
`index.html`에서 다음 정보를 수정하세요:

```html
<!-- 이름 변경 -->
<title>홍길동 - 개발자 포트폴리오</title>
<a class="navbar-brand fw-bold" href="#home">홍길동</a>

<!-- 연락처 정보 -->
<p>hong@example.com</p>
<p>010-1234-5678</p>
```

### 프로젝트 추가/수정
프로젝트 섹션의 카드 구조를 복사하여 새로운 프로젝트를 추가할 수 있습니다:

```html
<div class="col-lg-4 mb-4">
    <div class="card h-100 shadow-sm">
        <img src="프로젝트이미지.jpg" class="card-img-top" alt="프로젝트명">
        <div class="card-body">
            <h5 class="card-title">프로젝트명</h5>
            <p class="card-text">프로젝트 설명</p>
            <!-- 기술 스택 배지 -->
            <div class="d-flex flex-wrap gap-2 mb-3">
                <span class="badge bg-primary">기술명</span>
            </div>
            <!-- 링크 버튼 -->
            <div class="d-flex gap-2">
                <a href="#" class="btn btn-outline-primary btn-sm">데모 보기</a>
                <a href="#" class="btn btn-outline-secondary btn-sm">GitHub</a>
            </div>
        </div>
    </div>
</div>
```

## 🌐 배포

### GitHub Pages
1. GitHub 저장소 생성
2. 파일 업로드
3. Settings > Pages에서 소스 선택
4. 배포 완료

### Netlify
1. Netlify 계정 생성
2. GitHub 저장소 연결
3. 자동 배포 설정

### Vercel
1. Vercel 계정 생성
2. GitHub 저장소 import
3. 배포 설정

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다.

## 🤝 기여

버그 리포트나 기능 제안은 언제든 환영합니다!

## 📞 연락처

- **이메일**: hong@example.com
- **GitHub**: [@honggildong](https://github.com/honggildong)
- **LinkedIn**: [홍길동](https://linkedin.com/in/honggildong)

---

⭐ 이 프로젝트가 도움이 되었다면 스타를 눌러주세요!
