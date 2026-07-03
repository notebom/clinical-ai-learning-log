# Clinical Information for AI

의료 AI 제품과 데이터 연동을 이해하기 위한 의료정보 표준 학습 트랙입니다. HL7 v2와 FHIR의 교환 방식부터 임상 용어·검사·약제·영상·수가 코드 체계를 하나의 문서로 정리합니다.

![Clinical standards map](../../assets/clinical-infor-for-ai/clinical-standards-map.png)

## Contents

1. [Clinical Information Standards for AI](./clinical-info-for-ai.md)
   - HL7 v2와 HL7 FHIR
   - REST·SOAP·GraphQL·gRPC
   - ICD-10/11, SNOMED CT, LOINC, RxNorm
   - DICOM, CPT와 국내 EDI 코드
   - SaMD 데이터 입력·출력과 표준의 연결

## Suggested Learning Order

`FHIR → LOINC → ICD-10 → DICOM`

바이탈·검사 기반 Early Warning 제품을 이해한다면 FHIR Resource와 LOINC mapping부터 살펴보는 것이 실무 연결에 유용합니다.

> 실제 구현과 규제·급여 판단에는 각 표준기관 및 국내 관계기관의 최신 공식 문서를 확인해야 합니다.

[전체 프로젝트로 돌아가기](../../README.md)
