# 저장소 작업 지침

- `skills/team-lead-resume/` 전체가 재사용 스킬의 배포 단위다. `evaluations/`의 입력·평가 기준·출력을 배포 스킬에 넣지 않는다.
- 개인 이력서, 연락처, 보상정보, 사내 원문·비밀정보를 커밋하지 않는다. 예문은 합성임을 표시한다.
- 채용 공고의 요구, 작성 지침, 편집 판단, 실제 채용 성과를 구분한다. 출처 URL·확인일·열람 범위·상태를 보존한다.
- 자료에 없는 권한·직함·경력·성과를 덧붙이지 않는다. 평가 결과는 실제로 관찰한 범위까지만 적는다.
- 한국어는 `ContextualWisdomLab/korean-writing-skills`의 `korean-editing` 지침에 따라 작성·편집한다. 해당 저장소는 이 작업에서 변경하지 않는다.
- 계산기는 Python 3.10+ 표준 라이브러리만 사용한다. `python3 -m unittest discover -s tests -v`로 전체 테스트를 실행한다.
- 개인 스킬을 저장할 때는 해당 환경의 skill-creator 절차를 따른다. 개인 스킬 체크아웃에서 먼저 작성·검증하고 완성본을 이 저장소에 반영한다.
- 강제 push, 비밀정보 추가, 보호 설정 우회는 하지 않는다. 사용자 요청 범위의 일반 커밋·push는 수행한다.

## GitHub CLI check polling

- Do not run `gh run watch` or `gh pr checks --watch` concurrently across agents, shells, or repositories. If a long-running watcher is necessary, serialize it: only one active watcher for the shared GitHub account.
- Prefer spaced one-shot `gh pr checks` or `gh run view` calls. Coordinate polling ownership, avoid tight retry loops, and never report an in-progress check as passed.
- Concurrent watcher traffic can trigger GitHub HTTP 403/secondary rate limits. Stop duplicate watchers, respect `Retry-After` or rate-limit reset and back off before retrying; distinguish rate limiting from authorization failure. Do not log out, rotate credentials, or re-authenticate merely because a poll returned 403.
