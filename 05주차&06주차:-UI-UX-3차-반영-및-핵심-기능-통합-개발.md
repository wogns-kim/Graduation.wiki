# 🎯목표
* Figma UI/UX 디자인 3차 반영 및 메인 화면 구현
* 핵심 서비스 데이터베이스 테이블 생성
* 카카오 소셜 로그인 연동 API 구축
* 크롤링 로직 최적화 및 중복 처리 기능 구현

# 🖥️진행 내용
## Figma UI/UX 작업 현황

<img width="1258" height="851" alt="image" src="https://github.com/user-attachments/assets/6b1cb5b0-6eab-49b0-b7cf-a6fa26bf948f" />
<img width="1194" height="836" alt="image" src="https://github.com/user-attachments/assets/76147cfa-516a-44cc-9e40-7db6316f7201" />

## 프론트엔드 화면 구현
### 메인 화면 구현
웹 진입 시 보이는 메인 화면 입니다.

![alt](https://raw.githubusercontent.com/wogns-kim/Graduation/refs/heads/main/Screenshot/front_2.png)

스크롤을 내렸을 시 대표로 6개의 지역이 나옵니다.

![alt](https://raw.githubusercontent.com/wogns-kim/Graduation/refs/heads/main/Screenshot/front_1.png)

---

## 백엔드 기술 스택(추가)
### FastAPI
* 선택 이유: 파이썬 기반으로 크롤링 모듈 등과의 연동이 쉽고 비동기 처리를 통해 매우 빠른 성능을 제공함
* 장점 
   * Starlette 기반의 압도적인 처리 속도와 비동기 지원으로 높은 부하에도 안정적인 서비스를 제공
   * Pydantic을 이용한 자동 유효성 검사와 Swagger UI 자동 생성으로 개발 편의성 및 API 관리 효율이 뛰어남

### MySQL
* 선택 이유: 업계에서 가장 널리 사용되어 안정적이며, 풍부한 자료와 커뮤니티 지원을 통해 데이터베이스 운영이 용이함
* 장점 
   * 데이터의 정합성(무결성)을 강력하게 보장하는 안정적인 관계형 데이터베이스 시스템
   * 오랜 기간 검증된 시스템으로 신뢰도가 높고, 장애 발생 시 대처 방안을 찾기 쉬움

### 개발 환경 설정

| 구분 | 항목 | 내용 |
| :--- | :--- | :--- |
| **구동 필수** | **라이브러리** | `pip install fastapi "uvicorn[standard]" requests "python-jose[cryptography]"` |
| **서버 실행** | **명령어** | 1. 가상 환경 활성화: `.\venv\Scripts\activate`<br> 2. 서버 실행: `uvicorn main:app --reload` (자동 리로드 포함) |
| **주의 사항** | **카카오 설정** | REST API 키, Redirect URL 등은 **개인별 설정**이 필수이며, Client Secret은 **환경 변수(.env)**를 통해 보안 관리. |

## 테이블 생성
SQL 쿼리문을 작성하여 핵심 서비스에 필요한 테이블을 생성했습니다.

<img width="596" height="843" alt="image" src="https://github.com/user-attachments/assets/3126f85b-bd40-4b51-8099-8f139877f742" />

## 카카오 소셜 로그인 연동 API
카카오톡 로그인 연동 API 구축을 완료하였습니다.

![alt](https://raw.githubusercontent.com/wogns-kim/Graduation/refs/heads/main/Screenshot/kakao_1.png)
![alt](https://raw.githubusercontent.com/wogns-kim/Graduation/refs/heads/main/Screenshot/kakao_2.png)

사용자가 로그인 버튼 클릭 후 액세스 토큰을 받아오기까지의 인증 과정입니다.
<img width="1013" height="793" alt="image" src="https://github.com/user-attachments/assets/9e333182-c82b-4014-9035-ace2ca947d2f" />

## 크롤링 코드 수정

크롤링 한 데이터를 바로 DB에 저장할 수 있는 기능을 추가하고 중복된 데이터의 경우 예외 처리가 가능하도록 했습니다.

<img width="696" height="377" alt="image" src="https://github.com/user-attachments/assets/cf464134-5ba0-469e-9d22-079821c74156" />
<img width="459" height="388" alt="image" src="https://github.com/user-attachments/assets/8f1c945c-7fce-4509-bdd3-8b646b989575" />

### 코드 발췌
```python
# 1. 먼저 이 블로그가 이미 처리되었는지 확인합니다.
shareable_link_id = f"crawled-{hash(blog_url)}"
cursor.execute("SELECT trip_id FROM TRIPS WHERE shareable_link_id = %s", (shareable_link_id,))
existing_trip = cursor.fetchone()

# 2. 이미 존재하면, DB 저장을 건너뜁니다. (예외 처리)
if existing_trip:
    print(f"\n이미 처리된 URL입니다. DB 저장을 건너뜁니다. (Trip ID: {existing_trip[0]})")
    return

# 3. 존재하지 않는 새로운 URL일 경우에만 저장을 시작합니다.
trip_name = f"Crawled Trip from: {blog_url[:50]}..."
cursor.execute(
    # TRIPS 테이블에 데이터를 직접 삽입 (DB 직접 저장)
    "INSERT INTO TRIPS (trip_name, owner_id, shareable_link_id) VALUES (%s, %s, %s)",
    (trip_name, owner_id, shareable_link_id)
)
new_trip_id = cursor.lastrowid
```
