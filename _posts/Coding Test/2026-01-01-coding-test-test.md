---
title: 코딩 테스트 기초 파이썬 할것 모음
description: 계속 추가해 나갈 예정입니다.
categories: [Coding Test, Python]
tags: [Coding Test, Python]
---


완주하지 못한 선수

오류

```
def solution(participant, completion):
    
    for i in completion:
        participant.remove(i)
    return participant[0]
```

성공

from collections import Counter

def solution(participant, completion):
    
    answer = Counter(participant)-Counter(completion)
    return list(answer.keys())[0]

