### Controller-----Service-------Dao-------DB
### ↓
###   View

***


### 1-1.학기별 이수 학점 
Controller(/semestergrade)->Service(getCurrent())->Dao(select문)->DB

### 1-2.학기별 이수 학점 상세보기
Controller(/semestergrade2)->Service(getCurrent2(year,semester))->Dao(select문)->DB

### 2.이수 구분별 학점 조회
Controller(/totalgrade)->Service(getCurrent3())->Dao(select문)->DB

### 3.수강 신청하기
Controller(/classregister)->classregister.jsp
Controller(/docreate)->->Service(insert(student))->Dao(insert문)->Dao(Update문)->DB

### 4.수강 신청 조회 메뉴
Controller(/classregistermenu)->Service(getregisterstudent())->Dao(select문)->DB

