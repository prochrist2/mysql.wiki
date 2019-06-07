* DB 데이터 백업

# mysqldump -u계정명 -p비밀번호 DB이름 > db.sql



* 특정 테이블만 백업

# mysqldump -u계정명 -p비밀번호 DB이름 테이블명1 테이블명2 테이블명3 > tables.sql

 

* 함수, 프로시저, 트리거 를 함께 백업해야 할 경우

# mysqldump --routines --trigger -u계정명 -p비밀번호 DB이름 > db.sql



* 함수, 프로시저, 트리거 만 백업해야 할 경우 (테이블 제외)

# mysqldump --routines --no-create-info --no-data --no-create-db --skip-opt DB이름> db_no_tables.sql



* 백업 데이터 복원

# mysql -u계정명 -p비밀번호 DB이름 < db.sql