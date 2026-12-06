# 푸시 발송: 재시도 지연, 처리 공백, 점유 회수

푸시 발송 작업을 누가 언제 처리하는지 세 장면으로 보여 준다. 기존 08시 배치 구조에서 생기던 재시도 지연과 처리 공백, 그리고 워커로 분리한 뒤의 점유 회수와 늦은 결과 거절이다. 가상 데이터만 쓰고, 실제 서비스나 알림에는 연결하지 않는다.

- 종류: 흐름 추적 (단계형 뼈대 + 시간 줄)
- 바로 보기: https://jung-min-ju.github.io/notification-sim/lease-recovery/ (배포 전)
- 삽입 모드: `?embed&s=<상황>` (상황: `retry`, `gap`, `lease`)
- 관련 이슈·PR: [KTB4-5th-wiki #192](https://github.com/100-hours-a-week/KTB4-5th-wiki/issues/192) 재시도 지연 측정, [KTB4-5th-BE #224](https://github.com/100-hours-a-week/KTB4-5th-BE/pull/224) 가상 스레드 워커, [#225](https://github.com/100-hours-a-week/KTB4-5th-BE/pull/225) 08시 배치 발송을 워커로 전환

## 이 시뮬레이터의 성격

**구현된 코드를 다시 보여 주고, 추가로 확인하는 도구다.** 설계할 때 쓴 도구와는 다르다.

| | 설계 때 쓴 도구 | 이 시뮬레이터 |
|---|---|---|
| 폴더 | `../retry-delay-192/`, `../notification-v2/` | `lease-recovery/` |
| 워커 구조의 근거 | 구현 전 설계(BE #211) | 구현된 코드 `dev` `08ba20c` |
| 워커 구조의 수치 | 구현 전 모델 예상 | 코드 설정값(점유 30초, 폴링 1초, 20칸) |
| 점유 만료 | 40초로 가정 | 30초 (`application.yml` 기본값) |
| 목적 | 구조를 바꿀지 정하기 | 정한 구조가 코드에서 그대로 동작하는지 순서대로 확인하기 |

## 코드 사실

### 기존 구조 (KTB4-5th-BE `dev`, 커밋 `7188ea8`, 2026-12-06 확인)

- `NotificationScheduler.runExpirationNotificationBatch()`는 `cron = "0 0 8 * * *"`로 하루 한 번 돈다(`NotificationScheduler.java:48`). 한 실행 안에서 알림 생성 → 발송 작업 생성 → `sendPushNotifications()` 순서로 처리한다(`:54`).
- `sendPushNotifications()`는 `dispatchDueJobs()`를 부르고, 다음 시도 시각까지 `Thread.sleep`한 다음 다시 부른다. 이 반복을 정오까지 한다(`:99-116`).
- `PushDispatchService.dispatchDueJobs()`는 `findDueJobs`로 `PENDING/RETRY`면서 시각이 된 작업을 모두 조회한다(`PushDispatchService.java:40`, `PushNotificationRepository.java:40`). 작업마다 가상 스레드를 만들어 실행기에 넣고(`:44-48`), 세마포어 20개로 동시 전송 수를 제한한다(`:43`).
- 실행기 try-with-resources 블록은 모든 작업이 끝나야 닫힌다. 그 뒤에야 `findNextAttemptAt()`으로 가장 이른 다음 시도 시각을 찾는다(`:49`).
- 보내는 동안 작업 상태는 `PENDING` 그대로다. 담당 표시 칼럼(`lease_token`, `lease_until`)은 아직 없다. 이 칼럼은 `4bb3bfa6`~`40bacf69`(2026-10-14)에서 추가됐다.
- `dispatchDueJobs()`를 부르는 곳은 08시 배치 하나뿐이다.
- 재시도 간격은 5분, 15분, 30분이다(`PushNotification.java:35`). 발송 기한은 정오다(`PushNotificationCreationService.SEND_DEADLINE`). 기한이 지난 작업은 다음에 조회될 때 `expire()`로 실패 처리된다(`PushDispatchService.java:78`).

### 워커 구조 (KTB4-5th-BE `dev`, 커밋 `08ba20c`, 2026-12-06 확인)

- `PushWorkerScheduler.poll()`은 `fixedDelay = push.dispatch.poll-interval`(기본 1초)로 돈다(`PushWorkerScheduler.java:131`).
- `PushDispatchWorker.poll()`은 빈 칸 수만큼 작업을 점유하고, 칸을 차지한 뒤 가상 스레드에서 실행한다(`PushDispatchWorker.java:36-42`).
- 점유 조회는 `(PENDING/RETRY AND next_attempt_at <= now) OR (PROCESSING AND lease_until <= now)` 조건에 `FOR UPDATE SKIP LOCKED`를 붙인다(`PushNotificationRepository.java:50-58`). 그래서 점유 기한이 지난 "처리 중" 작업도 다시 고를 수 있다.
- 점유는 `status = 'PROCESSING'`, `lease_token`(UUID), `lease_until`(지금 + 점유 시간)을 기록하고 커밋한다(`PushLeaseService.java:45-50`, `PushNotificationRepository.java:61-70`).
- 워커는 보내기 전에 토큰과 기한이 맞는 작업만 다시 읽는다(`PushDispatchWorker.java:69`, `PushNotificationRepository.java:72-86`). 전송 직전에도 기한을 확인한다(`PushDispatchWorker.java:78`).
- 결과 저장(수락·실패·취소·만료)은 모두 `status = 'PROCESSING' AND lease_token = :leaseToken AND lease_until > :now` 조건부 UPDATE다(`PushNotificationRepository.java:88-158`). 반환값이 1일 때만 반영된 것이다(`PushNotificationUpdater.java:82-111`).
- 수락하면 `attempt_count + 1`, `lease_token`과 `lease_until`을 `NULL`로 비운다(`PushNotificationRepository.java:124-137`).
- 설정 기본값(`application.yml:143-146`):

| 키 | 기본값 |
|---|---|
| `push.dispatch.enabled` | `true` |
| `push.dispatch.poll-interval` | `1s` |
| `push.dispatch.lease-duration` | `30s` |
| `push.dispatch.concurrency` | `20` |

- 외부 푸시 응답은 최대 10초 기다린다(`WebPushSender.java:23`).
- 장면 3과 같은 흐름은 통합 테스트 `PushWorkerEndToEndTest.recoversAnExpiredLeaseAndRejectsThePreviousWorkersLateResult`(`:144`)가 확인한다. 이전 토큰으로 한 `accept`가 `false`를 돌려주고, 토큰이 바뀌고, 새 워커의 수락만 남는다.

## 상황

| 상황 | 실행 주체 | 무엇을 보여 주나 | 시간 줄 |
|---|---|---|---|
| 1. 기존 구조의 재시도 지연 (`retry`) | 08시 배치 스레드, 실행기 | 재시도 시각 08:05가 지나도 첫 회차가 끝날 때(08:07:34)까지 실패 작업이 대기 | 실측 시간 |
| 2. 배치 중단 뒤 처리 공백 (`gap`) | 08시 배치 스레드, 실행기 | 08:03 재시작 뒤 DB에 미완료 19,360건이 남지만, 이어 부를 실행이 없어 정오 기한을 넘김 | 시뮬레이션 시간 |
| 3. 워커 분리 뒤 회수와 결과 반영 (`lease`) | 워커 A, 워커 B | A 점유 → A 멈춤 → 기한 만료 → B 회수 → A의 늦은 결과는 0행 반영 → B 결과만 저장 | 시뮬레이션 시간 |

화면에는 시간 줄, 실행 주체, 발송 작업 테이블의 값 줄(상태·점유 토큰·점유 기한·시도 횟수)을 함께 둔다. 시간 줄 맨 앞의 "실측 시간"과 "시뮬레이션 시간"이 둘을 구분한다.

## 실측 (KTB4-5th-wiki #192)

| 조건 | 발송 작업 | 첫 발송 회차 시간 | 재시도 가능 시각 이후 지연 |
|---|---:|---:|---:|
| 냉장고 500곳 | 16,000건 | 227.046초 | 0.054초 |
| 냉장고 1,000곳 | 32,000건 | 453.788초 | 153.218초 |

실험 조건:
- 실제 08:00 배치 발송 경로를 격리된 MySQL에서 실행했다.
- 외부 푸시 응답은 250ms 스텁이다.
- 동시 발송은 20개다.
- 실패 작업은 실제로 5분을 기다린 뒤 재시도했다.

측정 범위 밖:
- 장면 2(재시작)와 장면 3(점유 회수)은 성능 측정이 없다. 시간 줄은 순서를 보여 주는 시뮬레이션 시간이다.
- 실제 단말 수신 지연, API 부하, DB 연결 경합.

## 시뮬레이션 가정

칸 기반 이산 사건 모델로 계산했다. 20칸, 한 건 처리 시간 = 20 × 453.788 / 32,000 ≈ 0.2836초(초당 약 70.5건)다.

| 값 | 모델 | 실측 | 쓰는 곳 |
|---|---:|---:|---|
| 첫 회차 끝 | 453.788초 (08:07:34) | 453.788초 | 장면 1 |
| 재시도 지연 | 153.504초 | 153.218초 | 장면 1 (화면은 실측 153초) |
| 08:05에 실행기에 남은 작업 | 10,860건 | — | 장면 1 |
| 08:03에 시작 못 한 작업 + 보내던 작업 | 19,320 + 20 = 19,340건 | — | 장면 2 |

- 첫 회차에서 실패한 작업은 처음 실행된 20건으로 가정했다(`retry-delay-192`와 같음). 장면 2에서도 같은 20건이 재시도 대기로 남는다고 본다.
- 장면 2: 08:03(180초)에 재시작하고 08:03:20에 다시 뜬다고 가정했다. 보내던 20건은 결과를 저장하지 못해 `PENDING`으로 남는다고 본다.
- 장면 3: 작업 1건만 본다. 워커 A가 08:00:01에 점유하고, 08:00:02에 푸시를 부른 뒤 멈춘다고 가정했다. 외부 응답 한도가 10초라서 평소에는 점유 30초를 넘기기 어렵다. 그래서 응답 지연이 아니라 프로세스 멈춤(예: 긴 GC 정지, 일시 정지된 컨테이너)을 가정했다. A가 아예 죽으면 늦은 결과는 생기지 않는다.
- 장면 3: 워커 B는 08:00:31 폴링에서 회수하고, A는 08:00:33에 깨어나 결과를 저장하려 한다고 가정했다. 순서는 통합 테스트와 같다.
- 장면 3의 거절 조건은 둘이다. 토큰이 B로 바뀌었고(`lease_token = :leaseToken` 불일치), A의 기한도 지났다(`lease_until > :now` 불일치). B가 회수하지 않았더라도 기한 조건만으로 A의 저장은 거절된다.
- 중복 발송: A가 멈추기 전에 외부 푸시 요청이 이미 나갔다면 사용자에게 푸시가 두 번 갈 수 있다. DB에는 한 번만 기록된다. 마지막 단계 글머리에 적었다.

## 근거 코드

화면에는 코드를 두지 않는다. 단계마다 근거를 여기에 적는다.

- 기준 커밋: 장면 1·2(기존 구조) `7188ea82`, 장면 3(워커 구조) `08ba20c8`
- 저장소: KTB4-5th-BE `dev`

| 상황 | 단계 | 근거 파일:줄 | 무엇을 확인했나 |
|---|---|---|---|
| retry | 1 작업을 한꺼번에 꺼냄 | `PushDispatchService.java:40` | `findDueJobs`로 전체 조회 |
| retry | 2 20칸씩 보내고 실패 | `PushDispatchService.java:43`, `PushNotification.java:121` | 세마포어 20, 실패 시 5분 뒤 재시도 |
| retry | 3 08:05가 지나도 못 들어감 | `PushDispatchService.java:44` | 실행기가 다 끝나야 블록이 닫힘 |
| retry | 4 첫 회차 뒤 시각 조회 | `PushDispatchService.java:49` | `findNextAttemptAt()` |
| retry | 5 바로 재시도 | `NotificationScheduler.java:106` | 기다릴 시간이 0이면 바로 다시 부름(`:111-114`) |
| retry | 6 정리 | `NotificationScheduler.java:100` | 한 실행 안에서 차례대로 |
| gap | 1 보내는 중 | `PushDispatchService.java:40` | 보내는 동안 상태 변경 없음 |
| gap | 2 재시작 | `NotificationScheduler.java:54` | 발송이 배치 실행 안에 있음 |
| gap | 3 미완료 작업 남음 | `PushDispatchService.java:40` | 담당 칼럼 없음, 상태 그대로 |
| gap | 4 이어 보낼 주체 없음 | `NotificationScheduler.java:48` | 08시 cron 하나뿐 |
| gap | 5 정리 | `PushDispatchService.java:78` | 기한 지난 작업은 다음 조회 때 만료 |
| lease | 1 A 점유 | `PushLeaseService.java:45` | UUID 토큰, 조회 뒤 시각 기준 기한 |
| lease | 2 A 멈춤 | `PushDispatchWorker.java:86` | 트랜잭션 밖 전송 |
| lease | 3 기한 지나 다시 고름 | `PushNotificationRepository.java:54` | `PROCESSING AND lease_until <= now` |
| lease | 4 B 회수 | `PushNotificationRepository.java:64` | 토큰·기한 덮어쓰기 |
| lease | 5 A 결과 거절 | `PushNotificationRepository.java:135` | 토큰·기한 조건부 UPDATE |
| lease | 6 B 결과 저장 | `PushNotificationRepository.java:126` | 수락, 시도 횟수 +1, 토큰 비움 |
| lease | 7 정리 | `PushWorkerEndToEndTest.java:144` | 같은 흐름의 통합 테스트 |

## 뼈대에 추가한 것 (2026-12-06)

단계형 뼈대에는 시간표가 없고, 상황마다 다른 구성요소를 둘 수 없었다. 그래서 엔진에 두 가지를 추가했다. `kit/backend-simulator/templates/index-step.html`에도 같은 내용을 넣었다.

- `scene.clock`: 그림 맨 위의 시간 줄. 단계마다 `at`(초)을 적으면 현재 시각 표시가 이전 단계 시각에서 이 단계 시각으로 움직인다. `source`("실측 시간"/"시뮬레이션 시간"), `scale`(구간별 비례, 긴 공백은 `brk`로 생략 표시), `ticks`, `marks`, `spans`.
- `scene.hide`: 그 상황에서 숨길 구성요소·선 id.
- `check.js`가 `hide`를 알도록 고쳤다. 겹침·선 교차·글자 넘침·이름표 겹침을 상황별로 숨긴 것을 빼고 본다. 뼈대 두 개의 예시는 다시 돌려 모두 통과한다(단계형 19/19, 시간형 87/87).

## 검사 (`check.js`, 2026-12-06)

- 통과 20 / 전체 20
- iframe 높이(블로그 본문 폭 720):

| 상황 | 높이 |
|---|---:|
| retry | 491 |
| gap | 491 |
| lease | 491 |

- 확인 못 한 것: 사파리, 실제 블로그에 넣은 화면, 시간 줄 글자 겹침의 자동 검사(시간 줄은 `check.js`가 보지 않음, 스크린샷으로만 확인)
