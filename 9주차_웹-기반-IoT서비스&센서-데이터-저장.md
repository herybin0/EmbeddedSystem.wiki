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

## 처음 생성할 때만 CSV 헤더를 기록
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

## 정상과 오류를 같은 열 구조로 저장
```
ef append_csv(record):  # 레코드 한 건을 추가
    with CSV_PATH.open(
        "a", newline="", encoding="utf-8"
    ) as file:
        writer = csv.writer(file)
        writer.writerow([  # 헤더와 동일한 열 순서
            record["timestamp"],
            record["temperature"],  # None은 빈 칸
            record["humidity"],
            record["status"],  # 정상 OK / 오류 ERROR
            record["device_id"],
            record["error_message"]
        ])
        file.flush()  # Python 버퍼를 OS에 전달

```
12쪽의 CSV_PATH 필요

함수 정의만으로 저장되지 않음

append_csv(record) 호출

## 센서 값의 존재 여부와 범위를 저장 전에 검증
```
def validate(t, h):  # 값 존재 여부와 허용 범위 검사
    if t is None or h is None:
        raise ValueError("missing value")  # 결측
    if not (-40.0 <= t <= 80.0):
        raise ValueError("temperature range")
    if not (0.0 <= h <= 100.0):
        raise ValueError("humidity range")
    return round(t, 1), round(h, 1)  # 소수 1자리

try:
    t, h = validate(sensor.temperature,
                    sensor.humidity)  # 센서 측정
    status, error = "OK", None  # 정상 상태
except (RuntimeError, ValueError) as exc:
    t, h = None, None  # 실패 값을 0으로 저장하지 않음
    status, error = "ERROR", str(exc)  # 원인 보관

```
sensor는 미리 초기화

센서 읽기 실패도 except로 처리

검증 결과를 상태·오류와 함께 저장

## DictReader로 열 이름을 사용해 CSV 다시 읽기
```
import csv

with CSV_PATH.open(
    "r", newline="", encoding="utf-8"  # 읽기 모드
) as file:
    reader = csv.DictReader(file)  # 헤더를 키로 사용
    for row in reader:  # 레코드마다 반복
        if row["status"] != "OK":
            continue  # 오류 행은 건너뜀
        temperature = float(row["temperature"])
        humidity = float(row["humidity"])  # 수치 변환
        print(row["timestamp"], temperature, humidity)
```

csv값은 처음에는 문자열

정상 행만 float로 변환

파일에 저장된 순서대로 출력

## csv는 빠른 실험에 좋지만 검색과 동시 쓰기에 한계가 있음
검색비용
> 기간을 찾으려면 보통 파일 앞에서 부터 행을 읽어야 함

동시 접근
> 여러 스레드가 같은 파일에 쓰면 행이 섞일 수 있음

구조 변경
> 열 추가와 타입 규칙을 파일 자체가 강제하지 않음

## 실험과 공유에는 csv, 검색과 장기 운영에는 SQLite가 유리
<img width="669" height="381" alt="image" src="https://github.com/user-attachments/assets/fb57142a-2a67-4274-aa65-48f57833fd6c" />

# SQLite로 검색하고 통계와 리포트를 만든다

## SQLite는 서버 없이 하나의 파일로 동작하는 관계형 데이터베이스
파일 기반
> sensors.db 한 파일로 이동·백업이 쉽습니다.

SQL 기반
> 필터 · 정렬 · 집계 · 기간 조회를 데이터베이스가 수행

트랜잭션
> 여러 변경을 하나의 작업으로 묶어 성공 또는 취소

## SQLite는 연결부터 집계까지 일관된 절차로 사용
<img width="668" height="380" alt="image" src="https://github.com/user-attachments/assets/989ba046-e5ad-4dd0-afcc-c7385a3c80c2" />

## 측정 테이블은 열 타입과 필수 조건을 정의
```
import sqlite3  # Python 기본 SQLite 모듈

conn = sqlite3.connect("sensors.db")  # DB 연결·생성
conn.execute("""
CREATE TABLE IF NOT EXISTS readings (
    id INTEGER PRIMARY KEY AUTOINCREMENT, -- 고유 번호
    timestamp TEXT NOT NULL, -- 측정 시각: 필수
    temperature REAL,        -- 온도: NULL 허용
    humidity REAL,           -- 습도: NULL 허용
    status TEXT NOT NULL,    -- 정상·오류 상태
    device_id TEXT NOT NULL, -- 장치 식별자
    error_message TEXT      -- 오류 원인
)
""")
conn.commit()  # 변경 사항 확정
```
테이블이 있으면 다시 만들지 않음

