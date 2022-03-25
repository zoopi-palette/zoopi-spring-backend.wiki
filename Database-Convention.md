## Database Convention

### Common
- 소문자 사용
- 단어 임의로 축약 x
    > ex) register_date⭕ reg_date❌
- 동사는 능동태 사용
    > ex) register_date⭕ registered_date❌
- 이름을 구성하는 각각의 단어를 `underscore(_)`로 연결 **(snake case)**

### Table
- 소문자, 복수형 사용
- 교차 테이블의 이름에 사용할 수 있는 직관적인 단어가 없다면, 각 테이블의 이름을 `_and_` 또는 `_has_`로 연결
    > ex) 
    > - 복수형: `articles`, `movies`
    > - 약어도 예외 없이 소문자 & underscore 연결: `vip_members`
    > - 교차 테이블 연결: `articles_and_movies`

### Column
- PK는 `테이블 명 단수형_id`으로 사용
    > ex) `article_id`
- FK는 부모 테이블의 PK 이름을 그대로 사용
    - self 참조인 경우, PK 이름 앞에 적절한 접두어 사용
- boolean 유형의 컬럼은 `_flag` 접미어 사용
- date, datetime 유형의 컬럼은 `_date` 접미어 사용

### Index
- 접두어
    1. unique index: `uix`
    2. spatial index: `six`
    3. index: `nix`
- `접두어-테이블 명-컬럼 명`
    > ex) `uix-accounts-login_email`

### Reference
- [[MySQL] 데이터베이스 명명 규칙 (by 르매)](https://purumae.tistory.com/200)