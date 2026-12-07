# AI Safety & Security — 이력 · 구성 · 조직 내 적용

2023–2026년 AI Safety & Security의 변화를 **이력(History) · 구성(Architecture) · 조직 내 적용(Adoption)** 세 부분으로 정리한 한국어 기술 가이드입니다. Microsoft AeGIS의 AI Safety Platform(AISP, 채용공고 `200055486`) 직무 분석과 2025–2026년 공개 자료를 바탕으로 했습니다.

**읽기:** https://jeonck.github.io/ai-safety-security-guide/ — 처음 방문하면 **영어(EN)** 로 열리고, 헤더의 **KO / EN** 버튼으로 한국어·영어를 전환합니다.

## 다루는 내용

| 장 | 주제 |
|---|---|
| 00 | 이 문서를 읽는 법 (근거 표기: 1차 / 2차 / 해석) |
| 01 | 이력 — 챗봇(2023) → RAG·XPIA(2024–25) → 에이전트(2025–26) |
| 02 | OWASP Top 10 for LLM Applications 2026 (7,714건 사고 데이터, 순위 변화) |
| 03 | OWASP Top 10 for Agentic Applications 2026 (ASI01–ASI10) |
| 04 | Microsoft AI Red Team 실패 모드 분류 v2.0 · PyRIT · MITRE ATLAS |
| 05 | 프로덕션 가드레일 스택과 개입 지점 (Block vs Annotate 정책 설계) |
| 06 | AISP형 텔레메트리·공격 재구성 아키텍처 (span 스키마, KQL, 운영 고려) |
| 07 | 역할 매트릭스 (Platform/SRE · AI Red Team · SOC · 아키텍처 · 제품 · 법무) |
| 08 | 3단계 도입 로드맵과 단계별 완료 기준 |
| 09 | 사고·방어 워크스루 3건 (XPIA, 메모리 오염 40%→80%, 과도한 권한) |
| 10 | 안티패턴과 판단 기준 |
| 11 | 참고 자료 (1차·2차 출처 링크) |

## 연계 시뮬레이터

가이드의 9장 시나리오는 직접 조작해 볼 수 있습니다.
**[AISP 텔레메트리 시뮬레이터 →](https://jeonck.github.io/aisp-telemetry-simulator/)**
개입 지점을 `OFF / ANNOTATE / BLOCK`으로 바꾸면 결과가 **차단 / 주석 후 통과 / 침해**로 달라지고, 그 판정이 KQL로 조회됩니다.

## 구조

```
index.html   # 전체 문서 (CSS·SVG·JS 포함, 빌드 없음)
README.md
```

- 정적 HTML 한 파일. 외부 폰트·트래커·CDN 없이 동작합니다.
- GitHub Pages(legacy, `main` / root)로 배포됩니다.
- 인쇄 시 사이드바·상단바가 숨겨져 문서로 출력됩니다.

## 근거와 한계

- OWASP·Microsoft 공식 문서, Microsoft Security Blog, Microsoft Learn은 **1차 자료**로 표기했습니다.
- Cloud Security Alliance 연구 노트와 전문가 LinkedIn 글은 **2차 자료**로 구분했습니다.
- AISP 내부 아키텍처처럼 공개 자료로 확인되지 않는 부분은 **해석**으로 표시했습니다.
- 이 문서는 학습·면접 대비용이며 Microsoft 또는 OWASP의 공식 문서가 아닙니다.

## 언어

- 기본 언어는 **영어(EN)** 입니다. 저장된 선택이 없는 첫 방문은 `<html lang="en">`, 영어 본문, EN 활성 토글 상태로 열립니다.
- 헤더 우측 **KO / EN** 토글로 전체 문서(본문·표·다이어그램 라벨·목차·참고 자료)를 전환합니다.
- 선택한 언어는 브라우저에 저장되어 다음 방문에도 유지됩니다.
- 모든 내용이 한 파일(`index.html`)에 두 언어로 들어 있어 빌드나 외부 요청이 없습니다.

## 라이선스

문서 내용은 자유롭게 참고하되, 인용 시 출처를 남겨 주세요.
