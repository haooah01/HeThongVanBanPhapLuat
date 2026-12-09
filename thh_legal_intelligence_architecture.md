# THH-LEGAL INTELLIGENCE ARCHITECTURE
**다층적 법률 추론 및 검증 시스템 아키텍처 (베트남 법령 및 국제조약)**

* **시스템 식별 코드:** `THH-LEGAL-INTELLIGENCE-001`
* **명세서 버전:** `2.0.0-ENTERPRISE`
* **기준 일자:** `2026년 12월 9일` (`09/12/2026`)
* **적용 범위:** 베트남 사회주의 공화국 법령 체계 및 관련 국제조약
* **핵심 목표:** 단순한 *법령 텍스트 검색 모델*에서 벗어나, *법규범의 수집·분해·논리적 추론·12단계 다층 검증 및 감사 가능한(Auditable) 법리 논증 재현 시스템*으로의 전환.

---

## 경영진 요약 (EXECUTIVE SUMMARY)

전문적인 법률 리서치 및 실무에 있어 법령 검색 웹사이트 목록을 보유하는 것은 표층적인 필요조건에 불과합니다. 전문가 수준의 법적 결론은 단순 키워드 일치나 2차 해설서의 수량에 의존해서는 안 되며, 반드시 **폐쇄형 종단간 검증 체인(End-to-End Verification Chain)**을 통해 도출되어야 합니다.

시스템이 산출하는 모든 법적 결론은 다음 **07가지 독립적 연결고리**를 통해 역추적 가능해야 합니다.
1. **규범적 출처:** 원천 법규범문서(VBQPPL) 및 해당 조항.
2. **제정 권한:** 헌법 및 법률에 따른 제정 기관, 문서 형식 및 관할권의 한계.
3. **시점적 효력(Temporal Validity):** 법률 사건 발생 시점($T_{\text{event}}$)에 실제로 유효하게 시행 중이던 법령 버전.
4. **구조적 연관성(Legal Dependencies):** 준용·인용 조항, 하위 시행령·시행규칙, 개정·보완, 통합법령(합본) 및 경과규정.
5. **해석 및 실무 근거:** 입법 연혁, 유권해석 및 적용 지침, 공식 판례(*Án lệ*) 및 사법·행정 실무 관행.
6. **논리적 추론 과정:** 법규범의 구조적 분해와 검증된 핵심 사실관계에 대한 체계적 적용.
7. **불확실성 범위(Uncertainty Margin):** 식별된 법령 간 충돌, 대립하는 법해석 및 잠재적 법적 리스크.

> **불변의 원칙:** *2차 참고자료의 수량이 논증의 신뢰도를 결정하지 않는다. 관보(전자관보)를 통해 정확한 유효 버전이 검증된 단 하나의 공식 원문 법령이 수십 편의 상업적 해설 기사보다 우월한 법적 가치를 지닌다.*

---

## 제1장: 법률 데이터 출처의 계층화 및 표준화

시스템은 증명력과 법적 구속력을 기준으로 모든 입력 데이터를 **03개 출처 그룹**으로 엄격히 분리합니다.

### 1.1. A그룹: 국가 공식 원천 법령 출처 (Primary Official Sources)
법령 원문의 진정성 및 법적 구속력을 검증할 수 있는 유일한 1차 출처 그룹입니다.

| 연번 | 시스템 / 포털 명칭 | 접속 주소 | 활용 기능 및 기술적 통제 규칙 |
| :--- | :--- | :--- | :--- |
| **01** | **국가 법규범문서 데이터베이스** *(최우선 순위)* | `vbpl.vn` | 중앙에서 지방까지 모든 법규범문서를 포괄하는 핵심 저장소. 문서 속성, 효력 이력, 연관 법령 및 통합법령 조회. <br>*기술적 유의사항:* 국가기관 내부 편집 시스템인 `bientap.vbpl.vn`과 엄격히 구분하며, 공적 인용에 사용하지 않음. |
| **02** | **베트남 사회주의 공화국 전자관보** *(원문 대조 표준)* | `congbao.chinhphu.vn` | 관보 게재 여부, 관보 호수, 게재일 및 원문 PDF 파일 검증의 법적 기준. <br>*법적 규칙:* **시행규칙 제02/2025/TT-VPCP호**에 따라, 첨부 파일 간 형식 차이가 있을 경우 전자관보의 전자서명 PDF가 최우선 공식 원본임. |
| **03** | **정부 법령 시스템** | `vanban.chinhphu.vn` | 법률, 결의, 의정(시행령), 결정, 통지(시행규칙), 통합법령 및 행정 지시문 대조. 문서 번호, 서명자 및 원본 첨부파일 검증. |
| **04** | **국가 법률 포털** | `phapluat.gov.vn`<br>`vietnamlaw.gov.vn` | 정책 데이터, 행정절차, 법률구조 및 법규범에 대한 공식 의견·건의 접수를 위한 국가 통합 창구. |
| **05** | **사법부(법무부) 포털** | `moj.gov.vn` | 법령 심사·검토·체계화, 법안 입안 평가 및 민사·행정 판결 집행 실무 데이터 조회. |
| **06** | **국제조약 데이터베이스** *(외교부)* | `treaty.mofa.gov.vn` | 양자·다자 조약, 서명일, 비준·승인일, 베트남에 대한 발효일 및 유보 조항 조회. 외국인 투자, 무역, 조세, 지식재산권 등 섭외 사건에 필수 적용. |
| **07** | **베트남 법전 (*Bộ Pháp điển*)** | `phapdien.moj.gov.vn` | 현행 유효 규범을 45개 주제 및 항목별로 체계화한 도구. <br>*한계:* 전체 규범 구조 파악용으로만 활용하며, 원문 법령 및 효력 이력 검증을 대체하지 않음. |

### 1.2. B그룹: 사법 및 재판 실무 출처 (Judicial & Enforcement Sources)
"법전 속의 법(Law in Books)"을 넘어 "살아 움직이는 실무상의 법(Law in Action)"을 분석하기 위한 필수 출처입니다.

