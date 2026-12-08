---
title: "relational database개념, relation, primary key(기본키), foreign key(외래키), constriants"
date: 2023-09-20 17:30:57 +0900
tags: []
source: velog
original_url: https://velog.io/@pogeum/relational-database개념-relation-primary-key기본키-foreign-key외래키-constriants
---

# relational database개념, relation, primary key(기본키), foreign key(외래키), constriants

> 📦 velog에서 이관한 글입니다. 원문 게시일: **2023-09-20** · [원문 보기](https://velog.io/@pogeum/relational-database개념-relation-primary-key기본키-foreign-key외래키-constriants)

relational data model와 relational database 기본개념 알기.

-------------------------------------------------------------------
수학에서의 relation
![](https://velog.velcdn.com/images/pogeum/post/24936cc8-3703-42e5-9869-e1bc6497404f/image.png)

-> set : 서로다른 elements를 갖는 collection.
			하나의 set에서 elements의 순서는 중요 X.
-> 하나의 연결?을 튜플이라고 함 : n개의 elements들로 이루어진 list..
-> n-tuple
-> Cartesian product 의 부분집합
-> 튜플들의 set(집합)이다


data에서도 relation 개념 적용
![](https://velog.velcdn.com/images/pogeum/post/16f122a4-d7ad-4a4b-bf42-bbc66949923b/image.png)
-> set하나를 domain이라고 함 : 각각의 값들로 이루어진 집합


예시 : student relation
![](https://velog.velcdn.com/images/pogeum/post/f87388db-0201-4260-89ef-4eace4c298e5/image.png)

해당 relation에서 각 도메인의 역할명을 attribute라고 한다.
![](https://velog.velcdn.com/images/pogeum/post/bfad5381-f413-4766-b258-6b68c0c28a89/image.png)

실제 값으로 존재하는 tuple들이 있다
![](https://velog.velcdn.com/images/pogeum/post/803dee0c-b5d2-4550-81b6-b86e9b1ac26b/image.png)
->실제론, relation 을 테이블로 표현한다.

![](https://velog.velcdn.com/images/pogeum/post/b199f944-8066-499d-9846-6c2118529f92/image.png)
![](https://velog.velcdn.com/images/pogeum/post/1aabac2e-28ee-4463-8f88-147806b39dd5/image.png)
![](https://velog.velcdn.com/images/pogeum/post/0de7469f-5c22-41e5-b2ff-ff1c74afaa5a/image.png)
![](https://velog.velcdn.com/images/pogeum/post/f840de4e-67db-471f-8dcd-85f9d7dba908/image.png)
![](https://velog.velcdn.com/images/pogeum/post/ca841c6f-b05f-47aa-9448-31419f5c128f/image.png)


relational database : relational data model 에 기반하여 구조화된 database
						relational database는 여러개의 relations로 구성된다.
                        
relational database schema : relation schemas set + integrity constraints set


<relation의 특징들>
- 중복된 tuple을 가질 수 없다.
- tuple을 식별하기 위해 attribute의 부분집합을 key로 설정한다.
- tuple의 순서는 중요하지 않다. -> 순서를 정의하는 방법이 여러가지이다.
- 하나의relation에서 arribute의 이름은 중복되면 안된다.
- attribute는 atomic 해야한다.(comosite or multivalued arribute 는 허용 X)


![](https://velog.velcdn.com/images/pogeum/post/57dd061c-60ec-47f1-a9f1-64d3b5975756/image.png)
![](https://velog.velcdn.com/images/pogeum/post/1138f3a2-c188-42a4-8d8b-ccc6ef1d3ea9/image.png)
![](https://velog.velcdn.com/images/pogeum/post/626779b1-a236-4dfc-b08f-c9f56be6e892/image.png)
->보통 attribute수가 적은걸 primary key로 고른다.

![](https://velog.velcdn.com/images/pogeum/post/a36bb5e9-104a-4869-9d1c-504b46a7a9e0/image.png)
![](https://velog.velcdn.com/images/pogeum/post/ec737e1d-bc8d-480d-bf16-ea05bd86a3cc/image.png)



<constraints> : relational database의 relations들이 항상 지켜야줘야 하는 제약사항
  
![](https://velog.velcdn.com/images/pogeum/post/80aff174-f1f7-4e48-8df8-603521913659/image.png)
![](https://velog.velcdn.com/images/pogeum/post/429475b9-c980-4d50-b0a8-5815ba45155b/image.png)
![](https://velog.velcdn.com/images/pogeum/post/9c046eb3-5eed-47a3-9289-db53e097ab3e/image.png)
![](https://velog.velcdn.com/images/pogeum/post/0be9d91a-e0e7-4095-9aaf-731356a55ae6/image.png)
![](https://velog.velcdn.com/images/pogeum/post/4849bd84-eb33-441c-b9d6-dd7b8939355c/image.png)
![](https://velog.velcdn.com/images/pogeum/post/2733c16d-353b-43ab-8e79-e17d80493e41/image.png)
![](https://velog.velcdn.com/images/pogeum/post/b25145e4-b709-4c26-9cef-2a3ac0fa8be9/image.png)
  
  
-------------------------------------------------------------------
  
바른 db테이블 설계
  
  ![](https://velog.velcdn.com/images/pogeum/post/2ba18759-2496-4354-9025-a1b6ca53da9d/image.png)
