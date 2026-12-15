# 키르케 물격자 (Circe water lattice)

77 cm(한 걸음) 십자 격자는 제자리에 두고, 바람이 지나갈 때 빛과 빈 공간만 물처럼 흐르게 한 건축설계스튜디오 연구.

- `index.html` 처음 화면
- `plan.html` 물격자 평면 12장 — 브라우저에서 실시간 계산, 바람 재생
- `cube.html` 평면을 세운 정육면체 12개 — 미리 계산한 영상, 평면과 나란히 보기
- `lattice.html` 물격자 한 칸 — 장면·바람·빈 공간 방향·물결 조절판
- `qr.html` QR 위에 세우기 — QR 그림 자체가 MindAR 표적(`media/ar_qr.mind`, D:\클로드\ar-card\tools\compile-mind.mjs, 한글 경로 안 읽혀 영문 경로로 복사해 컴파일), `?preview` 로 컴퓨터 확인
- `ar.html` 내 건물 AR — 최종 타워 `media/circe_tower.glb` (1:200 · Draco, 블렌더 최종 모델 D:\클로드 코드\_render\tower_h34_tiers_copy.blend 를 D:\라이노\Circe_GridWind\export_final_ar_glb.py 로 내보냄, 사람만 make_tower_glb.py), model-viewer
- `engine.js` 공통 계산 (Ken Perlin 개선판 노이즈, 5겹 십자, 빈 공간 흐름)

한 칸 = 20 × 20 m (77 cm × 26), 십자 26 × 26개. 열 = 아이올로스 바람 궤도 51 · 74 · 77 · 92.
참고: nD_Rise design studio / RMIT Architecture 002 영상 00:13의 평면 12칸.

- `media/cloud_crosses.bin`: qr.html "구름으로 떠나기" 십자 데이터 (D:\라이노\Circe_GridWind\make_cloud_ar_data.py, make_cross_blowaway.py -- cloud 와 같은 식)