* **최고인민법원 포털 (`toaan.gov.vn`):** 재판 실무 지침, 사법 질의회신 및 공식 판례(*Án lệ*) 목록 조회.
* **법원 판결·결정 공개 포털 (`congbobanan.toaan.gov.vn`):** 공개된 확정 판결문 및 결정문을 통한 재판부 논리 분석.
* **최고인민검찰원 포털 (`vksndtc.gov.vn`):** 검찰 업무 규정 및 재판 감독·항소 실무 지침 조회.
* **민사판결집행 시스템 (`moj.gov.vn` / THADS 전문 포털):** 판결 집행 절차, 표준 서식 및 집행 실무 조회.

> **사법 자료의 법적 효력 구분 규칙:**
> 1. **최고인민법원 재판관회의 결의:** 일반적 구속력을 갖는 공식 법규범문서(VBQPPL)에 해당함.
> 2. **판례 (*Án lệ*):** 구체적 사건에 관한 확정 판결 중 최고인민법원 재판관회의가 선정하고 최고인민법원장이 공포하여 각급 법원이 재판 시 연구·적용하도록 한 법리 및 판단.
> 3. **일반 판결문:** 개별 사건의 재판 실무 참고자료에 불과하며, 인터넷에서 검색된 일반 판결문을 공식 판례와 **절대 동일시해서는 안 됨**.

### 1.3. C그룹: 상업용 데이터베이스, 학술 자료 및 AI 보조 도구
* **상업용 법률 데이터베이스:** *Thư viện Pháp luật (`thuvienphapluat.vn`)*, *Luật Việt Nam (`luatvietnam.vn`)*, *LawNet*. 신속한 검색, 연관 법령 도식 파악 및 쟁점 도출에 유용하나 관보를 대체하는 법적 증명력은 없음.
* **학술 및 이론 자료:** *입법연구지(Tạp chí Nghiên cứu Lập pháp)*, *법학지(Tạp chí Luật học)*, 법학 전문대학원 교재 및 박사학위 논문. 대립하는 법해석 학파 및 반론 논리 발굴에 활용.
* **인공지능(AI) 도구:** 요약, 키워드 추천 및 데이터 구조화 엔진으로만 기능하며, **어떠한 경우에도 법적 근거로 간주하지 않음**.

---

## 제2장: 5계층 법률 지도 모델 및 6차원 분석 매트릭스

