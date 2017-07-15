데이터베이스 이동

```use jsp_test;```

테이블 생성

``` 
    CREATE TABLE mvc_board (
    bId INT AUTO_INCREMENT PRIMARY KEY,                     // board ID
    bName VARCHAR (20),                                     // 작성자
    bTitle VARCHAR (50),                                    // 게시글 제목
    bContent TEXT (1000),                                   // 게시글 내용
    bDate DATETIME DEFAULT CURRENT_TIMESTAMP,               // 생성일
    bHit MEDIUMINT DEFAULT 0,                               // 조회수
    bGroup SMALLINT,                                        
    bStep SMALLINT,
    bIndent SMALLINT
);
```

**DATA 삽입 (INSERT)
INSERT INTO 테이블명 (필드목록) VALUES (필드값목록);
```
예1)필드이름과 값을 모두 지정
 INSERT INTO inventory (id,item_name, item_desc,item_price,item_qty)
    VALUES (1,'Apple','Beautiful Apple',0.25, 1000);
예2)필드값만 지정한경우 , 테이블에 지정된 필드의 수와 순서에 일치하게 값을 넣는다.
 INSERT INTO inventory  VALUES (2,'Bananer','Yellow Banner',0.5 ,2000);
``` 
**DATA 수정(UPDATE)
UPDATE 테이블이름 SET 컬럼1=값1, 컬럼2=값2 [WHERE 조건식]
```
예1) UPDATE inventory SET item_name='Grape', item_desc='Great!!' WHERE item_name='Bananer';
예2) UPDATE inventory SET item_qty = item_qty -1 WHERE item_id=1;   //수식을 이용한 수정.
``` 
**DATA 삭제(DELETE)
DELETE FROM 테이블명 [WHERE 조건식] [ORDER BY ASC|DESC][LIMIT 행수]
```
예1) DELETE FROM  inventory;                         //모든 데이타삭제
예2) DELETE FROM  inventory WHERE id=1;
예3) DELETE FROM  inventory WHERE item_qty <100 OREDR BY ASC LIMIT 1;
```
```
오름차순
값이 적은 것부터 큰 순서데로 정렬하는 것을 지칭함

오름차순 사용 방법
SELECT * FROM 테이블명 ORDER BY 정렬기준이 될 필드명 ASC;

사용예시
SELECT * FROM IF_EXTDATA ORDER BY SITE_ID ASC;

내림차순
값이 큰 것부터 작은 순서데로 정렬하는 것을 지칭함

내림차순 사용 방법
SELECT * FROM 테이블명 ORDER BY 정렬기준이 될 필드명 DESC;

사용예시
SELECT * FROM IF_EXTDATA ORDER BY SITE_ID DESC;
```

구현 흐름도 (mvc 2모델)

![default](https://user-images.githubusercontent.com/11649855/28216456-c11c6934-68ec-11e7-9dd7-339960798e72.PNG)