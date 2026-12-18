# YOLO-Charge · 번호판 인식 기반 전기차 무선 충전

성균관대학교 전자전기공학부 종합설계프로젝트

차량을 충전 패드에 정확히 맞춰 주차하기 어려운 상황을 가정했습니다. 시스템이 차량의 번호판을 확인하고, **주차된 차량에 맞춰 송신 코일을 이동**시킨 다음 무선 충전을 시작합니다.

[시연 포스터](#프로젝트-포스터) · [웹 데모 실행 방법](https://github.com/skku970412/final_proj_EE_jolup/tree/master#readme) · [통합 제어 코드](https://github.com/skku970412/skku_ee_fullstack_v1)

## 1. 차량 한 대가 충전되기까지

| 단계 | 입력과 처리 | 다음 단계로 넘어가는 조건 |
| --- | --- | --- |
| 예약 | 사용자가 웹에서 차량과 충전 시간대를 등록합니다. | 차량 번호와 예약 시간이 저장됩니다. |
| 차량 인증 | YOLOv8로 번호판을 찾고 PaddleOCR로 읽은 번호와 촬영 시각을 예약 정보와 대조합니다. | 해당 시간에 승인된 차량만 정렬을 시작합니다. |
| 코일 정렬 | Arduino Mega가 전후좌우 초음파 센서의 거리 차이로 위치 오차를 계산합니다. | XY 스테이지가 송신 코일을 목표 범위 안으로 이동합니다. |
| 전력 전송 | 6.78 MHz 공진 회로에 전력을 인가하고 전류 센서로 충전 상태를 확인합니다. | 충전 상태가 사용자와 운영자 화면에 표시됩니다. |

## 2. 축소 모형에서 확인한 결과

등록 차량은 인증부터 충전 상태 확인까지 동작했고, 미등록 차량은 인증 단계에서 충전이 차단됐습니다. 코일 중심의 목표 오차는 ±1.5 cm였으며, 시연에서 관찰한 오차는 **약 ±0.7 cm 이내**였습니다. 이 값은 축소 장치의 정렬 결과입니다. 실차의 충전 효율은 별도 측정이 필요합니다.

## 3. 구현을 확인하는 순서

현재 `main`에는 프로젝트 설명과 포스터가 있습니다. 웹 예약을 먼저 살펴보려면 `master` 브랜치의 데모를 실행하고, 차량 인식과 하드웨어 연동은 아래 구성 요소를 따라가세요.

| 확인할 기능 | 구현 자료 |
| --- | --- |
| 예약과 취소 | [React 프런트엔드](https://github.com/skku970412/final_proj_EE_jolup/tree/master/frontend) · [FastAPI 서버](https://github.com/skku970412/final_proj_EE_jolup/tree/master/backend) |
| 번호판 검출과 OCR | [샘플 이미지가 포함된 인식 서비스](https://github.com/skku970412/final_AI_plate_jj) |
| 예약 일치 여부 | [매칭 테스트 기록](https://github.com/skku970412/skku_ee_fullstack_v1/blob/main/docs/plate-match-verification.md) |
| 센서와 구동 장치 | [Arduino 펌웨어](https://github.com/skku970412/skku_ee_fullstack_v1/blob/main/total_system/total_system.ino) |

## 프로젝트 포스터

[![YOLO-Charge 종합설계 포스터. 차량 번호판 인식, 코일 자동 정렬, 무선 충전 시스템의 구성도와 축소 모형 시연 사진](assets/yolo-charge-poster.png)](https://raw.githubusercontent.com/skku970412/final_proj_EE_jolup/main/assets/yolo-charge-poster.png)
