### Table


컬럼명 | 데이터 타입 | 제약조건 | 설명
-- | -- | -- | --
id | UUID | PRIMARY KEY, NOT NULL | user 고유 식별자 (자동 생성)
mbti | TEXT | NOT NULL | MBTI 유형
created_at | TIMESTAMP | DEFAULT NOW() | 생성 일시


### Index

인덱스명 | 컬럼 | 타입 | 목적
-- | -- | -- | --
PRIMARY | id | PRIMARY KEY | 기본키


### Sample Data

user_id | mbti | created_at
-- | -- | --
550e8400-e29b-41d4-a716-446655440000 | enfj | 2024-01-15 14:30:25
6ba7b810-9dad-11d1-80b4-00c04fd430c8 | istp | 2024-01-15 15:22:10
6ba7b811-9dad-11d1-80b4-00c04fd430c9 | infp | 2024-01-15 16:45:33

