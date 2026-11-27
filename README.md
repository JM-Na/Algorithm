# 알고리즘 풀이와 수업 실습

문제 하나 또는 실습 하나가 독립된 소스 파일입니다. 알고리즘 과제는 C·C++, 백준 풀이는 Java, 데이터 분석 실습은 Python으로 작성했습니다.

| 경로 | 읽을 수 있는 내용 |
| --- | --- |
| [Algorithm_2022](Algorithm_2022) | N-Queen, 그래프 이분할 등 C·C++ 알고리즘 과제 |
| [Class3](Class3) | 백준 문제 번호별 Java 풀이. [1003번](Class3/Baekjoon_1003_20230228.java)은 피보나치 호출 횟수를 배열에 보관하고, [1260번](Class3/Baekjoon_1260_20230411.java)은 스택과 큐를 사용해 그래프를 순회합니다. |
| [Data Science_2023](Data%20Science_2023) | Python 실습. [학기 프로젝트](Data%20Science_2023/Termproject.py)에서는 pandas와 scikit-learn을 사용합니다. |
| [NW_2022](NW_2022) | 네트워크 수업의 JAR 파일 |

## Java 풀이 실행 예시

JDK가 있는 환경에서 `Class3/Baekjoon_1003_20230228.java`를 빈 작업 폴더에 `Main.java`로 복사한 뒤 실행합니다. 이 파일에서 선언한 공개 클래스 이름은 `Main`입니다.

```sh
javac Main.java
java Main
```

첫 줄에 테스트 개수, 이후 줄마다 피보나치 인덱스를 입력합니다. 예를 들어 `1`과 `3`을 차례로 입력하면 `1 2`가 출력됩니다.
