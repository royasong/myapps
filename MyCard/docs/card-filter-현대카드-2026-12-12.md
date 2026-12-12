# 현대카드 문자(SMS) 대체 발송 필터 (2026-12-12)

## 증상

12월 MyCard에서 네이버·SK 현대카드 금액이 거의 잡히지 않음. 12/02~12/10 현대카드 앱 푸시(`com.hyundaicard.appcard`)가 한 건도 없었다.

## 원인

현대카드가 앱 알림 대신 **문자로 대체 발송**했다.

- 12/02 11:32 `1577-6200`: "[현대카드] 잠시 통신 상태가 원활하지 않아 앱 알림이 무료 문자메시지(SMS)로 발송되었습니다"
- 이후 12/10까지 승인·취소가 모두 문자(`com.samsung.android.messaging`)로 옴. 12/11부터 앱 푸시 복구.
- 문자 앱은 `blacklist.txt`에 있어서 `raw_notifications_all_2026_12.jsonl`에만 남고 DB·`raw_notifications_2026.jsonl`에는 기록되지 않았다.
- 10월·11월 현대카드 문자는 0건 → 앱 푸시 실패 때만 오는 대체 발송. 앱 푸시와 이중 집계될 가능성은 낮다.

단말 점검 결과:
- Android 알림 채널 `hyundaicard_id` importance=4(차단 아님), standby bucket 20.
- 현대카드 앱 알림 설정: 휴대폰 알림창 노출·카드 이용 알림·광고성 알림 모두 ON.
- **현대카드 앱은 배터리 최적화 예외가 아님** (deviceidle whitelist에 MyCard만 있음). 앱이 알림 설정 진입 시 예외 등록을 권유한다. 앱 유의사항: "네트워크 등의 시스템 문제로 앱 알림이 정상적으로 작동되지 않을 경우 문자메시지(SMS)로 대체 발송됩니다."

## 알림 구조

- pkg `com.samsung.android.messaging`, title `현대카드` (첫 건은 `1577-6200`), bigText 비어 있음 → text를 본문으로 사용.

```
[Web발신]
현대 네이버 승인
차*욱
7,500원 일시불
12/05 12:01
쿠팡
누적1,003,637원
```

취소 문자에는 카드명이 없다:

```
[Web발신]
[현대카드] 차*욱님 12/05 KCP - 호텔스닷컴-익스피디아 사용 100,420원 취소처리되었습니다
```

## 추가된 필터

| id | card_company | title_regex | body_regex | type |
|---|---|---|---|---|
| `hyundaicard_sms_naver_approval_v1` | 네이버 현대카드 | `현대카드\|1577-6200` | `네이버[^\r\n]{0,20}승인\r?\n[^\r\n]*\r?\n(?<amount>[0-9,]+)원[^\r\n]*\r?\n[^\r\n]*\r?\n(?<merchant>[^\r\n]+?)\s*\r?\n누적` | approval |
| `hyundaicard_sms_sktm_approval_v1` | SK 현대카드 | `현대카드\|1577-6200` | `SKT[^\r\n]{0,30}승인\r?\n[^\r\n]*\r?\n(?<amount>[0-9,]+)원[^\r\n]*\r?\n[^\r\n]*\r?\n(?<merchant>[^\r\n]+?)\s*\r?\n누적` | approval |

`승인\r?\n`으로 끝나야 하므로 "승인취소" 형식은 잡지 않는다. 취소 문자는 카드 식별이 안 되어 필터를 만들지 않았다 (수동 항목으로 처리).

화이트/블랙리스트: `com.samsung.android.messaging`을 blacklist에서 빼고 whitelist에 추가. 다른 문자는 DB에 기록되지만 필터가 없어 금액으로 집계되지 않는다.

## 검증

10~12월 `raw_notifications_all` + `raw_notifications_2026.jsonl`의 문자 알림 521건(중복 제거)에 적용.

| 결과 | 건수 | 금액 |
|---|---:|---:|
| 네이버 승인 매칭 | 10 | 280,161 |
| SK 승인 매칭 | 5 | 1,225,620 |
| 오매칭 (광고·인증번호·은행·안내 문자 등) | 0 | — |
| 현대카드 title + "승인" 포함인데 미매칭 | 0 | — |

## 소급 적용

- 백업: scratchpad `hd-20261212/raw_backup_20261212.jsonl`, `bl_backup.txt`, `wl_backup.txt`
- `raw_notifications_2026.jsonl`에 12월 현대카드 문자 17건 + 수동 항목 1건 추가:

| ts | filterId | 금액 | 가맹점 |
|---|---|---:|---|
| 12-08 13:35 KST | `hyundaicard_sktm_cancel_v1` (수동) | -100,420 | 호텔스닷컴-익스피디아 (12/05 SK 승인 취소) |

- ⋮ → 업데이트: `rebuildFromRaw: done rebuilt=4951 parsed=220 skipBL=2945 skipParseFail=447`
- 12월(12/12 기준) MyCard: 네이버 현대카드 302,051 (11건) / SK 현대카드 1,125,200 (6건) — 문자 15건 파싱 확인.

## Raw 데이터 아카이브

`docs/data/현대카드.jsonl`에 12월 현대카드 문자 17건(승인 15, 안내 1, 취소 1) 추가.
