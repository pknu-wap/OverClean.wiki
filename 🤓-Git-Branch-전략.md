## Git Flow
OverClean은 **Git Flow** 전략을 사용하고 있습니다.

![image](https://github.com/user-attachments/assets/64c54290-d441-45bd-bac4-da8ad7726f3b)


- 작업 시 선행되어야 할 과정은 다음과 같습니다.
```
1. Issue를 생성하여 새로운 작업을 시작할 준비를 한다.
2. develop branch에서 feature Branch를 생성한다.
3. Add - Commit - Push - Pull Request 의 과정을 거친다.
4. Pull Request가 작성되면 작성자 이외의 다른 팀원이 Code Review를 한다.
5. Code Review가 완료되면 Pull Request 작성자가 develop Branch로 merge 한다.
6. merge후, feature branch는 삭제한다.
7. merge된 작업이 있을 경우, 다른 branch에서 작업을 진행 중이던 개발자는 본인의 브랜치로 merge된 작업을 Pull 받아온다.
```