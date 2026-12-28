# Zafonyx Local — 공개 보안 문서

[Zafonyx Local](https://www.zafonyx.com)은 Windows, macOS, iOS, visionOS, Android용 로컬 우선(local-first) 비밀번호 관리자이자 시크릿 저장소입니다. 이 저장소는 제품의 공개 보안 문서입니다. 즉, 제품이 무엇을 보호하는지, 어떻게 보호하도록 설계되었는지, 그리고 무엇을 주장하지 않는지를 다룹니다.

| | |
|---|---|
| | | | **Document status** | Public |
| **적용 대상** | 릴리스 2.0 ~ 2.4.1 (Shipped) 및 2.5.0 (Planned) |
| **대상 독자** | 보안 검토자, 조달 팀, 통합 담당자, 사용자 |
| **라이선스** | [CC BY-ND 4.0](../../LICENSE) |

---

## 30분 안에 이 제품 평가하기

첫인상 수준의 판단에 도달하기 위해 NDA, 영업 통화, 설문지가 필요하지 않습니다. 아래 순서대로 읽고, 검토 기준이 충족되는 지점에서 멈추십시오.

| 시간 | 읽을 문서 | 답하는 질문 |
|------|------|-------------------------|
| 5분 | 이 페이지 | 무엇이며, 솔직히 무엇이 아닌가? |
| 10분 | [암호화](cryptography.md) | 어떤 프리미티브, 어떤 키, 어디에 저장되는지, 무엇이 입증되지 않았는지 |
| 5분 | [위협 모델](threat-model.md) | 누구로부터 방어하며, 누구로부터는 명시적으로 방어하지 않는지 |
| 5분 | [데이터 보호](data-protection.md) | 기기 밖으로 나갈 수 있는 것(매우 적음)과 그 통제 주체 |
| 5분 | [보증](assurance.md) 및 [미해결 질문](open-questions.md) | 무엇이 검증되었고, 무엇이 설계에 불과하며, 무엇이 입증되지 않았는지 |

그런 다음 [엔터프라이즈 FAQ](enterprise-faq.md)를 사용하여 위 내용을 조달 설문지에 매핑하고, 취약점을 신고하려면 [SECURITY.md](SECURITY.md)를 참조하십시오.

---

## 제품이란 무엇인가

- **로컬 우선.** 볼트와 그 키는 기기에 남습니다. 둘 중 어느 것도 보관하는 서버가 없고, 클라우드 동기화도 없으며, 볼트 사용에 계정이 필요하지 않습니다.
- 하나의 공유 사용자 인터페이스로 **다섯 개 플랫폼** 지원: Windows, macOS, iOS, visionOS, Android. Linux는 계획 중이며, 웹은 지원되지 않고 가까운 시일 내 계획도 없습니다.
- 플랫폼 스토어를 통하거나, 단일 기기 빌드의 경우 직접 구매하는 **일회성 구매**. 구독은 없습니다.
- 2.4.1까지 **Shipped**: 사용자 존재 확인 후에만 해제되는 하드웨어 래핑 볼트 키, 검증된 마이그레이션이 적용된 암호화 관계형 저장소, 봉인된 백업 컨테이너, 인증된 포스트 양자 전송, 내장 인증기, 플랫폼 인증기로서의 패스키.
- **Planned**: 은행 카드 및 암호화폐 백업 레코드용 Wallet 섹션(2.5.0). 계획된 자료는 설계이며 출시된 동작이 아니며, 등장하는 모든 곳에서 그렇게 표시됩니다.

---

## 문서 지도

| 문서 | 답하는 내용 | 읽어야 하는 사람 |
|----------|---------|--------------------|
| [cryptography.md](cryptography.md) | 프리미티브, 파라미터, 키 계층, 보관 등급, 주장 식별자 | 암호학자 또는 보안 아키텍트 |
| [threat-model.md](threat-model.md) | 자산, 공격자, 신뢰 경계, 잔여 위험 | 위험 평가 또는 설계 검토를 수행하는 사람 |
| [data-protection.md](data-protection.md) | 데이터 인벤토리, 유출 경로, 제3자, 보존 | 개인정보 책임자, DPO, 법률 검토자 |
| [data-monitor.md](data-monitor.md) | 관찰한 트래픽을 주장과 비교하기 위한 실습용 네트워크 캡처 절차 | 유출 트래픽을 직접 검증하려는 사람 |
| [assurance.md](assurance.md) | 무엇이 검증되었고, 어떻게, 무엇이 인증되지 않았는지 | 주장을 읽는 대신 감사하는 사람 |
| [enterprise-faq.md](enterprise-faq.md) | 조달 형태의 답변, N/A 목록, NDA 경계 | 공급업체 설문지를 작성하는 사람 |
| [glossary.md](glossary.md) | 이 문서들에서 사용되는 모든 용어 | 제품이나 도메인이 처음인 사람 |
| [milestones/00-overview.md](milestones/00-overview.md) | 아키텍처, 의존성, 교차 관심사 불변식 | 전체 시스템을 한 페이지로 보고 싶은 사람 |
| [milestones/](milestones/) m0–m7 | 마일스톤당 문서 하나: 목표, 문제, 설계, 기각된 대안, 속성, 위험 | 특정 보장을 검토하는 사람 |
| [open-questions.md](open-questions.md) | 미해결 범위 결정, 알려진 한계, 주장을 읽는 방법 | 각 주장이 어디까지 미치는지 판단하는 사람 |
| [SECURITY.md](SECURITY.md) | 취약점 신고 방법 | 연구자 또는 발견 사항을 분류하는 사람 |
| [documentation-set.md](documentation-set.md) | 공개 모델: 무엇을 공개하고, 무엇을 보류하며, 그 이유 | 우리가 일관성 있는지 확인하는 사람 |

---

## 무엇을 공개하고, 무엇을 보류하는가

이 문서들은 상용 보안 제품이 일반적으로 공개하는 수준으로 작성됩니다. 즉, 독자가 설계를 판단하고 신뢰 여부를 결정하기에 충분하고, 제품을 재구현하거나 특정 빌드를 겨냥한 공격을 조준하기에는 충분하지 않은 수준입니다.

**공개**: 제품 목표, 각 마일스톤이 확립하는 보안 속성, 위협 모델, 설계 선택과 기각된 대안, 암호화 프리미티브와 사용자 대면 보장에 영향을 주는 파라미터 등급, 플랫폼이 의존하는 역량 등급, 구현 외부에서 확인 가능한 보장, 알려진 한계, 릴리스 일정.

**보류**: 플랫폼별 구현 세부 사항, 저장소 레이아웃, 함수 및 모듈 이름, 스키마 및 와이어 형식, 패키지 및 스토어 식별자, 정확한 튜닝 임계값과 비용 파라미터, 그리고 모든 자격 증명 또는 기기별 값.

서면 계약 하에 제공되는 내용을 포함한 전체 모델은 [documentation-set.md](documentation-set.md)에 있습니다. 제품 튜닝 값은 범위 또는 정성적 진술로 공개됩니다. 공개 표준에 의해 고정된 상수 — 기본 일회용 코드 주기, 암호 키 크기 — 는 정확히 공개됩니다. 이를 보류하는 것은 이미 공개 도메인에 있는 표준을 모호하게 만들 뿐이기 때문입니다.

---

## 우리가 주장하지 않는 것

검토자는 이 목록보다 강한 해석을 배제해야 합니다:

- **아직 제3자 보안 감사 또는 인증이 없습니다.** SOC 2, ISO/IEC 27001, FIPS 140-3, Common Criteria 검증은 보유하거나 암시하지 않습니다. [보증](assurance.md)은 무엇이 검증되었고 무엇이 검증되지 않았는지 명시합니다.
- **침해된 운영 체제에 대한 보호는 없습니다**, 암호화 작업 중 실행 중인 프로세스에 주입된 코드에 대한 보호도 없습니다. 하드웨어 래핑은 오프라인 사본과 저장 중인 메모리를 강화하지만, 런타임 샌드박스는 아닙니다.
- **클라우드 없음, 동기화 없음, 복구 없음.** 서버 측 볼트도, 키 에스크로도, 잊어버린 백업 암호 문구를 복구할 방법도 없습니다. 이는 설계 속성이지 누락된 기능이 아닙니다.
- **서버 보관 볼트 없음, 서버 강제 라이선스 없음.** 어떤 서버도 볼트 데이터, 에스크로 키, 또는 볼트 사본을 보관하지 않습니다. 구매 확인을 위해 플랫폼 스토어 — 또는 단일 기기 빌드의 경우 벤더의 자격 엔드포인트 — 가 조회되며, 둘 다 볼트 데이터를 수신하지 않습니다.
- **Planned 마일스톤은 설계입니다.** M5–M6은 의도된 범위를 설명하며, 출시된 동작이 아니고 출시 전까지 어떤 보장도 제공하지 않습니다.

---

## 저장소 레이아웃

```
README.md                 repository switchboard (all locales)
SECURITY.md               repository security switchboard (all locales)
LICENSE                   CC BY-ND 4.0
Makefile                  single entry point for the documentation check
docs/en/                  English document set (this tree)
docs/en/README.md         this page
docs/en/SECURITY.md       English vulnerability disclosure policy
docs/en/documentation-set.md  disclosure model and milestones index
docs/en/milestones/       one document per milestone, m0 through m7
docs/{locale}/            translated mirrors of this tree
tools/docs_check.py       disclosure and consistency gate
tools/hooks/              commit-msg hook rejecting an automated co-author trailer
.github/workflows/        runs the gate on every push and pull request
```

게이트는 모든 푸시와 풀 리퀘스트에서 CI로 실행되므로, 공개 모델을 벗어난 문서나 서로 모순되는 두 문서는 검토에서 잡히는 대신 빌드를 실패시킵니다. 또한 커밋 기록을 스캔하여 커밋을 작성하는 도구의 공동 작성자 트레일러를 거부하므로, 에이전트가 이 저장소의 기여자로 인정되는 일은 없습니다. 로컬에서는 `make check`가 동일한 작업을 실행합니다. `make self-test`는 규칙이 여전히 작동함을 증명합니다.

동일한 트레일러는 커밋이 존재하기 전에 `commit-msg` 훅에 의해 거부됩니다. 클론당 한 번 활성화하십시오:

```bash
git config core.hooksPath tools/hooks
```

트레일러를 포함한 메시지는 즉시 거부되므로 기록에 도달할 수 없고, 이후에 다시 작성할 필요도 없습니다.

## 취약점 신고

공개 이슈를 열지 마십시오. 비공개 채널, 범위, 포함할 내용은 [SECURITY.md](SECURITY.md)를 참조하십시오. 실제 볼트 내용, 비밀번호, 시드, 개인 키를 절대 보내지 마십시오.

## 라이선스

이 문서들은 [CC BY-ND 4.0](../../LICENSE)에 따라 라이선스됩니다. 수정하지 않고 출처를 표시하여 재배포할 수 있습니다. 제품 자체는 독점 소프트웨어입니다.
