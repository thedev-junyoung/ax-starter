---
description: "Domain concepts and glossary — load this when working on a specific feature area or when terminology is unclear."
---

# Domain Concepts & Glossary

> Fill in with the business domains and terms specific to your service.
> The goal: agents should never have to guess what "옷장" or "코디" means in your codebase.

## 도메인 목록

| 도메인 | 설명 | 핵심 엔티티 |
|---|---|---|
| [FILL] | [FILL] | [FILL] |

**Example:**
| 도메인 | 설명 | 핵심 엔티티 |
|---|---|---|
| `clothes` | 사용자가 등록한 의류 아이템 | Clothes, ClothesTag, ClothesImage |
| `closet` | 옷들을 담는 가상의 옷장 | Closet, ClosetItem |
| `outfit` | 여러 옷을 조합한 코디 | Outfit, OutfitContent |
| `styling` | AI가 추천하는 코디 스타일링 | Styling, StylingCondition |

## 용어집 (Glossary)

| 한국어 | 영어 (코드) | 설명 |
|---|---|---|
| [FILL] | [FILL] | [FILL] |

**Example:**
| 한국어 | 영어 (코드) | 설명 |
|---|---|---|
| 옷장 | closet | 사용자의 가상 옷장. 여러 개 가질 수 있음 |
| 코디 | outfit | 의류들을 조합한 하나의 스타일 |
| 스타일링 | styling | AI가 추천한 코디 세트 |
| 착용 기록 | dailylook | 특정 날짜에 어떤 코디를 입었는지 기록 |

## 비즈니스 규칙

> 에이전트가 모르면 잘못된 구현을 할 수 있는 규칙들

- [FILL — e.g., "옷장은 사용자 1명당 최대 N개까지 생성 가능"]
- [FILL — e.g., "코디에는 상의 + 하의가 반드시 포함되어야 함"]
- [FILL — e.g., "삭제된 옷은 실제 삭제하지 않고 soft delete 처리"]