측정값에는 실패를 뜻하는 NULL을 허용

NOT NULL 열은 값이 필수

## INSERT에는 문자열 조합 대신 매개변수를 사용
```
INSERT_SQL = """
INSERT INTO readings (
    timestamp, temperature, humidity,
    status, device_id, error_message
) VALUES (?, ?, ?, ?, ?, ?)
"""  # 여섯 값을 ? 위치에 바인딩

values = (  # INSERT의 열 순서와 동일하게 구성
    record["timestamp"], record["temperature"],
    record["humidity"], record["status"],
    record["device_id"], record["error_message"]
)
conn.execute(INSERT_SQL, values)  # 한 행 삽입
conn.commit()  # 저장 확정
```
23쪽의 conn과 record가 필요

문자열을 SQL에 직접 이어 붙이지 않음

Python None은 SQL NULL로 저장

## with 블록은 성공 시 commit, 예외 시 rollback
```
def insert_record(conn, record):  # 한 건 저장 함수
    try:
        with conn:  # 성공 시 commit, 예외 시 rollback
            conn.execute(INSERT_SQL, (
                record["timestamp"],
                record["temperature"],
                record["humidity"],
                record["status"],
                record["device_id"],
                record["error_message"]
            ))
    except sqlite3.Error as exc:  # DB 오류 처리
        print("DB 저장 실패:", exc)
        raise  # 호출한 쪽에도 오류 전달
```
24쪽의 INSERT_SQL을 재사용

with conn은 연결을 닫지 않음

이 예제의 기본 트랜잭션 설정 기준

## 최신 기록은 시간 역순으로 정렬해 한 건만 가져옵니다
```
row = conn.execute("""
SELECT timestamp, temperature,
       humidity, status
FROM readings
ORDER BY timestamp DESC -- 시각 내림차순
LIMIT 1                 -- 한 건만 선택
""").fetchone()  # 튜플 한 건 또는 None

if row is not None:  # 빈 테이블이면 출력하지 않음
    timestamp, temperature, humidity, status = row
    print(timestamp, temperature, humidity, status)
```
오류 행도 최신 기록에 포함

정상값만 원하면 WHERE status='OK'를 추가

동일 시각의 순서는 따로 지정해야 함

## 기간 조회도 SQL 매개변수로 경계를 전달
```
start_ts = "2026-07-25T00:00:00+09:00"  # 시작 포함
end_ts   = "2026-07-26T00:00:00+09:00"  # 끝 제외

rows = conn.execute("""
SELECT timestamp, temperature, humidity
FROM readings
WHERE status = 'OK'   -- 정상 데이터만 선택
  AND timestamp >= ? -- 시작 시각 이상
  AND timestamp < ?  -- 끝 시각 미만
ORDER BY timestamp ASC -- 시간 오름차순
""", (start_ts, end_ts)).fetchall()  # 결과를 리스트로
```
같은 시간대·형식의 경계를 사용

[시작, 끝) 구간은 날짜가 겹치지 않음

일치하는 행이 없으면 빈 리스트

## SQL 집계 함수가 기간 통계를 직접 계산
```
stats = conn.execute("""
SELECT
    AVG(temperature), -- 평균 온도
    MIN(temperature), -- 최저 온도
    MAX(temperature), -- 최고 온도
    AVG(humidity),    -- 평균 습도
    COUNT(*)          -- 정상 행 수
FROM readings
WHERE status = 'OK'
  AND timestamp >= ?
  AND timestamp < ?
""", (start_ts, end_ts)).fetchone()

avg_t, min_t, max_t, avg_h, count = stats  # 다섯 값
```
공통 표본의 정상 2건을 집계

AVG는 NULL값을 제외

빈 구간은 집계값 None, COUNT는 0

## 통계값은 조건과 데이터 개수와 함께 해석
평균
> 전체 경향을 보여주지만 급격한 순간 변화는 숨길 수 있음

