# YOLO-Charge

**번호판 인식 기반 지능형 전기차 무선 충전 시스템**  
성균관대학교 전자전기공학부 종합설계프로젝트

차량이 주차 구역에 들어오면 번호판으로 등록 여부를 확인합니다. 등록 차량이 주차한 위치에 맞춰 송신 코일을 자동으로 이동한 뒤 무선 충전을 시작합니다.

## 동작 과정

1. **차량 인증** — YOLOv8로 번호판을 찾고 PaddleOCR로 읽은 차량 번호를 등록 정보와 대조합니다.
2. **코일 정렬** — Arduino Mega가 초음파 센서의 측정값을 바탕으로 XY 스테이지를 움직여 송신 코일과 수신 코일의 중심을 맞춥니다.
3. **무선 충전** — 정렬이 끝나면 6.78 MHz 공진 회로로 전력을 전송하고 전류 센서로 충전 상태를 확인합니다.

사용자와 관리자는 React 웹 화면에서 충전 예약과 취소, 실시간 상태 조회를 할 수 있습니다. FastAPI 서버는 차량 정보와 충전 기록을 SQLite에 저장합니다.

## 축소 모형 시연 결과

등록 차량의 인증부터 코일 정렬, 무선 충전, 상태 확인까지 전 과정을 시연했습니다. 정렬 후 **코일 중심 오차는 약 ±0.7 cm 이내**였으며, 미등록 차량은 충전이 차단됐습니다.

[웹 데모 코드 및 실행 방법 · `master` 브랜치](https://github.com/skku970412/final_proj_EE_jolup/tree/master#readme)

## 프로젝트 포스터

[![YOLO-Charge 종합설계 포스터. 차량 번호판 인식, 코일 자동 정렬, 무선 충전 시스템의 구성도와 축소 모형 시연 사진](assets/yolo-charge-poster.png)](https://raw.githubusercontent.com/skku970412/final_proj_EE_jolup/main/assets/yolo-charge-poster.png)
