# RandomTowerDefense (RTD) - Scripts

랜덤 타워 디펜스에 로그라이크 특성 선택을 더한 Android 게임 **RTD**의 스크립트 모음입니다.

> 유료 에셋은 라이선스 때문에 제외했습니다. 따라서 이 저장소만으로는 **실행되지 않으며, 코드 열람용**입니다.

<!-- 여기에 플레이 GIF를 넣어 주세요: ![RTD 플레이](play.gif) -->

| 항목 | 내용 |
|---|---|
| 개발 기간 | 2023.02 ~ 2024.12 |
| 인원 | 1인 개발 (기획, 개발, 디자인) |
| 환경 | Unity, C# |
| 플랫폼 | Android (Google Play 출시, 현재는 비공개) |

## 게임 소개

- 열쇠로 타워를 무작위로 뽑고, 같은 타워를 합쳐 다음 등급의 새로운 타워를 얻습니다.
- 타워는 8종류 x 4등급, 총 32종입니다.
- 레벨이 오르면 무작위로 나온 특성 3개 중 하나를 골라 자신만의 조합을 만듭니다. 특성은 총 40종입니다.
- 웨이브를 막아 내고 마지막 보스를 쓰러뜨리면 승리합니다. 무한 모드도 있습니다.

## 먼저 보면 좋은 코드

| 파일 | 내용 |
|---|---|
| [`Unit.cs`](Scripts/InGame/Unit/Unit.cs) | 타워. 적 탐색과 공격 두 상태를 코루틴으로 전환 |
| [`Projectile.cs`](Scripts/InGame/Projectile/Projectile.cs) | 투사체. 추적, 직선 등 종류별 이동과 충돌 처리. 검, 독, 불은 상속으로 확장 |
| [`Enemy.cs`](Scripts/InGame/Enemy/Enemy.cs) | 적. 경로 이동, 방어력 계산, 화상, 감염, 둔화, 기절, 부활과 분열 |
| [`Enemy_Boss.cs`](Scripts/InGame/Enemy/Enemy_Boss.cs) | 보스. 일정 시간마다 방어, 회복, 가속 중 하나를 발동 |
| [`SpawnManager.cs`](Scripts/Manager/SpawnManager.cs) | 적, 타워, 투사체, 이펙트, UI의 생성과 반납을 한 곳에서 관리 |
| [`WaveManager.cs`](Scripts/Manager/WaveManager.cs) | 웨이브 진행과 보상, 무한 모드의 무작위 웨이브 생성 |
| [`CSVReader.cs`](Scripts/Manager/CSV/CSVReader.cs), [`CSVList.cs`](Scripts/Manager/CSV/CSVList.cs) | CSV를 구조체 배열로 변환하고, 게임 중 강화 수치를 적용 |
| [`CharacManager.cs`](Scripts/Manager/CharacManager.cs) | 특성 40종의 효과 |

## 구현 포인트

**데이터 분리**
타워, 적, 투사체, 특성, 퀘스트, 상점 수치를 CSV로 관리합니다. 에디터 버튼으로 CSV를 다시 불러올 수 있어 밸런스를 바로 확인할 수 있습니다.

**오브젝트 풀링**
적, 타워, 투사체, 피해량 텍스트, 이펙트를 모두 풀에서 꺼내고 반납합니다.

**최적화**
최적화가 아쉽다는 유저 피드백을 받아 파티클을 줄이고 오브젝트 스케일을 정리했습니다. 갤럭시 S21에서 오브젝트가 150개를 넘어도 60프레임을 유지했습니다. 30프레임과 60프레임을 고르는 옵션도 넣었습니다.

## 폴더 구조

```
Scripts
├── InGame
│   ├── Enemy        적과 보스
│   ├── Unit         타워
│   ├── Projectile   투사체와 폭발
│   └── Etc          타일, 특성 카드, 퀘스트, 팝업
└── Manager          게임, 웨이브, 스폰, UI, 사운드, 광고
    └── CSV          데이터와 읽기 코드
```

## 제외한 항목

- 외부 에셋과 SDK: Redcode.Pools, DOTween, Odin Inspector, Easy Save 3, ProCamera2D, Google Mobile Ads, Google Play Games, Google Play In-App Update
- Google Play 연동 보조 스크립트: `GPGSBinder`, `CheckAppUpdate`, `RTD`(업적 ID)
- 광고 단위 ID와 테스트 기기 ID는 임의의 문자열로 바꿨습니다.

이 저장소는 포트폴리오 열람용이며, 코드와 데이터의 무단 사용과 재배포를 금합니다.