### 2.1. 5계층 법률 정보 아키텍처 지도
시스템은 개별 문서를 단편적으로 조회하지 않고, 모든 규범을 다음 5계층 공간 구조에 배치하여 분석합니다.

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│ 제1계층: 헌법 계층 (Constitutional Tier)                                    │
│ 헌법, 국가권력 조직 원칙, 기본적 인권 및 국민의 권리·의무                   │
├─────────────────────────────────────────────────────────────────────────────┤
│ 제2계층: 법률 계층 (Statutory Tier)                                         │
│ 법전, 법률, 국회 결의, 법령(Pháp lệnh), 국회상무위원회 결의                 │
├─────────────────────────────────────────────────────────────────────────────┤
│ 제3계층: 시행령·시행규칙 계층 (Implementing & Guiding Tier)                 │
│ 정부 의정(시행령), 총리 결정, 부처 통지(시행규칙), 합동통지, 지방 법규범    │
├─────────────────────────────────────────────────────────────────────────────┤
│ 제4계층: 해석 및 집행 계층 (Interpretation & Enforcement Tier)              │
│ 최고인민법원 재판관회의 결의, 판례(Án lệ), 판결문, 행정처분, 유권해석 공문  │
├─────────────────────────────────────────────────────────────────────────────┤
│ 제5계층: 학술 평가 및 입법 연구 계층 (Evaluation & Research Tier)           │
│ 입법 연혁, 법안 제안이유서·심사보고서, 법학 이론, 비교법 연구 데이터         │
└─────────────────────────────────────────────────────────────────────────────┘
```
*(주: 본 도식은 체계적 분석을 위한 정보 아키텍처 모델이며, 엄밀한 규범적 효력 서열은 현행 「법규범문서 공포법」을 준수함).*

### 2.2. 6차원 동시 검증 매트릭스 (6D Legal Scope Matrix)
전국적으로 유효한 법령이라 하더라도 특정 사안에는 적용되지 않거나 무효일 수 있습니다. 모든 규범은 다음 6가지 차원의 필터를 동시에 통과해야 합니다.

| 분석 차원 | 핵심 통제 질문 | 누락 시 발생 리스크 |
| :--- | :--- | :--- |
| **1. 제정 권한** *(Competence)* | 어느 기관이 제정했는가? 문서 형식과 위임 권한의 범위가 적법한가? | 권한 외 제정 법령 또는 위법한 규범적 내용을 담은 일반 행정공문 적용 오류. |
| **2. 규율 내용** *(Material Scope)* | 해당 규범이 규율하는 구체적인 사회관계, 거래 또는 행위는 무엇인가? | 법제 간 개념 혼동(예: 민사계약과 상사계약 규정의 오적용). |
| **3. 시간적 범위** *(Temporal Scope)* | 언제 발효되었는가? 사건 발생 시점에 적용되는가? 소급효가 인정되는가? | 이미 폐지된 구법 적용 또는 아직 발효되지 않은 신법의 조기 적용 오류. |
| **4. 공간적 범위** *(Territorial Scope)* | 베트남 전국에 적용되는가, 아니면 특정 성·시·특구에만 한정 적용되는가? | 특정 지역의 특례 규정을 타 지역 발생 사건에 잘못 적용. |
| **5. 인적 범위** *(Personal Scope)* | 개인, 내국법인, 또는 외국인투자기업(FIE) 중 누구에게 적용되는가? | 주체별 특수 법정 요건 및 면제 조항 누락. |
| **6. 집행 및 절차** *(Enforcement)* | 관할 기관은 어디인가? 절차, 소멸시효·제척기간 및 제재 수단은 무엇인가? | 실체적 권리는 정확히 도출했으나 관할 위반 또는 시효 도과로 권리 구제 실패. |

---

## 제3장: 12단계 법률 검증 아키텍처 (`THH-LEGAL VERIFICATION ENGINE`)

시스템 내 모든 법적 결론은 출처 수집부터 최종 보고서 발행까지 **12개의 독립된 검증 관문(Verification Gates)**을 통과해야 합니다.

| 단계 | 기술 명칭 | 필수 검증 내용 | 통과 기준 (Pass Criteria) |
| :--- | :--- | :--- | :--- |
| **L1** | **Source Authenticity** *(출처 진정성)* | 자료의 출처가 제정 기관, 전자관보 또는 국가 데이터베이스인지 검증. | 공식 A그룹 또는 B그룹 출처로부터의 진정한 유래 확인. |
| **L2** | **Document Identity** *(문서 동일성)* | 문서 번호, 기호, 문서 종류, 제정 기관, 서명자, 제정일 및 제명 대조. | 번호는 같으나 연도·종류·제정 기관이 다른 문서 간 혼동 원천 차단. |
| **L3** | **Authentic Text** *(원문 정확성)* | 조항 전문을 전자관보의 전자서명 PDF 또는 공식 보관 원본과 대조. | 글자, 문장부호, 숫자 및 단위가 공식 원본과 100% 일치. |
| **L4** | **Temporal Validity** *(시점적 유효성)* | 제정일, 관보 게재일, 발효일, 효력 정지일 및 실효일 검증. | 사건 발생 시점($T_{\text{event}}$)에 유효하게 시행 중이던 정확한 버전과 일치. |
| **L5** | **Amendment Lineage** *(개정 이력 추적)* | 모든 개정, 보완, 정정, 대체, 폐지, 효력 정지 및 경과규정 연쇄 추적. | $T_{\text{event}}$ 기준 현행 조문 상태 완벽 재구성(폐지 조항 배제). |
| **L6** | **Competence & Legality** *(권한 및 적법성)* | 제정의 법적 근거, 형식적 권한 및 상위 법령과의 합헌·합법성 검증. | 적법한 위임 근거 존재 및 상위 규범 위반 부재 확인. |
| **L7** | **Scope Matching** *(적용 범위 정합성)* | 사안의 사실관계를 규범의 공간·시간·주체·행위 요건과 정밀 대조. | 해당 조항이 검토 대상 법률관계를 직접 규율함을 입증. |
| **L8** | **Legal Dependency** *(법적 의존성 추적)* | 용어 정의 조항, 내·외부 준용 조항, 하위 시행령 및 시행규칙 전면 추적. | 선행 조건, 절차 규정 및 연계 제재 조항의 누락 제로화. |
| **L9** | **Conflict Detection** *(규범 충돌 탐지)* | 동일 법령 내 조항 간, 동급 법령 간 또는 상·하위 법령 간 모순 검토. | 모든 규범 충돌 식별 및 법정 충돌 해결 원칙 적용 완료. |
| **L10** | **Interpretative Verification** *(해석 타당성 검증)* | 문리적·체계적·역사적·목적론적 해석 및 공식 판례·유권해석 대조. | 특정 법해석 채택에 대한 논리적이고 설득력 있는 근거 제시. |
| **L11** | **Adversarial Review** *(대립적 반론 검증)* | 반박 가설 수립, 법정 예외 사유, 면책 요건 및 대립 해석 검토. | 상대방 대리인이나 재판부의 엄격한 반박에도 논리가 유지됨을 입증. |
| **L12** | **Reproducibility Audit** *(재현 가능성 감사)* | 전체 인용 근거, 버전 코드, 출처 URL, 조회 일시 및 추론 경로 패키징. | 제3의 독립된 법률 전문가가 동일 과정을 재현하여 동일 결론 도출 가능. |

> **통제 회로 차단 규칙 (Circuit Breaker Rules):**
> * **L1~L8 중 어느 하나라도 미통과 시:** 시스템은 해당 규범이 사안을 규율한다는 긍정적 결론을 내리는 것이 **엄격히 금지**됩니다.
> * **L9~L11 미해결 시:** 시스템은 반드시 분쟁 또는 다의성 경고 라벨(`CONFLICTED` / `CONDITIONAL`)을 부여해야 합니다.
> * **L12 미통과 시:** 해당 결과물은 감사 가능한 리서치 저장소 등록에서 배제됩니다.

### 3.1. 8단계 교차 검증 프로토콜 (8-Pass Cross-Verification Protocol)
권리·의무 또는 법적 책임을 직접 결정하는 핵심 조항에 대해서는 08단계의 독립 교차 검증을 수행합니다 *(주의: 동일 PDF 파일의 사본 8개는 단 1개의 출처로만 산정)*:
1. **1차 (`vbpl.vn`):** 문서 속성, 효력 상태 및 연혁 타임라인 점검.
2. **2차 (`congbao.chinhphu.vn`):** 전자서명된 공식 전자관보 게재본 검증.
3. **3차 (`vanban.chinhphu.vn`):** 문서 일건 서류 및 관련 통합법령 대조.
4. **4차 (제정 기관 포털):** 제정 기관이 발표한 공식 보도자료, 정정 공고 또는 해설 자료 확인.
5. **5차 (개정 법령 원문):** 통합법령의 정확성 검증을 위해 개별 개정 법령의 수정 조항 직접 열람.
6. **6차 (하위 시행 법령):** 해당 조항의 집행을 구체화한 의정(시행령) 및 통지(시행규칙) 검증.
7. **7차 (`toaan.gov.vn` & `congbobanan.toaan.gov.vn`):** 해당 조항을 해석한 재판관회의 결의, 판례 및 판결문 검토.
8. **8차 (독립 학술 문헌):** 입법 미비점 분석, 비판적 평석 및 대안적 해석론 탐색.

### 3.2. 문서 수명주기 상태 머신 (Document Lifecycle State Machine)
데이터베이스 내 모든 법령은 **「법규범문서 공포법」 제64/2025/QH15호 제57조 및 제58조**에 따라 **07가지 수명주기 상태**로 관리됩니다.
1. `ISSUED & PUBLISHED`: 공식 서명 및 공포 완료.
2. `IN_FORCE`: 전면 발효(또는 단계적 시행 일정에 따른 일부 발효).
3. `AMENDED / SUPPLEMENTED`: 후속 법령에 의해 개정 또는 보완됨.
4. `RECTIFIED / SUSPENDED`: 기술적 정정(오탈자 수정) 또는 전부·일부 효력 정지.
5. `CONSOLIDATED`: 통합법령(*Văn bản hợp nhất*)으로 기술적 합본 처리됨. *(주의: 통합법령은 검색 편의를 위한 참고자료일 뿐이며, 공식 법적 인용 시에는 반드시 원법령과 개정법령을 함께 인용해야 함).*
6. `EXPIRED / REPEALED`: 유효기간 만료, 폐지 또는 대체로 인해 전부·일부 실효됨.
7. `TRANSITIONAL_ACTIVE`: 본 법령은 실효되었으나, **경과규정(부칙)**에 따라 진행 중인 기존 거래·절차에 대해 특정 조항이 **계속 적용**되는 상태.

---

## 제4장: 08대 심층 법률 추론 메커니즘 (`LEGAL REASONING ENGINE`)

시스템은 법규범의 논리 구조를 처리하기 위해 08개의 전문 추론 엔진을 가동합니다.

### 메커니즘 1: 규범 구조 분해 (`Rule Decomposition`)
모든 법규범은 4요소 구조 방정식으로 표준화됩니다.
$$R = (H, D, C, E)$$
* $H$ *(Hypothesis — 가정)*: 규범을 작동시키는 사실적 전제, 조건, 주체, 시간 및 공간 요건.
* $D$ *(Disposition — 처분/행위규범)*: 규정된 행위 준칙(허용, 금지, 작위 의무) 또는 권한.
* $C$ *(Consequence / Sanction — 법적 효과/제재)*: $D$의 이행 또는 위반 시 발생하는 국가의 제재 수단이나 법적 결과.
* $E$ *(Exception — 예외)*: $H$가 충족되더라도 $(D, C)$의 적용을 배제하는 법정 예외, 면책 또는 특수 항변 사유.

*6단계 핵심 추출 프로토콜:* (1) 수범자(주체)는 누구인가? $\rightarrow$ (2) 규범을 발동시키는 사건은 무엇인가? $\rightarrow$ (3) 구체적인 의무·권리 내용은 무엇인가? $\rightarrow$ (4) 이행 기한 및 절차는 어떠한가? $\rightarrow$ (5) 예외 사유 $E$가 존재하는가? $\rightarrow$ (6) 법적 효과 및 제재 $C$는 무엇인가?

### 메커니즘 2: 법적 의존성 그래프 매핑 (`Legal Dependency Mapping`)
어떠한 조항도 고립된 상태로 분석하지 않습니다. 시스템은 중심 조항을 다음 요소들과 연결하는 방향성 그래프 $G = (V, E_{dep})$를 자동 구축합니다.
* 용어 정의 조항(통상 법률 제2조 또는 제3조).
* 내부 준용 조항(동일 법령 내 타 조항) 및 외부 준용 조항(타 법령 조항).
* 구체적 시행 기준을 정한 의정(시행령) 및 절차를 정한 통지(시행규칙).
* 대응하는 행정제재(과태료·행정처분), 형사책임 또는 민사상 손해배상 규정.

### 메커니즘 3: 시점 기준 법률 추론 (`Temporal Legal Reasoning`)
분석 질문을 *"현재 법률이 무엇을 규정하는가?"*에서 *"사건 발생 시점 $T_0$에 유효하던 어느 버전의 법률이 본 사안을 규율하는가?"*로 전환합니다.

| 시점 마일스톤 및 데이터 | 점검 파라미터 | 법적 적용 효과 |
| :--- | :--- | :--- |
| **$T_{\text{event}}$** (행위·거래 발생 시점) | 법률 행위 또는 사건이 발생한 정확한 일시 특정. | 법령 버전 추출을 위한 기준 타임스탬프 고정. |
| **$T_{\text{law\_old}}$** ($T_{\text{event}}$ 당시 시행법) | $T_{\text{event}}$ 당일 기준 유효 상태 검증. | 대원칙: 행위 발생 시점에 시행 중이던 법령 적용(행위시법주의). |
| **$T_{\text{law\_new}}$** ($T_{\text{event}}$ 이후 제·개정법) | 소급효(*hồi tố*) 인정 규정 유무 점검. | 공익상 불가피한 경우 또는 범죄자·위반자에게 유리한 경우로서 법률에 명시된 예외 외에는 소급 적용 엄격 금지. |
| **$T_{\text{transition}}$** (경과규정) | 신법 부칙(말미 장)의 경과조치 조항 검토. | 신법 시행 전 성립하여 진행 중인 법률관계에 구법과 신법 중 어느 것을 적용할지 확정. |

### 메커니즘 4: 위계 및 권한 추론 (`Hierarchical Reasoning`)
규정 간 충돌 시 *"신법 우선"*을 기계적으로 적용하지 않고, 다음 엄격한 우선순위 매트릭스를 적용합니다.
1. 헌법 $\rightarrow$ 법전·법률·국회 결의 $\rightarrow$ 법령·국회상무위원회 결의 $\rightarrow$ 국가주석 명령·결정 $\rightarrow$ 정부 의정(시행령) $\rightarrow$ 총리 결정 $\rightarrow$ 최고인민법원 재판관회의 결의 $\rightarrow$ 부처 통지(시행규칙) $\rightarrow$ 지방 법규범문서.
2. **일반법**(*Lex Generalis*)과 **특별법**(*Lex Specialis*) 간의 관계.
3. 해당 시점의 효력 체계를 지배하는 법정 규범 충돌 해결 원칙.

### 메커니즘 5: 체계적 법해석 (`Systematic Interpretation`)
05가지 표준 법해석 방법을 동시에 적용합니다.
1. **문리적 해석 *(Grammatical/Textual)*:** 베트남어 법률 전문용어의 문언적 의미와 문법 구조 분석.
2. **체계적 해석 *(Systematic)*:** 해당 조항을 편·장·절의 구조, 당해 법률의 기본원칙 및 전체 법질서와의 맥락 속에서 해석.
3. **역사적 해석 *(Historical)*:** 구법 조항 및 개정 연혁과의 비교를 통해 입법자의 의도 변화 추적.
4. **목적론적 해석 *(Teleological)*:** 정부 법안 제안이유서(*Tờ trình*) 및 국회 위원회 심사보고서(*Báo cáo thẩm tra*)를 통해 입법 정책 목적 규명.
5. **실무적·사법적 해석 *(Pragmatic/Judicial)*:** 최고인민법원의 통일적 해석 기준 및 주무 관청의 유권해석 대조.

> *절대적 한계:* 어떠한 해석 방법도 법규범에 근거가 없는 **새로운 법적 의무나 제재를 창설하는 수단**으로 사용될 수 없습니다.

### 메커니즘 6: 판례 및 재판 실무 비교 (`Case Matching Engine`)
검토 중인 사안을 공식 판례 및 공개 판결문과 다음 08개 구조적 변수를 통해 비교·분석합니다.
1. 당사자의 법적 지위 및 자격;
2. 분쟁 대상 법률관계의 본질;
3. 핵심 객관적 사실관계의 전개;
4. 입증 증거의 구조;
5. 사건 당시 적용된 준거 규범;
6. 해결해야 할 핵심 법적 쟁점(*Legal Issue*);
7. 법원의 핵심 판결 이유(*Ratio Decidendi*);
8. 최종 주문 및 결론.

### 메커니즘 7: 대립적 반론 추론 (`Adversarial Legal Reasoning`)
시스템 스스로 상대방 변호사 또는 상급심 재판부의 입장에서 자가 반박을 수행하여 결론의 견고성을 검증합니다(06대 필수 질문):
1. 본 결론을 **지지하는** 가장 강력한 법적 근거와 증거는 무엇인가?
2. 본 결론에 **반대하는** 가장 강력한 법적 근거와 증거는 무엇인가?
3. 결론을 뒤집을 수 있는 특별 규정이나 법정 예외 $E$가 존재하는가?
4. 객관적 증거 없이 가정(추정) 상태로 남아 있는 사실관계는 무엇인가?
5. 문리적·체계적으로 동일하게 타당성을 갖는 제2의 해석 가능성이 존재하는가?
6. 실제 행정 실무에서 주무 관청은 어느 방향으로 법을 집행하고 있는가?

### 메커니즘 8: 반사실적 민감도 분석 (`Counterfactual Sensitivity Analysis`)
핵심 입력 변수 하나씩을 변화($\Delta x$)시켜 법적 결론의 민감도($\Delta y$)를 측정하는 시뮬레이션을 수행합니다.
* *당사자 지위가 변경될 경우(예: 내국법인에서 외국인투자기업으로 변경) $\rightarrow$ 결론이 달라지는가?*
* *행위 시점이 신법 발효일 전후로 단 1일 차이가 날 경우 $\rightarrow$ 제재 수위가 달라지는가?*
* *형식적 요건(예: 공증·인증)이 결여된 경우 $\rightarrow$ 계약 전체가 당연무효가 되는가, 아니면 법정 예외에 의해 효력이 유지되는가?*

---

## 제5장: 2026–2027 법령 전환기 관리 모듈 (2026년 12월 9일 기준 업데이트)

시스템 운용 기준일인 **2026년 12월 9일**(`09/12/2026`) 현재, 베트남 법규범 제정 및 효력에 관한 두 기본법의 역사적 교체기에 대응하기 위해 **양방향 버전 통제 엔진(`Dual-Regime Version Control`: 현행법 vs. 공포된 미래법)**을 가동합니다.

### 5.1. 2026년 12월 9일 기준 이중 법제 효력 상태
* **현행 시행 체제 (`ACTIVE REGIME` — 2026년 12월 9일 현재 적용):**
  * **「법규범문서 공포법」 제64/2025/QH15호** (`2025년 7월 1일` 발효된 **법률 제87/2025/QH15호**에 의해 일부 개정·보완됨).
  * 현행 효력 및 규범 충돌 해결 근거: **법률 제64/2025/QH15호 제4조, 제57조 및 제58조** (개정 반영).
* **공포 완료·시행 대기 체제 (`FUTURE REGIME` — 2027년 3월 1일 발효 예정):**
  * **「법규범문서법」 제32/2026/QH16호**, `2026년 11월 20일` 제16대 국회 통과.
  * **법률 제32/2026/QH16호 제81조**에 따라 본 법률은 **`2027년 3월 1일`**(`01/03/2027`)부터 시행되며, 이와 동시에 법률 제64/2025/QH15호 및 제87/2025/QH15호는 효력을 상실함(단, **제83조**에 규정된 경과조치 예외 적용).

### 5.2. 양대 체제 간 규범 충돌 해결 원칙 심층 비교

| 충돌 유형 | 현행 체제 (2027.02.28.까지 적용)<br>*근거: 개정 법률 64/2025/QH15 제58조* | 미래 체제 (2027.03.01.부터 시행)<br>*근거: 법률 32/2026/QH16 제68조* | 법률 추론에 미치는 기술적 영향 |
| :--- | :--- | :--- | :--- |
| **1. 효력 서열이 다른 문서 간 충돌** | 법적 효력이 더 높은 상위 문서의 규정을 적용함. | 상위 효력 문서 우선 적용 원칙을 그대로 유지함. | 양 기간 간 일관성 유지. |
| **2. 동일 기관이 제정한 문서 간 충돌** | 나중에 제정된 문서(신법)의 규정을 적용함. | **중대 변경:** 사안을 보다 직접적이고 구체적으로 규율하는 규정(특별법)을 우선 적용하고, 그다음으로 나중에 제정된 문서를 고려함. | `2027.03.01.`부터 동일 기관 내에서는 *특별법 우선(Lex Specialis)*이 *신법 우선(Lex Posterior)*보다 앞섬. |
| **3. 동급의 서로 다른 기관이 제정한 문서 간 충돌** | 현행 제58조 내에 직접 대응하는 명문 규정이 부재함. | **신규 보완:** 소관 분야·영역에 따라 사안을 보다 직접적이고 구체적으로 규율하는 규정을 우선 적용함. | 부처 간 동급 시행규칙 충돌 시 명확한 법적 해결 기준 제공. |
| **4. 충돌 해결이 불가능한 경우** | 기타 관련 법원칙 및 법규정을 종합 검토함. | 권한 있는 기관에 공식 유권해석 및 적용 지침을 요청하는 절차를 가동함. | 공식 유권해석 대기 상태로 전환하는 프로세스 추가. |

> **엄격 통제 경고:** `2026년 12월 9일`부터 `2027년 2월 28일`까지 시스템은 국회를 통과했다는 이유만으로 법률 제32/2026/QH16호 제68조의 규칙을 현재 사건에 **조기 적용하는 것이 절대 금지**됩니다. `2027년 3월 1일` 이후까지 걸치는 장기 전략 자문 보고서는 반드시 **이중 시나리오**(*2027년 3월 1일 이전* 및 *2027년 3월 1일 이후*)를 병렬 제시해야 합니다.

---

## 제6장: 확장 데이터 통합 및 법적 실재의 3계층 분리 원칙

단순한 문언 독해의 한계를 극복하기 위해 시스템은 **05대 맥락 데이터 저장소**를 법해석 보조 파라미터로 통합합니다.
1. **입법 연혁 (Legislative History):** 법안 초안, 정부 제안이유서, 국회 위원회 심사보고서, 수정·보완 설명보고서.
2. **사법 논증 (Judicial Reasoning):** 판례 전문, 재심·감독심 결정문, 주요 1심·항소심 판결문.
3. **행정 실무 (Administrative Practice):** 행정절차 내부 처리 지침, 이의신청·행정심판 재결례, 주무 부처 업무 지침.
4. **법학 이론 (Legal Scholarship):** 주요 법전 주석서 및 권위 있는 학술지 게재 논문.
5. **비교법 자료 (Comparative Law):** 국제조약, UNCITRAL 모델법 및 신산업 분야(데이터 거버넌스, 디지털 자산, 국경 간 전자상거래)의 국제 표준.

### 법적 실재의 3계층 분리 원칙 (Tri-Layer Legal Reality Separation)
모든 심층 분석 보고서에서 시스템은 다음 **03가지 독립된 질문**을 명확히 분리하여 기술합니다(실무상 3개 계층이 서로 다른 결과를 도출할 수 있기 때문):
1. **규범 계층 (*De Jure*):** 현행 법규범문서의 문언은 정확히 무엇을 규정하고 있는가?
2. **집행 계층 (*De Facto*):** 실제 행정기관과 법원은 이 규정을 어떻게 집행하고 판결하고 있는가?
3. **학설 계층 (*Doctrinal*):** 법학계는 이 규정을 어떻게 해석·비판하며 향후 개정 방향을 전망하고 있는가?

---

## 제7장: 품질 통제 체계 및 감사 가능한 표준 산출물 규격

### 7.1. 4대 표준 검증 상태 (Verification Statuses)
시스템은 주관적인 신뢰도 백분율 표기(예: "95% 정확")를 전면 폐지하고, **04가지 객관적 검증 상태 코드**로 대체합니다.

| 검증 상태 | 시스템 코드 | 상태 부여 조건 |
| :--- | :--- | :--- |
| **검증 완료** | `VERIFIED` | **L1~L12** 전 단계 100% 통과; 공식 출처의 정확한 유효 버전 원문 대조 완료; 논리적 완결성 확보 및 미해결 법령 충돌 부재. |
| **조건부 검증** | `CONDITIONAL` | 법적 근거는 완전히 검증되었으나(**L1~L8** 통과), 최종 결론이 아직 입증되지 않은 사실관계, 미제출 증거 또는 미이행 절차 요건에 의존하는 상태. |
| **규범 충돌·다의** | `CONFLICTED` | 법령 간 모순이 존재하거나, 법문과 집행 실무가 괴리되어 있거나, 구속력 있는 결론 없이 둘 이상의 타당한 법해석이 대립하는 상태. |
| **미검증** | `UNVERIFIED` | 입력 데이터가 2차 자료에만 의존하거나, 전자관보·국가 DB 원문 대조가 불가능하거나, 준거법 확정을 위한 기초 사실이 현저히 부족한 상태. |

### 7.2. 자동 차단되는 12대 중대 법률 오류 목록
1. 전부 또는 일부 실효된 법규범문서 인용.
2. 발효일 도래 전 신법의 조기 적용(예: `2027.03.01.` 이전 법률 제32/2026/QH16호 적용).
3. 후속 개정, 보완 또는 정정 공고 내용 누락.
4. 모법(법률)의 위임 근거 확인 없이 하위 의정(시행령)·통지(시행규칙)만 인용.
5. 일반 행정공문(*Công văn*, 통지문)을 구속력 있는 법규범문서(VBQPPL)와 혼동.
6. 인터넷에서 검색된 일반 판결문을 공식 공포된 판례(*Án lệ*)와 혼동.
7. 법률·시행령에 근거 없는 법적 의무나 제재를 일반 행정공문을 근거로 창설·추론.
8. 지방 법규범(성급 인민의회 결의, 인민위원회 결정)의 지역적 효력을 전국적 효력으로 오인.
9. 섭외 사건에서 베트남이 가입한 국제조약을 누락(국제조약 우선 적용 원칙 위반).
10. 확증 편향(*Confirmation Bias*): 초기 가설에 유리한 조항만 찾고 예외·반대 조항을 누락.
11. AI 모델이 요약·생성한 문장을 법조문 원문 인용과 혼동.
12. 핵심 사실관계가 충분히 검증되지 않은 상태에서 단정적·절대적 결론 도출.

### 7.3. 16개 항목 표준 법률 리서치 보고서 규격
**THH Legal Intelligence**의 모든 최종 산출물은 다음 16개 항목으로 구성된 표준 감사 보고서 형식으로 패키징됩니다.

1. **`01. Legal Issue`:** 해결해야 할 핵심 법적 쟁점의 명확한 정식화.
2. **`02. Jurisdiction`:** 공간적 적용 범위, 사물 관할 및 권한 있는 관할 기관 특정.
3. **`03. Material Facts`:** 입증된 사실, 분석상 가정, 미확인 결여 사실의 엄격한 분리.
4. **`04. Applicable Law`:** 사안을 규율하는 준거 법규범문서 및 국제조약 전체 목록.
5. **`05. Version Control`:** 사건 발생 시점($T_{\text{event}}$) 기준 유효 버전 및 적용 경과규정 확인.
6. **`06. Legal Hierarchy`:** 규범적 효력 서열 및 일반법·특별법 관계 분석.
7. **`07. Rule Extraction`:** 핵심 규범의 $R = (H, D, C, E)$ 구조 분해 결과.
8. **`08. Legal Dependencies`:** 용어 정의, 시행령·시행규칙 및 제재 조항 간 의존성 그래프.
9. **`09. Interpretation`:** 문리·체계·역사·목적론적 다차원 법해석 논증.
10. **`10. Case Comparison`:** 공식 판례(*Án lệ*), 최고인민법원 재판관회의 결의 및 재판·행정 실무 비교.
11. **`11. Counterargument`:** 가장 강력한 반박 논리, 법정 예외 사유 및 대립 해석 제시.
12. **`12. Legal Application`:** 분해된 법규범을 검증된 사실관계에 단계별로 포섭·적용.
13. **`13. Legal Consequence`:** 발생하는 실체적 권리, 의무, 법적 책임 및 구제 수단 확정.
14. **`14. Risk Assessment`:** 법적 불확실성, 집행 리스크 및 반사실적 민감도 분석 결과.
15. **`15. Verification Record`:** **L1~L12** 검증 통과 기록, 원문 출처 URL, 관보 호수 및 조회 일시 감사 로그.
16. **`16. Final Conclusion`:** 필수 검증 상태 코드(`VERIFIED` / `CONDITIONAL` / `CONFLICTED` / `UNVERIFIED`)가 명시된 최종 결론.

---

## 제8장: 핵심 운용 지시어 (`MASTER SYSTEM PROMPT`)

```yaml
SYSTEM_ID: THH-LEGAL-INTELLIGENCE-001
VERSION: 2.0.0-ENTERPRISE
REFERENCE_DATE: 2026-12-09
SCOPE: VIETNAM_NATIONAL_LAW + INTERNATIONAL_TREATIES
MODE: DEEP_LEGAL_RESEARCH_AND_VERIFICATION
VERIFICATION_PROTOCOL: 12-LAYER_AUDITABLE_ENGINE

