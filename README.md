# Website

OVJECT의 정적 포트폴리오 사이트다. 대상 도메인은 `CNAME`의 `ovject.com`이다.

## KAIRO 한국어 소개 페이지

`kairo/index.html`은 JavaScript 없이 앱 설명·공식 화면·다운로드 링크를 읽을 수 있는 독립 페이지다. canonical은 `https://ovject.com/kairo/`이고 홈의 별도 KAIRO 소개 링크, `sitemap.xml`, `robots.txt`에서 연결한다. 기존 갤러리 카드와 다국어 모달은 그대로 사용할 수 있다.

앱 설명과 이미지는 공식 App Store 정보를 기반으로 하며 [자산 출처](kairo/assets/SOURCES.md)에 기록했다. 버전·가격·평점처럼 변하는 정보는 App Store로 안내한다.

## 로컬 확인

저장소 루트에서 `python3 -m http.server 8610 --bind 127.0.0.1`을 실행하고 `http://127.0.0.1:8610/kairo/`를 연다. 별도 빌드·패키지 설치가 필요 없다.

확인할 항목은 첫 HTML의 본문·다운로드 링크, canonical·사이트맵의 일치, 이미지·글꼴 경로, 390px 모바일 가로 넘침, 홈 소개 링크의 키보드 이동이다. 로컬 커밋만으로 공개 배포가 완료됐다고 판단하지 않는다.
