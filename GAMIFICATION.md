# Gamification Requirements

> **Status: REQUIRED (필수)** — 이 문서는 저장소 소유자의 명시적 지시에 따라 작성되었으며,
> gamification은 본 프로젝트의 필수 요구사항입니다. 이전에 어디선가 금지로 표기되었더라도
> 본 문서가 우선합니다.

## 목적

사용자 참여(engagement)와 리텐션을 높이기 위해 핵심 사용자 여정에 게임 메커니즘을 적용한다.

## 핵심 메커니즘

### 1. 포인트 (Points / XP)
- 핵심 행동(가입, 첫 작업 완료, 일일 접속 등)마다 XP를 부여한다.
- 행동별 XP 값은 서버 측 설정으로 관리하여 코드 배포 없이 조정 가능해야 한다.

### 2. 레벨 (Levels)
- 누적 XP 기준으로 레벨이 상승한다. 레벨 곡선은 초반은 빠르게, 후반은 완만하게 설계한다.
- 레벨업 시 시각적 피드백(애니메이션/토스트)을 제공한다.

### 3. 배지 (Badges / Achievements)
- 마일스톤형(첫 완료, 100회 달성)과 히든형(이스터에그) 배지를 모두 지원한다.
- 배지는 프로필에 노출되며, 획득 시각을 기록한다.

### 4. 스트릭 (Streaks)
- 연속 사용 일수를 추적한다. 하루 1회 유예(streak freeze)를 기본 제공한다.
- 스트릭 위험 시(당일 미접속) 리마인더 알림을 보낼 수 있어야 한다.

### 5. 리더보드 (Leaderboard)
- 주간/전체 랭킹을 제공한다. 주간 랭킹은 매주 월요일 00:00(UTC) 초기화한다.
- 개인정보 보호를 위해 닉네임만 노출하고, 리더보드 참여는 옵트아웃 가능해야 한다.

## 비기능 요구사항

- 모든 gamification 이벤트는 idempotent하게 기록한다(중복 지급 방지).
- 포인트/배지 부여 로직은 클라이언트가 아닌 서버에서 판정한다(부정 방지).
- 다크패턴 금지: 스트릭 상실 등으로 과도한 불안을 유발하는 문구는 사용하지 않는다.

## 데이터 모델 (초안)

| 엔티티 | 주요 필드 |
|---|---|
| `user_progress` | user_id, xp, level, updated_at |
| `badge` | id, name, condition, hidden |
| `user_badge` | user_id, badge_id, earned_at |
| `streak` | user_id, current_days, longest_days, freeze_remaining |
| `leaderboard_entry` | user_id, week, score |
