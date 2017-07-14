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


구현 흐름도 (mvc 2모델)

![default](https://user-images.githubusercontent.com/11649855/28216456-c11c6934-68ec-11e7-9dd7-339960798e72.PNG)