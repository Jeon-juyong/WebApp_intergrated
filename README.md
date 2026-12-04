# 서울 여행 도우미 (Seoul Apps)

모바일프로그래밍기초 과제로 만든 HTML 앱 3개를 하나의 메인 페이지(`index.html`)에서 골라 볼 수 있도록 묶은 프로젝트입니다.

## 앱 목록

| 앱 | 설명 | 경로 |
| --- | --- | --- |
| 🏯 경복궁 문화유산 탐방 | 경복궁의 전각과 풍경을 사진·영상·음악으로 둘러보는 jQuery Mobile 앱 | [`Kyungbok/Gyeongbokgung.html`](Kyungbok/Gyeongbokgung.html) |
| 🗺️ 서울 길찾기 | Google 지도로 서울의 장소를 검색하고 경로를 찾는 앱 | [`SeoulNavigation/Seoul_Navigation.html`](SeoulNavigation/Seoul_Navigation.html) |
| ⛅ 지역별 날씨 | 지역을 검색해 현재 날씨와 예보를 확인하는 앱 (Open-Meteo API) | [`Weather/weather-app.html`](Weather/weather-app.html) |

## 폴더 구조

```
Seoul/
├── index.html                      # 메인 페이지 (앱 선택 화면)
├── README.md
├── Kyungbok/
│   ├── Gyeongbokgung.html          # 경복궁 앱
│   ├── style.css
│   ├── assets/                     # 이미지·음악·영상·스크립트
│   ├── imges/                      # 갤러리 이미지·오디오·영상
│   └── vendor/                     # jQuery
├── SeoulNavigation/
│   └── Seoul_Navigation.html       # 길찾기 앱
└── Weather/
    └── weather-app.html            # 날씨 앱
```

모든 링크는 **상대 경로**(`./Kyungbok/...`)로 작성되어 있어서 로컬에서 열거나 GitHub Pages에 올려도 그대로 동작합니다.

## 실행 방법

### 1. 로컬에서 실행
- `index.html`을 브라우저로 바로 열거나,
- VS Code의 **Live Server** 확장으로 `index.html`을 열면 `http://127.0.0.1:5500`에서 실행됩니다.
  (길찾기 앱의 GPS·Google 지도 기능은 `localhost` 또는 HTTPS 환경에서 실행해야 정상 동작합니다.)

### 2. GitHub Pages로 배포
1. 이 폴더의 내용을 GitHub 저장소에 업로드합니다. (`index.html`이 저장소 최상위에 있어야 합니다.)
2. 저장소의 **Settings → Pages**로 이동합니다.
3. **Source**를 `Deploy from a branch`, 브랜치를 `main` / `(root)`로 선택하고 저장합니다.
4. 잠시 후 `https://<사용자명>.github.io/<저장소명>/` 주소에서 메인 페이지를 볼 수 있습니다.

## 앱별 참고 사항

- **서울 길찾기**: 앱 안의 지도를 쓰려면 Google Maps API 키가 필요합니다. 키는 코드에 넣지 않고 앱의 **API 키 설정** 창에서 입력하며, 현재 탭의 `sessionStorage`에만 저장됩니다. GitHub Pages 주소에서 쓰려면 Google Cloud Console의 키 제한(HTTP 리퍼러)에 `https://<사용자명>.github.io/*`를 추가하세요. 키 없이도 Google 지도 길찾기 링크는 열 수 있습니다.
- **지역별 날씨**: [Open-Meteo](https://open-meteo.com/) 공개 API를 사용하므로 별도의 키가 필요 없습니다.
- **경복궁 탐방**: jQuery / jQuery Mobile을 CDN에서 불러오므로 인터넷 연결이 필요합니다. 유튜브 영상도 온라인에서만 재생됩니다.

## 사용 기술

- HTML5, CSS3, JavaScript
- jQuery 1.11 / jQuery Mobile 1.4.5
- Google Maps JavaScript API, Places API, Routes API, openrouteservice (선택)
- Open-Meteo Forecast / Geocoding API

s
