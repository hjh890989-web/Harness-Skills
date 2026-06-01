# 하드 의존성에만 `/setup-matt-pocock-skills` 포인터를 명시적으로 포함

엔지니어링 스킬들은 `/setup-matt-pocock-skills`가 시드(seed)해 주는 저장소별(per-repo) 설정 — 이슈 트래커, 트리아지 라벨 어휘, 도메인 문서 레이아웃 — 에 의존합니다. 일부 스킬은 이 설정 없이는 의미 있게 동작할 수 없습니다 — 특정 이슈 트래커에 발행하거나 특정 라벨 문자열을 적용해야만 하기 때문입니다. 다른 스킬들은 출력을 더 정교하게 다듬는 용도(어휘, ADR 인지)로만 활용하며, 설정이 없어도 우아하게 성능 저하(graceful degradation)됩니다.

이를 **하드 의존성(hard-dependency)** 스킬과 **소프트 의존성(soft-dependency)** 스킬로 나눕니다:

- **하드 의존성** (`to-issues`, `to-prd`, `triage`) — 명시적인 한 줄 문구를 포함합니다: _"… 가 제공되어 있어야 합니다 — 없다면 `/setup-matt-pocock-skills`를 실행하세요."_ 매핑이 없으면 출력은 단지 모호한 정도가 아니라 **틀린(wrong)** 결과가 됩니다.
- **소프트 의존성** (`diagnose`, `tdd`, `improve-codebase-architecture`, `zoom-out`) — "프로젝트의 도메인 용어집(domain glossary)"이나 "지금 손대고 있는 영역의 ADR" 같은 표현으로 산문(prose) 형태로만 모호하게 참조합니다. 해당 문서들이 없더라도 스킬은 여전히 동작하며, 단지 출력이 덜 날카로워질 뿐입니다.

이 구분 덕분에 소프트 의존성 스킬은 토큰 사용을 가볍게 유지할 수 있고, 셋업 포인터를 부담을 지지 않는(load-bearing이 아닌) 자리에까지 의식 없이 복사·붙여넣기(cargo-culting)하는 일을 피할 수 있습니다.
