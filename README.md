# 알고리즘 풀이와 수업 실습

[백준 Java 풀이](Class3)와 [C·C++ 알고리즘 과제](Algorithm_2022)는 문제별로 파일을 골라 실행합니다. 데이터 분석과 네트워크 실습도 함께 정리했습니다.

| 경로 | 예제 |
| --- | --- |
| [Class3](Class3) | [1003번](Class3/Baekjoon_1003_20230228.java)은 피보나치 함수에서 0과 1이 호출되는 횟수를 배열에 저장합니다. [1260번](Class3/Baekjoon_1260_20230411.java)은 스택과 큐를 사용해 그래프를 순회합니다. |
| [Algorithm_2022](Algorithm_2022) | [N-Queen](Algorithm_2022/Nqueen.c), [그래프 이분할](Algorithm_2022/two-color%20graph.c) |
| [Data Science_2023](Data%20Science_2023) | Python 실습과 pandas, scikit-learn을 사용한 [학기 프로젝트](Data%20Science_2023/Termproject.py) |
| [NW_2022](NW_2022) | 네트워크 수업의 JAR 파일 |

## 백준 1003번 실행하기

JDK가 설치된 환경에서 `Class3/Baekjoon_1003_20230228.java`를 빈 폴더에 `Main.java`로 복사합니다. 파일에 선언된 공개 클래스 이름이 `Main`이어서 파일명도 같아야 합니다. 복사한 폴더에서 아래 명령을 실행합니다.

```sh
javac Main.java
java Main
```

첫 줄에는 테스트 개수를, 이후에는 한 줄에 하나씩 피보나치 인덱스를 입력합니다.

```text
3
0
1
3
```

각 줄에 0과 1이 호출되는 횟수가 차례로 출력됩니다.

```text
1 0
0 1
1 2
```
