# 분석: CLEAR와 AP/PA 비교 (이슈 #2)

논문: Han et al., *CLEAR*, Nature Biomedical Engineering 2026 — https://doi.org/10.1038/s41551-026-01741-4
계획: `analysis/2/plan.md`. 모든 수치는 `llm.hospital` 대상 코호트 수준 집계이며 가설 생성용이다.

## 논문이 보고한 것
- 87만 쌍·239,391명으로 학습한 개념 기반 기반모델; 외부 4개 데이터셋에서 분류 성능, 제로샷 감사, 교란요인 식별을 보고 (https://doi.org/10.1038/s41551-026-01741-4, 초록 기준).

## 우리 데이터가 보여주는 것
전체 272건 / 153명, 전부 `is_synthetic`.

| 구분 | AP | PA |
|---|---|---|
| 검사 / 환자 | 88 / 56 | 184 / 130 |
| 응급 / 입원 / 외래 / 원격 | 12 / 24 / 27 / 25 | 40 / 50 / 57 / 37 |
| 급성(응급+입원) | 36 (41%) | 90 (49%) |
| 이상 소견 | 45 (51%) | 82 (45%) |
| 급성 중 이상 / 비급성 중 이상 | 21/36 · 24/52 | 42/90 · 40/94 |
| 이상 검사당 평균 라벨 수 | 1.73 | 1.43 |
| 평균 연령 | 47.9 | 53.3 |

기관별 AP/PA (INST01–05): 17/45, 20/36, 13/41, 21/27, 17/35 — AP 비율은 INST04가 가장 높다(44%). 장비 DEV01–09 모두 AP와 PA를 둘 다 가진다. 33명은 AP·PA를 모두 가진다.

라벨 양성 수 AP/PA: Infiltration 20/25, Atelectasis 16/16, Effusion 17/16, Nodule 2/10, Pneumothorax 3/9, Cardiomegaly 2/8, Fibrosis 1/12, Edema 3/3, Consolidation 4/3, Emphysema 4/5.

그림: `figure.svg` (방문 유형 누적 막대, 위 표의 수치).

## 추론 (우리 해석)
- AP가 더 급성/중증인 환자군이라는 근거는 없다. 오히려 급성 비율은 PA가 높다. 다만 방문 유형은 약한 대리 지표이다.
- AP는 이상 검사당 라벨 수가 더 많아 복합 소견 구성이 다르다.
- 성능 차이가 나타난다면 기법·라벨 구성이 먼저 의심되나, 여기서 확인된 것은 아니다.

## Delegated to CXR Lens
| 계획 항목 | 담당 run |
|---|---|
| 3. 체위별 AUROC·민감도·95% 부트스트랩 CI | `ap`, `pa` (두 run의 metrics) |
| 4. 급성/비급성 층화 비교 | `ap`, `pa` 하위군 지표 (층별 N은 위 표) |
| 5. 오류에 대한 체위·기관·방문유형 효과 | `ap`, `pa` 오류 결과를 병합 후 확인 (회귀는 이 PR에서 미수행) |
| 6. Grad-CAM 위음성 검토 | `ap`, `pa` 뷰어 링크 |

## 쿼리
모두 `llm.hospital` 대상:
- 규모: `select count(*), count(distinct patient_key), sum(case when is_synthetic then 1 else 0 end) from llm.hospital`
- 체위×방문유형: `select view_position, visit_type, count(*) n, sum(case when findings_label<>'No Finding' then 1 else 0 end) ab from llm.hospital group by 1,2`
- 급성 층: 위와 같되 `case when visit_type in ('emergency','inpatient') then 'acute' else 'nonacute' end`
- 기관/장비: `select view_position, institution_code, count(*) ... group by 1,2` (device_id 동일)
- 라벨 수: `case when findings_label='No Finding' then 0 else length(findings_label)-length(replace(findings_label,'|',''))+1 end` 로 체위별 분포
- 라벨별: `sum(case when findings_label like '%Label%' then 1 else 0 end)` 체위별
- 평균 연령: `select view_position, round(avg(age),1) from llm.hospital group by 1`
- AP·PA 모두 보유 환자: `select count(*) from (select patient_key from llm.hospital group by 1 having count(distinct view_position)>1)`

## Limitations
- 합성 표시 데이터, 소규모; CLEAR 가중치 없음, 논문 방법 재현 불가.
- 중증도 점수 없음; 방문 유형은 대리 지표.
- AP 소견별 양성이 매우 적어 서술 수준.
- 동일 환자 반복 검사는 독립이 아니다.
- 오류 회귀(계획 5)와 성능 지표는 이 PR에서 계산하지 않았다.
