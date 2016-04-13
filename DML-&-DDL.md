-- database 생성
mysqladmin -u root -p create thunders

-- 사용자 생성
create user 'thn_test'@'%' IDENTIFIED BY {패스워드};

-- 권한 추가
GRANT ALL PRIVILEGES ON thunders.* TO 'thn_test'@'%';


-- Quest 테이블 생성
create table tb_quest( quest_id BIGINT NOT NULL, latitude BIGINT, longitude BIGINT, title VARCHAR(300), description VARCHAR(2000), REG_TM DATETIME, EDIT_TM DATETIME);

ALTER TABLE tb_quest ADD PRIMARY KEY(quest_id);
ALTER TABLE tb_quest MODIFY COLUMN quest_id BIGINT auto_increment;



