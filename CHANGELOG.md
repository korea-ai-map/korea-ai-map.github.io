# 변경 이력 (Changelog)

이 파일은 **스키마·정책·구조**의 변경을 기록합니다.
개별 데이터 항목의 변경 이력은 Git 커밋 히스토리로 보존됩니다.

형식은 [Keep a Changelog](https://keepachangelog.com/), 버전은 데이터 스냅샷 기준 `YYYY.MM`을 사용합니다.

## [2026.12]

### Added
- **12월 13일 모델 보강 4건**: Kanana-2-o-1.3b, KETI CorpusClassifier v2, LTA, Planopolis를 실제 가중치 공개 근거로 추가. 자체 옴니모달 학습·증류·분류 구조·잠재 행동·의미 조건 학습 기여를 기록하고 외산 기반 모델 및 코드·가중치별 이용 조건을 구분.
- **AI 제품 3건·조직 6곳**: 티로, 메이플스토리 월드 휙, 삼성 인텔리전트 아이웨어를 추가. 최초 출시와 구독 유통 확대, 제작 제한 베타, 외산 Gemini 사용을 구분하고 더플레이토·넥슨코리아·삼성전자·네이버 커넥트재단·룸821·서울대 LAAL을 연결.
- **데이터셋 8건·벤치마크 4건**: KoASRBench, 네이버 로봇 대회 보상 설계·Isaac Sim 튜터, 법률 PII 보조 자료, CarryKV, KoPSI, Instruct2Alert, ReSwap을 보강. 파일·시나리오·평가 행 수와 중복 부분집합, 원영상 미배포, 혼합 라이선스 및 재현 가능한 범위를 구분.
- **공개 구현 15건·연구 논문 46건**: Visual Caption Distill과 B-MEM·CarryKV·Instruct2Alert·KoPSI·LTA·Planopolis·RayWrist·REFILL·ReMemSplat·ReSwap·보상 모델 정확성 보강·SMDC·TileKV·WOLF의 코드를 추가. 최근 논문의 국내 연구 소속과 2027년 학회 승인·2026년 사전공개를 구분하고 실제 배포된 자산에 연결.
- **12월 8일 모델 보강 13건**: Solar Mini 4.5 정식판, Kanana-2 오디오 인코더 2종, LEAN 2종, ETRI SafeQwen·Trinity Vero600K 각 2종, Causilo 1.5·DPC·PokéWorld·ManyUp을 추가. 외부 기반 모델·코덱·특징 추출기와 국내 연구진의 학습 기여를 구분하고, 같은 계열의 추론 설정·배포 형식은 중복 집계하지 않음.
- **기업·여행 AI 제품 4건**: 한컴 Agentic OS 베타, Datumo Eval, 카카오 AI 에이전트 마켓플레이스, NOL AI노리를 실제 서비스 개시 근거로 추가. 한컴·놀유니버스·Nums AI·서울대 VGI Lab·서강대 NLP·ISDS Lab 등 조직 5곳을 연결.
- **데이터셋 12건·벤치마크 12건**: 한국어 최신성·지식 적용·안전성·금융 평가, 한국 문화 VQA, CUASense·GPL, CERA-Bench, BlenderObj, SitCom, PokéWorld 기록 및 HuGEM 실물 평가를 보강. 비공개 정답과 공개 파일, 접근 승인, 원천·재배포본, 학습용·평가용 자료 및 부분집합의 중복을 구분.
- **공개 구현 17건**: Ko-FreshQA·Ko-RealtimeQA 평가 도구, KoTag Guard, LEAN·GPL·HuGEM·Causilo·FlashSDA·DPC·PokéWorld·ManyUp·CERA·DemoShift·FinRED·NaviDrive·ProbFormer·SpikeBill을 추가. 코드와 가중치·원천 데이터의 이용 조건, 미배포 기능과 라이선스 미명시를 기록.
- **연구 논문 56건 보강**: 최근 arXiv 공개 연구 54편과 기존 자산에 연결되는 FinRED(2026년 6월)·HoliSafe(2025년) 누락분 2편을 추가. 국내 주도·공동연구 소속과 학회 표기 근거를 확인하고, 공개 예정 코드·가중치는 별도 자산으로 등재하지 않음.
- **데이터 확충**: 조직 183 · 모델 255 · 제품 100 · 오픈소스 129 · 데이터셋 171 · 벤치마크 61 · 논문 505 (합계 1404). 12월 13일 갱신은 신규 86건·기존 6건 수정. 12월 8일 갱신은 신규 119건·기존 20건 수정으로 당시 합계 1318건.

### Changed
- DexEngine 데이터의 v0.5 재생성·공개 시연 331,530건·577.7시간을 반영하고 전체 생성량 및 폐기 표식 자료와 구분. 공개 구현은 현재 v0.6 코드·Apache-2.0 및 제3자 조건으로 갱신하며 데이터 버전과 별도로 기록.
- 카카오·KETI·KAIST AI대학원·고려대 NLP & AI 연구실의 신규 모델·구현 연결과 검증일을 갱신.
- Solar Mini 4.5 Preview를 정식판 자동 연결 근거로 `deprecated` 처리. Solar Mini 4는 고정 버전의 12월 30일 종료 전까지 활성 상태를 유지하며 별칭의 연결 변경을 기록.
- 한국어 PII 탐지 모델의 v2를 기존 계열에서 갱신하고 법률 오탐 억제용 재학습·평가 범위를 명시. Upstage Document Parse의 머리말·꼬리말 제외 옵션과 Solar API의 정식 모델·가격 공개 상태를 갱신.
- KMME r8의 참조 답·검수 구성을 반영하고 KoEVD-Compact의 솔트룩스 재배포를 기존 항목에 연결. Datumo·셀렉트스타 명칭 설명, KLEAR·Trinity 논문 및 관련 조직의 자산 연결을 갱신.
- README와 PLAN의 집계 기준일·수록 규모를 실제 YAML 파일 수에 맞추고 11월 스냅샷 집계는 보존.

### Not included
- 12월 13일 확인에서 단순 외산 LoRA·양자화·서빙 변형, 독자 개발 근거가 부족한 후보 및 출시 예정 제품은 제외. ReMemSplat은 가중치가 공개 예정이므로 코드·논문만 수록하고 RoboEscape·Point or Abstain은 실제 평가 자료 배포를 확인하지 못해 논문만 수록. KoPSI는 같은 자료의 중복 벤치마크 항목을 만들지 않음.
- 외산 기반의 단순 미세조정·양자화·변환본, 국내 개발 주체가 불명확한 K-CUA, 독자 학습 근거가 부족한 KoTag Guard 모델은 보류. KoTag Guard의 공개 구현은 별도 수록.
- 출시 예정 제품과 배포 예정 연구 가중치는 제외. HuGEM 원천 학습 시연은 허브 인증 없이 실제 파일을 확인하지 못해 데이터셋 추가를 보류하고 공개 평가 절차·결과·코드만 수록.

## [2026.11]

### Added
- **11월 29일 모델 보강 5건**: Raon-1 mini 정식판, Solar Decide Flash의 공식 출시 근거가 확인된 누락분, Thaki-LangMix 한국어·영어 문자 태거, ThakiOCR 한영일 확장판과 JECT 흉부 CT 모델 계열을 추가. 독자 학습과 외부 텍스트 인코더를 구분하고 해상도·정렬 변형을 중복 모델로 세지 않음.
- **임상·다중 이미지·ESG 평가 자산**: ASCENT·ASTERISM·ESGU-Bench 벤치마크 3건과 데이터셋 7건을 추가. ASTERISM 평가·학습 분리, ESG-Instruct·ESGU-Bench의 영어 자료, DexEngine의 실제 배포 범위·접근 조건, FINTOS 공시 지식그래프의 증분·이용 조건을 기록.
- **로컬 AI·인프라 운영 제품**: 래블업 AI:GO 2.0과 티사이언티픽 HawkEye 제품 2건을 추가. 티사이언티픽과 서울시립대 Machine Intelligence Lab 조직을 연결.
- **공개 연구 구현 10건**: ASCENT·ASTERISM·ESGU-Bench·DexEngine·JECT·Any-Rate·RRQ·MoOP·DelayOPSD·OmniServe를 추가. 코드와 원천 데이터·모델 가중치의 서로 다른 이용 조건 및 실제 배포 범위를 구분.
- **국내 연구 논문 33건 보강**: 이번 주 arXiv 등록 32편과 기존 HyperCLOVA X 8B Omni 모델의 기술보고서 누락분을 추가. 국내 주도 기관을 확인하고 일반 대학 소속을 특정 대학원·연구실에 임의 연결하지 않음. 코드·데이터가 공개 예정인 연구는 논문만 수록.
- **11월 23일 모델 보강 11건**: Solar Mini 4.5 Preview, K-EXAONE 2.5, KORMo-Web 3종, RLDX 1.1 사전학습 모델 2종, ThakiOCR G2M R3, KoTag, Yejin 8B v3 Base, Trinity OmniScience를 추가. 독자 학습과 외산 기반 후속학습을 구분하고 공개 전환일이 불명확하면 출시일을 생략. API·가중치별 이용 조건과 미리보기 종료 예정일을 기록.
- **한국어 웹·로봇 평가 자산**: Ko-Screenspot·Ko-MultimodalMind2Web·Ko-Online-Mind2Web·EVIDENT 및 DexBench·Proactive Defense 벤치마크 6건과 데이터셋 7건을 추가. 공유 원천 시연, 뷰어 예시와 전체 배포 규모, 학습 시연과 평가 시작 조건, 자산별 이용 조건을 구분.
- **제품·개발 도구 보강**: AITEM·이지아이·베이즈·Upstage Information Extract·Document Classify 제품 5건을 추가. KORMo-Web Extension·DexBench·EVIDENT·CADET·MoMoVL·V-JEPA-LM·Proactive Defense·OpenDocKit의 공개 코드 8건을 연결하고 미명시 라이선스와 외부 구성요소를 표시.
- **국내 연구 논문 23건 보강**: 최근 arXiv 등록 21편과 10월 발표된 서로 다른 Trinity 연구 2편을 추가. EVIDENT·CADET·Proactive Defense를 배포된 자산과 연결하고, 2027년 학회 게재 승인과 2026년 사전공개를 구분. PAIR 등 코드·데이터가 공개 예정인 연구는 논문만 수록.
- **개발 조직 6곳**: KAIST MLP Lab·예진·gogamza·에이아이스페라·더화이트커뮤니케이션·마인드로직을 추가.
- **11월 12일 모델 보강 6건**: Raon-1 nano, KURE-Sparse-nano-inference-free, LG AI연구원의 CADET·PCBWorld 배선 정책, Zoro-1, ThakiOCR-KOEN-V1-Dense를 추가. 원 모델·공동 학습 기여와 실제 가중치 제공을 확인하고, 최초 공개일이 불명확한 모델은 날짜를 추정하지 않음. LG 가중치의 비상업 조건과 Zoro의 승인형 배포·데모 오류 상태를 명시.
- **11월 제품·개발 도구**: 포스트에이아이의 SONA AI와 코벳의 엑스칼리버 2.0을 개발·운영 조직과 연결. ETRI TANGO2와 음성 보호 연구 MUTE의 공개 구현을 추가하고 코드·구성요소별 이용 조건을 구분.
- **한국어 학습 데이터**: ENERZAi의 UltraData 에이전트 한국어 번역·정제 데이터와 pathcosmos의 사전학습 코퍼스를 추가. 외부 원천 계보, 접근 승인, 알려진 번역 오류, 원천별 라이선스·귀속 확인 범위를 기록하고 에너자이 조직을 연결.
- **국내 연구 논문 12건 보강**: KLEAR·HolidayFactory·TimeTraveler·SRA·MuCa-ViT·Channels4World·MUTE·시선 기반 보상 모델·CASCADE·FastWild-GS·ReVMap의 최근 논문 11편과 7월 최초 제출된 PCBWorld 논문 누락분을 추가. 배포를 확인하지 못한 코드·데이터는 별도 자산으로 등재하지 않음.
- **11월 6일 모델 보강 7건**: 당일 공개된 Kanana-2-v-decide-3b-2611과 10월 30일 출시한 Mi:dm K 3.0 Pro를 추가. LearningUnit 2.0과 KURE Sparse·Reranker 각 2종의 누락분은 실제 가중치 공개일 기준으로 보완하고, 기반 모델과 의료 후속학습·검색 증류 등 국내 연구진의 학습 기여를 명시.
- **기업용 AI 제품**: 10월 29일 개통한 KT 토큰팩토리와 SK AX의 G-Fit Studio를 추가. SK AX 조직을 연결하고, 국내·외부 모델 제공 방식 및 미공개 기반 모델을 구분.
- **평가·데이터 자산**: K-Prism·KMME·KoEVD-Vision100 벤치마크, KoMMERCE·AI Hub 금융거래 합성데이터·ICIR-MCQ 데이터셋을 추가. 발표일과 최초 공개일, 부분집합 중복, 합성 이미지·사람 검수 범위 및 이용 조건을 구분.
- **공개 코드 4건**: K-Prism 평가 도구, local-jev-bench, InstantHand, Axis-LoRA를 추가. 코드·데이터·모델별 라이선스와 미명시 라이선스를 구분하고 외산 평가 대상 모델을 국내 모델로 등재하지 않음.
- **국내 연구 논문 12건**: TOPSD·Axis-LoRA·InstantHand·DreamX·Image Retrieval Heads·LeNO·Distilled Students·TRACK·Asynchronous Flow Map Language Models·PEEL·KEEPER·SciGraphSelect를 원문 소속과 제출일 기준으로 추가. 실제 공개된 데이터·코드만 별도 자산으로 연결.
- **데이터 확충**: 조직 172 · 모델 238 · 제품 93 · 오픈소스 97 · 데이터셋 151 · 벤치마크 45 · 논문 403 (합계 1199).

### Changed
- Raon-1 mini preview를 공식 후속 정식판 근거로 `deprecated` 처리. Solar Mini 4.5의 정식 출시 예정일이 12월 3일로 바뀌어 preview 활성 상태를 유지하고, Solar Decide 계열의 베타 약관 적용 예고를 기록.
- KoTag의 맞춤법 검출·수정 학습, HyperCLOVA X Omni의 논문·공개 서버, CLOVA Studio 정부용 이미지 생성·MCP 연동과 현재 서비스 상태를 갱신. NOLLI v2 제목·학회 정보를 반영하고 관련 조직의 자산 연결을 갱신.
- Solar Mini·Solar Pro 2·Solar Pro 3의 10월 30일 API 지원 종료를 공식 변경 이력에 따라 `deprecated`로 반영. CADET의 독립 코드·논문, EXAONE Tabular API 및 RLDX-1의 공개 가중치·라이선스를 갱신.
- KORMo-10B·UltraFineWeb 및 관련 논문을 실제 개발 연구실과 연결하고, 기존 논문의 잘못된 소속 표기를 정정. 리얼월드의 미국 본사·한국 사무소 표기와 조직별 자산 연결을 갱신.
- PCBWorld의 현재 공개 코드 라이선스를 BSD-3-Clause로 갱신하고, 별도 엔진의 GPLv3 및 모델 가중치의 비상업 조건과 구분. PCBWorld 논문·정책 모델·공개 구현을 연결.
- KRAFTON AI·고려대 NLP & AI Lab·LG AI연구원·트릴리온랩스·타키클라우드·ETRI의 자산 연결과 검증일을 갱신.
- K-MIND Dyadic에 KETI 공식 발표를 보강하고, KoEVD 발화 수 설명을 정정. KoEVD-Compact의 주 과업 400건·선택적 도구 진단 200건은 원본과 겹치는 파생 평가로 기존 항목에 반영.
- 카카오·KETI·고려대 NLP & AI Lab·루닛·KT의 신규 자산 연결과 검증일을 갱신.
- README와 PLAN의 집계 기준일·수록 규모를 실제 YAML 파일 수에 맞춤.

## [2026.10]

### Added
- **10월 30일 모델 보강 7건**: KRAFTON Raon-1 mini preview, Kanana-2 비전 인코더 Medium·Tiny, 10월 29일 공개된 Kanana-2 임베딩 1.3B·3B를 추가. 한국어 청취 평점으로 Whisper 인코더를 학습한 KOMOS도 계보·학습 기여를 명시해 논문·추론 도구와 연결. 9월 22일 베타 공개된 업스테이지 Solar Decide의 누락분도 공식 API 문서 기준으로 보완.
- **한국어 평가·데이터 자산**: 서울대 KBS 9,396문항 벤치마크와 평가 코드를 추가. CUBIG의 개인정보 치환 벤치마크와 AIB DecisionBench-KJ를 개발 조직과 연결하고, 단일 모델 실험·결과 공개 범위 등 평가의 한계를 명시. 최근 arXiv 등록으로 확인한 ESG-Kor 데이터와 논문은 원 발표연도인 2024년으로 보완.
- **국내 연구 논문 18건**: KBS·KOMOS·ESG-Kor·Gugak-VocalSet 및 Skim·ReForest·XTrack·V-LUMEN·GPA-VGGT·LOWN·MoGAP·ReCoPII·ClusterSplat·Partial Neural Collapse·장시간 음성 대화·FATE-5·OmniShowcase·QCP를 추가. 미배포 데이터·코드는 별도 자산으로 등재하지 않고 실제 공개 범위를 구분.
- **10월 20일 모델 보강**: 고려대 NLP & AI Lab의 KURE-v3를 NVIDIA Nemotron 기반의 증류·Matryoshka 후속학습 모델로 명시해 추가. 9월 3일 공개됐으나 누락된 EXAONE Forecast for Finance 1.0과 기술보고서도 연결.
- **AI 고객 상담·업무 도구**: 10월 16일 정식 출시한 채널웍스 AI 에디션과 개발사 채널코퍼레이션을 추가.
- **한국어 멀티모달 대화**: 10월 7일 AI Hub에 공개된 K-MIND Dyadic 데이터셋과 LREC 2026 논문을 추가하고, 배포판과 논문 간 화자·클립 수 차이를 구분해 기록.
- **최신 국내 연구 7건**: KoLing, Thunder-DeID+, Behavioral Couplings, ConSDL, OliO, GLOBE, First-Token Cueing을 논문 원문과 국내 소속 근거로 추가.
- **10월 14일 모델 갱신**: 업스테이지 Solar Mini 4와 LG AI연구원의 EXAONE Forecast for Demand 1.0을 공식 출시 문서·모델 카드·기술보고서 기준으로 추가.
- **AI 제품**: Upstage Studio, 네이버 플레이스 에이전트와 웨일 AI Chat을 추가하고 네이버 본사를 네이버클라우드와 구분해 연결.
- **한국어 평가·문서 도구**: HanIFEval 429문항 벤치마크·데이터셋과 kordoc 문서 처리 CLI·MCP 서버를 추가. HanIFEval의 원본 계보와 사람 검수 부재를 명시.
- **국내 연구**: EXAONE Demand, WASD, BoNG, LENS, Self-Index 논문 5건과 WASD·BoNG 공식 구현을 추가. KAIST 산업및시스템공학과 AAILab을 별도 조직으로 연결.
- **데이터 확충**: 조직 160 · 모델 209 · 제품 82 · 오픈소스 73 · 데이터셋 132 · 벤치마크 33 · 논문 323 (합계 1012).

### Changed
- AI Hub 일상대화 한국어 멀티세션·초거대 언어모델 신뢰성 데이터의 10월 20일 배포판 1.2 검증용 라벨 수정 이력을 반영하고, 카카오·KRAFTON AI·upskyy·업스테이지의 신규 모델 역참조와 검증일을 갱신.
- 카나나 독립 앱·PC 베타의 10월 15일 서비스 종료를 공식 공지로 확인해 보관 상태로 전환. 별도로 운영되는 카나나 인 카카오톡 및 카나나 모델군과 구분.
- EXAONE Forecast의 일반·금융·수요 예측 모델별 가중치 공개 상태를 공식 저장소로 확인하고, LG AI연구원·고려대 NLP & AI Lab의 모델 역참조를 갱신.
- 업스테이지·LG AI연구원의 모델·제품 역참조를 갱신하고 업스테이지 소재지를 현재 공식 회사 정보의 서울로 정정.
- README와 PLAN의 집계 기준일·수록 규모를 실제 YAML 파일 수에 맞춤.

## [2026.08]

### Added
- **Kanana-2 SLM 공개 모델**: 3B·1.3B의 Base/Instruct 모델 4종을 공식 기술 블로그와 Hugging Face 모델 카드 기준으로 추가.
- **BC Card 금융 AI 자산**: 금융 LLM 800문항 벤치마크·회귀 테스트 골든셋·한영 금융 개인정보 탐지 데이터셋을 추가.
- **최신 국내 기반모델**: Solar Pro 4, A.X K2·ALM·VE, A.X K2 Raon-Speech, K-EXAONE 2.0, Motif-3 Beta·Vision Encoder·Audio를 공식 문서와 모델 카드 기준으로 추가.
- **신규 기술보고서**: A.X K2, A.X K2 ALM, K-EXAONE 2.0 기술보고서를 모델·개발 조직과 연결.
- **Motif 3 정식 공개**: 정식 포스트트레이닝 모델과 Base 체크포인트, 기술보고서를 추가하고 Beta를 보관 상태로 전환.
- **NOLLI 평가 자산**: 영어-한국어 추론 격차를 진단하는 벤치마크·데이터셋·평가 코드·논문을 연결해 추가.
- **NAVER AI Lab OPD²**: 다국어 수학 추론 델타 증류 논문과 Apache-2.0 공식 구현을 추가.
- **체화형 AI 안전 평가**: AIM Intelligence·서울대의 EgoSafetyBench 벤치마크·영상 데이터·평가 코드·논문을 연결해 추가.
- **신규 국내 연구**: KAIST DISLab의 스트리밍 대화 요약 메모리 ReMEMBER 논문을 추가하고 Motif 3 기술보고서의 arXiv 정식 공개를 반영.
- **산업 특화·음성 모델**: EXAONE Tabular·Forecast, Solar Embedding 2, Raon-OpenTTS-1B과 학습 데이터 풀을 공식 문서 기준으로 추가.
- **한국어 특화 후속학습**: 비씨카드 MoAI-Privacy-Filter와 유니바 Qwen3-ASR 한국어 Beta를 학습 기여·공개 가중치 근거와 함께 추가.
- **신규 도구·제품**: Nari Qwen3-TTS 실시간 추론 도구와 코난테크놀로지 Agent-X 엔터프라이즈 플랫폼을 추가.
- **최신 국내 연구**: MoE 학습률 전이 연구, PolicyGuide, SafeBranch, ReWEIGH, LT-Mem, GraniKV, TRACER 논문 7건을 국내 기관 소속과 arXiv 원문 기준으로 추가.
- **한국어 평가 자산**: 래블업의 RouterBench·τ²-bench 한국어 번역판과 써로마인드의 한국어 RAG QA를 데이터셋·벤치마크로 연결하고 두 개발사를 추가.
- **시각 문서 검색 자산**: KoViDoRe 벤치마크와 Ko-VDR Train Public 학습 데이터를 논문과 함께 연결.
- **오픈소스 갱신**: AutoRAG 2.3의 피드백 학습·클라우드 연결·중복 관리 기능을 반영하고 메타데이터를 TypeScript·MIT 기준으로 정정. ReCurveflow와 LG AI연구원의 GBDT 유도 조각별 선형 임베딩 공식 구현을 추가.
- **신규 국내 연구**: 개인화 프라이버시, 사회공학 공격 탐지, 화학 전이상태 예측, 시각 문서 검색, LLM 추천, 단백질 결합체 선별, 영상 이상 탐지, 얼굴인식 보안, 다중시점 깊이, GNN 불확실성 논문 10건을 국내 기관 소속과 원문 기준으로 추가.
- **Q-CARE 평가 자산**: KAIST DISLab의 쿼리 비의존·참조 없는 RAG 평가 논문, MIT 코드, 800개 질의 데이터와 벤치마크를 연결.
- **8월 25일 국내 연구**: 자기개선 에이전트, 영상 토큰화, 로봇 컨텍스트, 의료 VLM, 시계열 이상 탐지, 프레젠테이션 에이전트, 거래 보안, 데이터 생성, 검색 에이전트, fMRI 동역학 등 논문 13건을 추가.
- **데이터 확충**: 조직 155 · 모델 198 · 제품 78 · 오픈소스 68 · 데이터셋 129 · 벤치마크 29 · 논문 291 (합계 948).

## [2026.07]

### Added
- **`papers` 컬렉션 신설** (7번째 컬렉션): 한국 기관 주도 논문. `title`, `authors_org`, `venue`, `year`, `arxiv_id`, `related_ids`(조직/모델 참조) 등. arXiv 실존 검증 기반.
- **models 스키마 확장**: `base_model`(파생 관계), `benchmark_results[]`(`{benchmark, score, metric?, source?}`).
- **웹 기능**: 홈 통합검색, 다차원 필터·정렬, 4개 항목 비교, 검증 상태 배지 툴팁, 최근 업데이트 일시 표기.
- **조직 페이지**: 상세에 개발 모델·제품·오픈소스·관련 논문 섹션. 목록에 모델/오픈소스/논문 보유 필터 + 연결 개수 칩.
- **SEO**: 사이트맵, JSON-LD, OG/Twitter, canonical, robots.txt, llms.txt.
- **데이터 확충**: 조직 140 · 모델 130 · 제품 71 · 오픈소스 50 · 데이터셋 114 · 벤치마크 19 · 논문 236 (합계 760).
- **AI Hub 세분화**: 한국어 카탈로그의 공식 상세 항목 68건을 `dataSetSn`별 데이터셋으로 추가하고, KsponSpeech를 상세 페이지와 연결.
- **신규 생태계 항목**: K-EXAONE·Solar Pro 3·Solar Open 2·KRAFTON Raon 모델군, KoBALT·KRETA·KVoiceBench 계열, Nota AI·Liner와 제품·논문을 공식 출처로 추가.
- **2026년 공개 자산 보강**: K-BrowseComp·KoALa-Bench와 데이터·평가 코드·논문, TeamSparta AX의 K-AX Spartan OSS 27B, BC Card의 MoAI 임베딩 모델·금융 검색 데이터를 공식 출처로 추가.

### Changed
- `models.organization_id`를 필수로 강제 (org 없는 모델은 개발사 조직을 먼저 등재).
- 출처 유형을 enum으로 제한하고, 조직의 모델·제품 역참조를 자식 `organization_id` 기준으로 동기화.
- 링크 점검을 URL 단위로 중복 제거하고 병렬화해 전체 검증 시간을 단축.
- 생태계 지도·타임라인 페이지 제거 (실효성 낮음).

### Fixed
- Astro glob 로더의 id 점(`.`) 제거로 인한 파일명/URL/참조 불일치 → 모델 id에서 점 제거로 통일.
- 내부 `id`보다 파일명을 정규 ID로 사용하고, AI Hub `dataSetSn` 중복과 조직 역참조 불일치를 자동 검출.
- 빈 모델 라이선스명과 잘못 분류된 출처 유형·신뢰도 표기를 교정.
- 이전·합병·경로 변경으로 끊긴 N.THING·SAPEON·Vrew·Bllossom·KcBERT 링크를 현재 공식 출처로 교체.
- 필터가 카드를 숨기지 못하던 문제 → 전역 `[hidden]{display:none!important}`.
- 전역 ID 충돌 해소 규칙(컬렉션 간 유일성) 적용: `ko-reranker-bge`, `klue-project`.

## [Phase 0]

### Added
- Phase 0 리포 뼈대: 디렉터리 구조, zod 스키마 6종, 검증/빌드 스크립트, Issue Form, 자동화 워크플로우
- 문서: README, METHODOLOGY, CONTRIBUTING, GOVERNANCE, DATA_LICENSE, CODE_OF_CONDUCT
- 샘플 데이터: 조직 1건, 모델 1건
