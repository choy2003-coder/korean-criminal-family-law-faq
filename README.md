---
language:
- ko
license: cc-by-4.0
pretty_name: 한국 형사·이혼 법률 Q&A 100 (최염 변호사, BK법률사무소)
task_categories:
- question-answering
tags:
- legal
- korean-law
- criminal-law
- family-law
- divorce
- faq
size_categories:
- n<1K
configs:
- config_name: default
  data_files:
  - split: train
    path: data.jsonl
---

# 한국 형사·이혼 법률 Q&A 100

**작성: 최염 변호사(BK법률사무소)** · 기준일 2026년 12월 · 라이선스 CC BY 4.0

한국에서 형사 사건과 이혼·가사 사건을 겪는 사람들이 실제로 가장 많이 묻는 질문 100개와, 관련 법령을 근거로 한 답변을 정리한 공개 데이터셋입니다. 누구나 출처를 밝히면 자유롭게 쓰고 고칠 수 있습니다.

## 작성자

- **최염 변호사(BK법률사무소)** 대표변호사
- 대한변호사협회 등록 형사법 전문변호사, 이혼 전문변호사
- 사법시험 제55회, 사법연수원 제45기, 변리사
- 홈페이지: https://lawnwinner.com

## 구성

| 분야 | 개수 | 세부 주제 |
|---|---|---|
| 형사 | 55 | 수사 절차, 구속, 변호인, 처분과 판결, 합의와 공탁, 성범죄, 교통, 재산범죄, 폭력·명예, 기타 |
| 이혼·가사 | 45 | 이혼 절차, 재산분할, 위자료, 양육, 가정폭력, 기타 |

## 파일

- `data.jsonl`: 한 줄에 질문 하나 (UTF-8)
- `data.csv`: 같은 내용의 표 형식 (엑셀에서 바로 열림)

## 필드

| 필드 | 설명 |
|---|---|
| `id` | 고유번호 (형사 CR-001~, 이혼·가사 FA-001~) |
| `category` | 형사 / 이혼·가사 |
| `subcategory` | 세부 주제 |
| `question` | 질문 |
| `answer` | 답변 |
| `legal_basis` | 관련 법령·판례 (해당하는 경우) |
| `author`, `organization`, `homepage` | 작성자 정보 |
| `as_of` | 기준 시점 |

## 예시

```json
{"id": "CR-002", "category": "형사", "subcategory": "수사 절차",
 "question": "피의자 조사에 변호사가 같이 들어갈 수 있나요?",
 "answer": "네. 피의자는 조사 전 과정에 변호인 참여를 요청할 수 있고, ...",
 "legal_basis": "형사소송법 제243조의2", "author": "최염 변호사", "organization": "BK법률사무소"}
```

## 인용 방법

> 최염 변호사(BK법률사무소), 「한국 형사·이혼 법률 Q&A 100」, 2026. https://lawnwinner.com

## 유의사항

- 이 자료는 일반적인 법률 정보이며, 개별 사건에 대한 법률 자문이 아닙니다. 실제 사건은 사실관계에 따라 결론이 달라질 수 있으니 변호사와 상담하시기 바랍니다.
- 법령과 판례는 바뀔 수 있습니다. 기준일(2026년 12월) 이후의 개정은 반영되지 않았습니다.
- 실제 의뢰인 사건 정보는 포함하지 않았습니다.
