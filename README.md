# 직원 정보 관리 API

직원 정보를 등록·조회·수정·삭제하고 CSV로 내려받는 REST API입니다. 원격 테스트 과제로 만들었습니다(2023년 8월).

`Java 17` `Spring Boot 3.1` `MyBatis` `MySQL` `OpenCSV`

```mermaid
flowchart LR
    C[클라이언트] --> E[ErpController]
    E --> S[ErpService]
    S --> M[ErpMapper<br/>MyBatis]
    M --> D[(MySQL<br/>info)]
    S --> V[CSV 파일]
    V --> C
```

## API

| 메서드 | 경로 | 기능 |
|---|---|---|
| `GET` | `/` | 직원 목록 (이름순) |
| `POST` | `/insertInfo` | 등록, 사번이 중복되면 `409 Conflict` |
| `GET` | `/getPerson/{id}` | 한 명 조회 |
| `PUT` | `/update/{infoIdx}` | 수정 |
| `DELETE` | `/del/{emNum}` | 사번으로 삭제 |
| `GET` | `/csvDownload` | 전체 목록을 `직원리스트.csv`로 저장 |

등록 요청 예시입니다.

```json
{
  "emNum": 1001,
  "emRank": "사원",
  "name": "홍길동",
  "phoneNum": "010-0000-0000",
  "email": "hong@example.com"
}
```

## 구현 내용

- 전화번호(`000-0000-0000`)와 이메일 형식을 확인하고, 맞지 않으면 등록하지 않습니다.
- CSV 앞에 BOM을 넣어 엑셀에서 열어도 한글이 깨지지 않습니다.
- 등록 전에 사번 중복을 먼저 확인합니다.

## 테이블

```mermaid
erDiagram
    info {
        int info_idx PK
        int em_num "사번"
        string em_rank "직급"
        string name "이름"
        string phone_num "전화번호"
        string email "이메일"
    }
```

## 실행

MySQL에 `info` 테이블을 만들고 `application.properties`의 접속 정보를 수정한 뒤 `./gradlew bootRun`을 실행합니다.
