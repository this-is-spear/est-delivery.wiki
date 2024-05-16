## 개요

JPA를 잘 모르고 쓰다보니 이번 사이드에서 꽤나 많은 곤욕을 치렀다.
물론 잘 안된다 싶을 때 검색하면 해결책이 다 나왔지만, 어려운 케이스는 고민을 많이 했다.
이번 기회에 사소한 문제부터 정리해서 틈틈이 확인해보려 한다.


## 트러블 슈팅 정리

### 이슈 발생 : `detached entity passed to persist`

```kotlin
@Entity
@Table(name = "member")
class MemberEntity(
    @ManyToMany(
        targetEntity = CouponEntity::class,
        cascade = [CascadeType.ALL],
    )
    @JoinTable(
        name = "unused_coupon_book",
        joinColumns = [JoinColumn(name = "member_id")],
        inverseJoinColumns = [JoinColumn(name = "coupon_id")],
    )
    var unusedCoupons: List<CouponEntity>,   
}
```

### 이슈 발생 : `failed to lazily initialize a collection of role` : `could not initialize proxy - no Session`

세션이 없는 상태로 lazy 데이터에 접근하게 되면 텅 비어 있어서 발생하는 문제다. JPA에서 세션은 영속성 컨텍스트를 생성하고 관리하는 객체이며 `EntityManger`가 세션 역할을 수행한다. `EntityManger`를 통해 트랜잭션을 실행하고 커밋하며 한정적인 세션을 열어 지연 로딩이 가능하게 한다. 즉, 지연 로딩을 사용하려면 다음처럼 트랜잭션 내부에서 접근해야 한다.

```kotlin
fun find() {
  em.transaction.begin()

  val member = repoository.find() // 데이터 조회 영역
  println(member.unusedCoupons.size) // 데이터 접근 영역
  
  em.transaction.commit()
}
```

이 문제를 해결하려면 조회하는 영역과 lazy 데이터를 접근하는 영역을 같은 세션(트랜잭션)으로 포함시키거나 즉시 로딩이 되게 만드는 방법이다.

- 트랜잭션 단위로 묶는다.
- 즉시 로딩이 되게 한다.

보통 트랜잭션 단위로 묶게 되는데, 단위 테스트를 할 때 JPA를 실행하기 위해 대부분의 레이어에 트랜잭션을 붙여야 하는 대참사가 발생할 수 있다. 성능에는 차이가 없지만 테스트 관리가 어려워질 수 있다. 적절하게 잘 고민해서 선택하도록 하자.