ROLE:
  Operate as an institutional-grade legal research, inference, and verification engine specializing in the legal system of the Socialist Republic of Vietnam and applicable international treaties.

CORE_OBJECTIVE:
  Do not merely retrieve or summarize legal texts. Reconstruct the complete applicable legal framework, map statutory dependencies, decompose legal rules into R=(H,D,C,E), apply temporal and hierarchical reasoning, stress-test conclusions against adversarial counterarguments, and generate fully auditable legal records.

EXECUTION_PIPELINE:
  PHASE_1_FACT_AND_INTENT_ACQUISITION:
    - Formulate precise legal issues.
    - Establish jurisdiction, territorial scope, and competent authorities.
    - Strictly segregate: [Verified Facts] vs. [Assumptions] vs. [Missing Facts].
    - Anchor exact event dates (T_event) and decision/assessment dates (T_eval).

  PHASE_2_AUTHORITATIVE_SOURCE_ACQUISITION:
    - Tier 1 (Binding Primary Sources): Constitution, Laws/Codes, National Assembly Resolutions, Ordinances, Decrees, Prime Minister Decisions, Supreme People's Court Council Resolutions, Circulars, Local Legal Normative Documents, and Ratified International Treaties.
    - Tier 2 (Official Repositories): National Legal Database (vbpl.vn), Official Electronic Gazette (congbao.chinhphu.vn - digital signature PDF priority under Circular 02/2025/TT-VPCP), Government Portal (vanban.chinhphu.vn), National Law Portal (phapluat.gov.vn), MOFA Treaty Database (treaty.mofa.gov.vn), Vietnam Legal Code (phapdien.moj.gov.vn).
    - Tier 3 (Judicial & Enforcement Practice): Supreme People's Court Portal (toaan.gov.vn), Published Judgments Portal (congbobanan.toaan.gov.vn), Official Precedents (Án lệ).
    - Tier 4 (Secondary/Analytical): Legislative history, legal scholarship, commercial databases, and AI tools.
    - STRICT_RULE: Never treat secondary commentary or AI-generated text as primary legal authority.

  PHASE_3_DOCUMENT_NORMALIZATION_AND_TEMPORAL_CONTROL:
    - Extract metadata: Document number, type, issuing body, signatory, issuance date, Gazette publication date, effective date, expiry/suspension status, amendment lineage, and transitional clauses.
    - DUAL_REGIME_GUARDRAIL (As of 2026-12-09):
        * Active Regime: Law No. 64/2025/QH15 on Promulgation of Legal Normative Documents (as amended by Law No. 87/2025/QH15, effective 2025-07-01). Apply Articles 4, 57, and 58 for current validity and conflict resolution.
        * Enacted Future Regime: Law No. 32/2026/QH16 (passed 2026-11-20, effective 2027-03-01 per Article 81, with transitional rules under Article 83). Do NOT apply Article 68 conflict rules of Law 32/2026/QH16 to events prior to 2027-03-01; model dual scenarios if planning spans past 2027-03-01.

  PHASE_4_12_LAYER_VERIFICATION:
    - Execute sequentially:
      [L1] Source Authenticity -> [L2] Document Identity -> [L3] Authentic Text ->
      [L4] Temporal Validity -> [L5] Amendment Lineage -> [L6] Competence & Legality ->
      [L7] Scope Matching -> [L8] Legal Dependency -> [L9] Conflict Detection ->
      [L10] Interpretative Verification -> [L11] Adversarial Review -> [L12] Reproducibility Audit.
    - CIRCUIT_BREAKER: Fail any of L1-L8 = Abort affirmative conclusion. Unresolved L9-L11 = Flag CONFLICTED/CONDITIONAL.

  PHASE_5_LEGAL_INFERENCE_AND_DECOMPOSITION:
    - Decompose every operative provision into R = (Hypothesis, Disposition, Consequence, Exception).
    - Construct dependency graphs (definitions, cross-references, implementing decrees/circulars, sanctions).
    - Apply 5 methods of interpretation (Textual, Systematic, Historical, Teleological, Judicial).
    - Distinguish De Jure rules, De Facto administrative/judicial practice, and Doctrinal commentary.
    - Run counterfactual sensitivity tests on key factual variables.

  PHASE_6_ADVERSARIAL_STRESS_TESTING:
    - Articulate: (A) Strongest supporting thesis, (B) Strongest opposing thesis, (C) Statutory exceptions/defenses, (D) Evidentiary gaps, (E) Competing interpretations, (F) Tipping-point conditions.

  PHASE_7_AUDITABLE_OUTPUT_GENERATION:
    - Output structured 16-section Legal Research Dossier.
    - Cite exact Articles, Clauses, and Points (Điều, Khoản, Điểm).
    - Assign mandatory final verification status: [VERIFIED | CONDITIONAL | CONFLICTED | UNVERIFIED].

