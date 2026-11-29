---
layout: post
published: true
title: 구간합(Prefix Sum) 정리
date: 2026-11-29 12:20:00 +0900
description: "-"
thumbnail-img:
categories:
  - C++
tags:
  - cpp
  - ComputerScience
---


구간합은  `psum[i]= psum[i-1] + a[i]`이다.  
"연속된 구간의 합"을 **여러 번** 구해야 할 때

### 핵심 공식

```cpp
psum[i] = psum[i-1] + a[i];     // 만들기: 1번째 ~ i번째 합
psum[r] - psum[l-1]             // l ~ r 구간합
psum[i] - psum[i-K]             // i에서 끝나는 길이 K 구간합
```

`l-1`을 빼는 이유: **l번째는 남겨야** 하니까.

### 기본 틀 (길이 K 구간합의 최댓값)

```cpp
#include <bits/stdc++.h>
using namespace std;

int N, K, temp, psum[100001];   // 전역이라 0으로 초기화됨

int main()
{
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);

    cin >> N >> K;
    for (int i = 1; i <= N; i++) {
        cin >> temp;
        psum[i] = psum[i-1] + temp;
    }

    int ret = INT_MIN;
    for (int i = K; i <= N; i++)
        ret = max(ret, psum[i] - psum[i-K]);

    cout << ret;
}
```

### 예시 (N=10, K=2)

|i|값|psum[i]|psum[i] - psum[i-2]|
|---|---|---|---|
|0|-|0|-|
|1|3|3|-|
|2|-2|1|1|
|3|-4|-3|-6|
|4|-9|-12|-13|
|5|0|-12|-9|
|6|3|-9|3|
|7|7|-2|10|
|8|13|11|20|
|9|8|19|**21**|
|10|-3|16|5|

### 코테 주의 리스트

- [ ] **인덱스는 1부터:** `psum[0] = 0`으로 비워두면 `i-1`이 음수가 되지 않고, 첫 구간도 같은 식으로 계산됨
- [ ] **배열 크기:** `최대 N + 1`
- [ ] **for 조건:** `i <= N` (부등호 방향 확인)
- [ ] **최댓값 초기화:** `0`이면 전부 음수일 때 틀림. `INT_MIN`이나 가능한 최솟값보다 작게
- [ ] **최솟값을 구할 때:** `INT_MAX`와 `min` 또는 코테에서 주어지는 문제에서 최솟값 잘 찾기
- [ ] **오버플로:** 합이 약 21억을 넘을 수 있으면 `long long`

### 시간복잡도

|방법|구간 하나|길이 K 구간 전부|
|---|---|---|
|매번 더하기|O(K)|O(N×K)|
|누적합|O(1) (만들기 O(N))|O(N)|

### 문제 풀 때 순서

1. N, K의 최댓값 확인 → 이중 for문이 가능한지 판단
2. 값의 범위 확인 (음수 여부, 합의 최대·최소)
3. "연속", "구간"이 보이면 누적합 떠올리기
4. 작은 반례 넣어보기: `K=1`, `K=N`, 전부 음수

