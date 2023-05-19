## 구성

- Entity 작성
- Mapper Class 사용 

사유1: db column이 client에게 노출되는 것을 지양해보고 싶습니다. mapper class를 injection 하지 않고, static 메소드등을 통해 변환하는 util을 구현해보고 합니다.<br/>
사유2: db column 변경에 따라 client 로직이 수정되는 것을 지양해보고 싶습니다. 효율적인 db 구조를 위해 바꿀 때 사이드 이펙트가 적게 될 것 같습니다.


