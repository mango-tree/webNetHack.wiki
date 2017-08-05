유저 정보 테이블은 user# / id / pw / 닉네임
세이브관련 테이블은 유저(FK) / 세이브파일 넘버 / 세이브파일명
결과관련 테이블은 결과# / 유저(FK) / 결과파일명 (또는 string)
랭킹 테이블은 순위 / 유저(FK) / 결과(FK)

### User() 
```python
userId # 아이디
password # 비밀번호
nickname # 닉네임
```

### Save()

### Result()