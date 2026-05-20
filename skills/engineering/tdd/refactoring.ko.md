# 리팩터링 후보

TDD 사이클 후 다음을 찾습니다.

- **중복** → 함수/클래스 추출
- **긴 메서드** → private helper로 분해(public interface에 대한 테스트는 유지)
- **얕은 모듈** → 결합하거나 깊게 만들기
- **Feature envy** → 데이터가 있는 곳으로 로직 이동
- **Primitive obsession** → value object 도입
- 새 코드가 문제로 드러낸 **기존 코드**
