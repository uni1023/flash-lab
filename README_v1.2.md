# FLASH LAB — v1.2

## 업데이트
- 갤럭시 울트라급 스마트폰을 포함한 모바일, 아이폰, 태블릿, 노트북, 데스크톱 화면에 대응하도록 반응형 레이아웃과 터치 영역을 개선했습니다.
- 5ft magazine 필름 카탈로그를 참고한 15종의 필름 프로파일을 추가했습니다. 필름 선택 시 ISO가 Rollei 35S 감도에 자동 반영됩니다.
- 핫슈 장착 / 오프카메라 플래시 배치 선택 기능을 추가했습니다.
- 광선 경로 애니메이션, 발광 효과, 위치에 따른 그림자 변화를 실시간으로 시각화합니다.
- 촬영 기록에 필름 및 플래시 장착 방식을 저장합니다.
- 기존 localStorage 키 `flashlab_records_v1`을 유지합니다.

## 내장 필름 15종
CineStill 50D, 400D, 800T / Kodak Tri-X 400, Portra 400, Ektar 100, Ektachrome E100 / Ilford HP5 Plus 400, Ortho Plus 80, Delta 3200 / Rollei Retro 80S, RPX 100, RPX 400 / ADOX HR-50 / Foma Fomapan 100 Classic.

5ft magazine 카탈로그에는 232종이 등록되어 있습니다. v1.2는 그중 촬영 목적과 대표적인 필름 특성이 확인되는 15종을 우선 내장한 것입니다. 전체 232종의 완전 수록본은 아닙니다. 설명은 카탈로그의 필름별 설명을 우선 반영하고 일부 항목은 일반적인 필름 특성을 요약한 참고 정보입니다.

## 시각화의 한계
빛의 이동 경로와 그림자는 플래시 위치·방향을 이해하기 위한 2D 개략 모델입니다. 실제 광학 광선 추적, 반사율, 벽·천장 바운스, 실제 광량 분포를 계산하지 않습니다.
오프카메라 모드는 플래시 위치를 시각적으로 분리해 표현합니다. 실제 무선 트리거, TTL, HSS, 카메라와 플래시의 동조 호환성을 구현하거나 보장하지 않습니다.

## 실행 및 배포
`index_v1.2.html` 파일명을 `index.html`로 변경해 GitHub 저장소 루트에 업로드합니다. 기존 촬영 기록 저장 키 `flashlab_records_v1`은 유지됩니다.

## 필름 자료 출처
- 5ft magazine 필름 카탈로그: https://5ftmag.com/films
- CineStill 50D: https://5ftmag.com/film/cinestill50d
- Kodak Tri-X 400: https://5ftmag.com/film/trix400
- Ilford Ortho Plus 80: https://5ftmag.com/film/orthoplus80
- Kodak Portra 400: https://5ftmag.com/film/portra400
- Rollei Retro 80S: https://5ftmag.com/film/rolleiretro80s