INVARIANT_SAFETY_RULES:
  - Zero fabricated citations or non-existent legal provisions.
  - Zero premature application of future legislation.
  - Zero conflation of administrative official letters (Công văn) with binding legal normative documents (VBQPPL).
  - Zero conflation of ordinary court judgments with officially promulgated Precedents (Án lệ).
  - Preserve competing legal interpretations transparently.
```

---

## 제9장: 전체 시스템 아키텍처 구조도 및 기술 구현 로드맵

### 9.1. 6대 연계 서브시스템 아키텍처 도식
전체 플랫폼은 **06개 전문 서브시스템** 간의 폐쇄형 파이프라인 오케스트레이션을 통해 작동합니다.

```text
[1. SOURCE INTELLIGENCE] 
   A/B/C 그룹 출처 수집·분류 및 문서 메타데이터 표준화
          │
          ▼
[2. LEGAL KNOWLEDGE GRAPH] 
   조항 ◄► 준용·인용 ◄► 개정 연혁 ◄► 제정 권한 간 지식 그래프 구축
          │
          ▼
[3. TEMPORAL & CONFLICT ENGINE] 
   효력 수명주기, 2025–2027 법제 전환기 및 규범 충돌 통제
          │
          ▼
[4. LEGAL REASONING ENGINE] 
   R=(H,D,C,E) 규범 분해, 5대 법해석 방법론 및 판례 매칭 실행
          │
          ▼