최솟값·최댓값
> 범위와 이상값 후보를 빠르게 확인

개수·오류 수
> 통계가 충분한 기록에서 계산되었는지 판단

## 자동 리포트는 조회·집계·시각화·내보내기를 연결
<img width="665" height="376" alt="image" src="https://github.com/user-attachments/assets/ec541bad-f64b-4905-96ed-f93e2d216b52" />

## 조회 결과로 간단한 HTML 보고서를 만듦
```
def build_report(day, stats):  # HTML 문자열 생성
    # 통계 다섯 값 + 같은 기간의 오류 건수
    avg_t, min_t, max_t, avg_h, count, errors = stats
    return f"""<!doctype html>
<html lang="ko"><meta charset="utf-8">
<title>{day} 센서 리포트</title>
<h1>{day} 센서 리포트</h1>
<ul>
  <li>평균 온도: {avg_t:.1f} °C</li>
  <li>최저/최고: {min_t:.1f} / {max_t:.1f} °C</li>
  <li>평균 습도: {avg_h:.1f} %</li>
  <li>정상 {count}건 · 오류 {errors}건</li>
</ul></html>"""  # .1f는 소수 한 자리 표시
```
28쪽 stats에 오류 건수를 더해 6개 값을 전달

정상 0건이면 None의 .1f 형식화를 피하는 별도 처리가 필요

## 리포트는 날짜별 파일로 저장
```
from pathlib import Path

REPORT_DIR = Path("reports")  # 결과 폴더
REPORT_DIR.mkdir(exist_ok=True)  # 이미 있어도 허용

html = build_report(day, stats)  # stats는 여섯 항목
report_path = REPORT_DIR / f"report_{day}.html"
report_path.write_text(html, encoding="utf-8")  # 저장

print("생성:", report_path.resolve())  # 절대 경로
```
31쪽 함수와 day, 6항목 stats가 필요

날짜별로 파일명을 구분

같은 날짜에 재실행하면 덮어씀

## SQLite 조회 결과를 CSV로 내보낼 수 있음
```
import csv

with open("daily_export.csv", "w",  # 기존 파일 덮어쓰기
          newline="", encoding="utf-8") as file:
    writer = csv.writer(file)
    writer.writerow([  # 열 이름을 먼저 기록
        "timestamp", "temperature", "humidity"
    ])
    writer.writerows(rows)  # 27쪽 조회 결과 전체 저장
```
27쪽 rows를 그대로 내보냄

헤더를 제외한 행 수를 비교

rows가 비어 있으면 헤더만 저장

## 여러 생산자는 Queue로 보내고 DB 쓰기는 한 스레드가 담당
<img width="662" height="376" alt="image" src="https://github.com/user-attachments/assets/346f5dce-91cb-420d-acba-510cbb51a798" />

## DB 저장 스레드는 Queue를 비운 뒤 연결을 닫음
```
from queue import Queue
records = Queue(maxsize=200)  # 대기 레코드 최대 200개

def db_writer():
    conn = sqlite3.connect("sensors.db")  # 이 스레드의 연결
    create_table(conn)  # 23쪽 테이블 생성을 함수로 준비
    try:
        while True:
            record = records.get()  # 항목이 올 때까지 대기
            try:
                if record is None:  # 종료 신호
                    break
                insert_record(conn, record)  # 25쪽 함수
            finally:
                records.task_done()  # 처리 완료 통지
    finally:
        conn.close()  # 연결 자원 해제

# 저장 스레드를 먼저 시작하고, 모든 생산자 종료 후
records.put(None)  # 기존 레코드 뒤에 종료 신호 추가
```
create_table 함수·스레드 시작은 별도 준비가 필요

정상 처리 후 None을 만나면 종료

저장 예외가 나면 루프도 중단됨

## microSD에서는 쓰기 횟수와 전원 차단을 함께 고려
쓰기 전략
> 매 측정마다 파일 전체를 다시 쓰지 않고 행 또는 트랜잭션을 추가

보존 정책
> 오래된 원시 데이터는 요약·백업 후 삭제하거나 순환 저장

전원 안정성
> 정상 종료 · 안정적 전원 · DB 백업으로 손상 위험을 낮춤


