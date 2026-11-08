# 웹 기반 IoT 서비스란?
<img width="445" height="251" alt="image" src="https://github.com/user-attachments/assets/3cc6918f-ea8b-4a3d-aa2c-3a23f20c3ead" />

센서의 상태를 웹으로 확인하고, 장치를 웹에서 제어
## 라즈베리파이의 역할
<img width="443" height="248" alt="image" src="https://github.com/user-attachments/assets/2831a22f-fe7a-44a3-9075-e22d3553f5fe" />

하드웨어를 연결하고, 데이터를 처리하며, 웹서비스를 제공
## 전체 시스템 구성
<img width="445" height="224" alt="image" src="https://github.com/user-attachments/assets/6fbca643-3b72-4bd3-a58b-eb060feee691" />

브라우저는 GPIO를 직접 제어하지 않고, 서버에 요청

## 웹서비스의 동작 원리
<img width="445" height="251" alt="image" src="https://github.com/user-attachments/assets/460a670c-69b9-43d6-9d8b-3f3a1772d857" />

접속 주소 예시
'http://192.168.0.20:5000 /'

요청: 상태 조회·제어 명령

응답: HTML·JSON

## 구현 방법과 선택 기준
<img width="443" height="248" alt="image" src="https://github.com/user-attachments/assets/743f9502-224d-437b-997b-388e90c336ff" />

| 도구 | 주요 특징 | 선택 관점 |
| :---: | :---: | :---: |
| Flask | Python·간결한 웹 구조 | 기본 웹·장치 연동 |
| FastAPI | 데이터 검증·자동 API 문서 | API 중심 개발 |
| Django | 인증·관리자 기능 | 관리 기능이 많은 서비스 |
| Express | Node.js·JavaScript | JavaScript 중심 개발 |
| Node-RED | 노드 연결·시각적 흐름 | 빠른 IoT 흐름 구성 |
| aiohttp | 비동기 HTTP·WebSocket | 비동기 통신 학습 |

선택 기준: 학습 목표 · 기존 코드 · 서비스 요구사항

## 이번 수업에서 Flask를 사용하는 이유
<img width="445" height="250" alt="image" src="https://github.com/user-attachments/assets/297ac77f-3d91-4b03-a3d4-ddd7a46f9e62" />

1. 기존 Python 코드 활용
> 지금까지 실습한 센서와 액추에이터 제어 코드를 웹 서비스로 쉽게 확장할 수 있음
2. 요청과 처리 흐름 이해
> 웹에서 보낸 요청이 Python에서 처리되고 결과가 응답으로 돌아오는 과정을 배울 수 있음
3. 필요한 기능부터 단계적 확장
> 간단한 모니터링과 제어부터 시작하여 필요한 기능을 점진적으로 추가할 수 있음

## API와 데이터 교환
<img width="447" height="251" alt="image" src="https://github.com/user-attachments/assets/1310b803-001a-4f54-9587-44c7ff84ca94" />

HTML: 사람이 보는 화면
> 브라우저에서 버튼을 클릭하고, 결과를 화면으로 확인

JSON: 프로그램이 교환하는 데이터
> 서버와 클라이언트가 주고받는 구조화된 데이터 형식

## 데이터 수집과 장치 제어 구조
<img width="445" height="250" alt="image" src="https://github.com/user-attachments/assets/5ed63d5a-2cc9-46fc-8014-53fc8a277a64" />

## 신뢰할 수 있는 IoT 서비스의 조건
<img width="445" height="252" alt="image" src="https://github.com/user-attachments/assets/7e0c7509-8e4d-41c3-b653-7cb758099abd" />


***
# 센서 데이터 저장

## 저장하지 않은 측정값은 지나간 순간과 함께 사라집니다.
현재상태
> 화면에 보이는 값은 지금의 상태만 알려줌

변화추적
> 기록이 있어야 상승·하락·반복 패턴을 찾음

증거와 재현
> 오류 시점의 값과 상태를 남겨 원인을 재현

## 센서 값은 검증과 시간을 거쳐 분석 가능한 기록이 됩니다
<img width="435" height="245" alt="image" src="https://github.com/user-attachments/assets/b073fecf-18e3-4af1-9c37-33aa2bf6607c" />

## 측정값만 저장하면 언제·어디서·정상인지 알 수 없습니다.
값
> temperature·humidity처럼 센서가 측정한 수치

맥락
> timestamp·device_id로 측정 시점과 장치를 식별

품질
> status·error_message로 정상과 오류를 구분

## 하나의 레코드는 값·시간·품질 정보를 함께 담습니다
<img width="437" height="250" alt="image" src="https://github.com/user-attachments/assets/192eb09c-76b6-4cbe-8ccc-0dd053f1c512" />

## 스키마는 모든 기록이 지켜야 할 공통 계약입니다
일관된 필드
> 각 행이 같은 이름과 순서로 저장되어야 분석이 단순해짐

일관된 단위
> 온도는 ℃, 습도는 %처럼 단위를 한번 정해 유지

일관된 결측값
> 측정 실패를 0으로 저장하지 않고 status와 null로 표현

## 타임존이 포함된 ISO 8601 시간을 생성
```
from datetime import datetime  # 현재 날짜·시간

from zoneinfo import ZoneInfo  # 지역별 시간대

KST = ZoneInfo("Asia/Seoul")  # 한국 표준시

def now_text():
    # 시간대가 포함된 ISO 8601 문자열을 반환
    return datetime.now(KST).isoformat(
        timespec="seconds"  # 소수 초를 생략
    )

print(now_text())  # 실행 시점의 시간을 출력
```

KST로 시간대를 명시

+09:00은 UTC와의 차이

같은 시간대·형식일 때 문자열로 시간순 정렬 가능

## 측정 주기는 데이터 양과 관찰 가능한 변화를 함께 결정
너무 짧음
> 중복 값 증가·저장장치 쓰기 증가·센서 사양 위반 가능

너무 김
> 급격한 변화나 짧은 오류 구간을 놓칠 수 있음

선택 기준
> 센서 응답 시간·변화 속도·보존 기간·분석 목적

## CSV는 한 줄에 하나의 레코드를 저장하는 단순한 형식
헤더
> timestamp, temperature, humidity, status처럼 열 이름을 정의

데이터 행
> 쉼표로 구분된 같은 순서의 값을 한 줄씩 추가

장점
> 텍스트 편집기·Excel·Python에서 쉽게 확인하고 공유

처음 생성할 때만 CSV 헤더를 기록
```
from pathlib import Path  # 파일 경로 처리
import csv  # CSV 읽기·쓰기

CSV_PATH = Path("environment.csv")
new_file = not CSV_PATH.exists()  # 새 파일 여부

with CSV_PATH.open(
    "a", newline="", encoding="utf-8"  # 끝에 추가
) as file:
    writer = csv.writer(file)  # CSV 작성기
    if new_file:  # 파일이 없었던 경우에만 헤더 작성
        writer.writerow([
            "timestamp", "temperature",
            "humidity", "status",
            "device_id", "error_message"
        ])
```

a 모드는 기존 내용을 보존

newline=""은 CSV 줄바꿈을 맡김

with가 끝나면 파일을 닫음