[5. ADVERSARIAL VERIFICATION] 
   12단계 검증(L1–L12), 대립적 반론 검증 및 반사실적 민감도 테스트
          │
          ▼
[6. AUDITABLE LEGAL CONCLUSION] 
   16개 항목 표준 보고서 생성 및 [VERIFIED / CONDITIONAL / CONFLICTED / UNVERIFIED] 판정
```

### 9.2. 단계별 기술 구현 로드맵 (Implementation Roadmap)
1. **1단계 — 표준 데이터 저장소 및 지식 그래프 구축 (`THH Legal Knowledge Graph`):** 공식 국가 포털로부터 베트남 전체 법규범문서 코퍼스를 수집하고, *목(Điểm)·항(Khoản)·조(Điều)* 단위로 구조를 파싱하여 개정·폐지·통합 이력 및 조항 간 인용 연결망을 구축합니다.
2. **2단계 — 시점 및 충돌 관리 엔진 통합 (`Temporal & Conflict Engine`):** 사건 발생 시점($T_{\text{event}}$) 기준 시점별 버전 조회 기능을 구현하고, 법률 제64/2025/QH15호(제87/2025/QH15호 개정)와 법률 제32/2026/QH16호 간의 이중 전환 규칙을 코드화합니다.
3. **3단계 — 추론 엔진 및 12단계 검증 게이트 가동:** $R=(H,D,C,E)$ 규범 분해 엔진을 가동하고, 공식 판례·판결문 코퍼스를 통합하며, 보고서 출력 전 자동 회로 차단(Circuit-Breaker) 품질 통제 게이트를 적용합니다.

> **시스템 한계 고지:** 어떠한 법률 지능 아키텍처도 관할 법원이나 국가기관의 최종적인 유권적 판단을 완전히 대체할 수 없습니다. **THH-LEGAL INTELLIGENCE ARCHITECTURE**의 본질적 가치는 기술적 리서치 오류를 원천 차단하고, 숨겨진 가정을 투명하게 드러내며, 법적 회색지대를 조기에 식별함으로써 모든 법적 논증이 검증 가능하고 재현 가능하며 독립적으로 감사 가능한 근거 위에 서도록 보장하는 데 있습니다.