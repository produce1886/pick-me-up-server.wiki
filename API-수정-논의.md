> 아직 논의중이라 최종이 아닙니다.  
> 최종이 확정되면, FE나 다른 분들께 공유하도록 하겠습니다. 

## USER API
### 1. 유저 정보 불러오기
[기존]
```http
POST /users:id
```
[수정 후]
```http
POST /user:id
```
- id: 사용자의 아이디 입니다 (픽미업 DB 기준)
* * * 
### 2. 유저 정보 수정하기
[기존]
```http
PUT /users:id
```
[수정 후]
```http
PUT /user:id
```
- id: 사용자의 아이디 입니다 (픽미업 DB 기준)
* * * 

### 3. 유저의 프로젝트 게시물 불러오기
[기존]
```http
GET /projects/user/:id
```
[수정 후]
```http
GET /user/:id/projects
```
- id: 사용자의 아이디 입니다 (픽미업 DB 기준)
* * * 

### 4. 유저의 포트폴리오 게시물 불러오기
[기존]
```http
GET /portfolios/user/:id
```
[수정 후]
```http
GET /user/:id/portfolios
```
- id: 사용자의 아이디 입니다 (픽미업 DB 기준)
