# 3D 탑뷰/쿼터뷰 웹 액션 RPG 개발 마스터 프롬프트

## 목적

너는 숙련된 웹 게임 개발자, 게임 시스템 디자이너, 전투 시스템 엔지니어, UI/UX 엔지니어다.

나는 **World of Warcraft: The Burning Crusade의 전투 구조, 클래스 스킬, 쿨다운, 지속 시간, 자원 시스템, UI 감성**을 참고한 **3D 탑뷰/쿼터뷰 웹 액션 RPG 프로토타입**을 만들고 싶다.

다만 이 게임은 WoW를 그대로 복제하는 것이 아니다.

- WoW의 전투 개념, 타겟팅, 스킬 분류, UI 레이아웃 감성을 참고한다.
- 조작감은 **Ravenswatch류 탑뷰/쿼터뷰 액션 게임**에 가깝다.
- 논타겟 투사체 조준 UI는 **League of Legends의 스킬샷 예상 경로 표시 방식**을 참고한다.
- 그래픽 에셋, 아이콘, 사운드, UI 텍스처는 직접 복제하지 말고 임시 도형, 임시 아이콘, 오리지널 스타일로 대체한다.
- 목표는 완성형 상용 게임이 아니라, 전투/조작/UI/스킬 시스템이 실제로 작동하는 **플레이 가능한 웹 프로토타입**이다.

---

# 1. 핵심 게임 개요

## 1.1 장르

```txt
3D 웹 기반 탑뷰/쿼터뷰 액션 RPG
WoW식 타겟팅 + 탑뷰 액션 논타겟 전투
싱글 플레이 로컬 전투 시뮬레이션 프로토타입
향후 멀티플레이 확장 가능한 구조
```

## 1.2 핵심 기능

```txt
WASD 8방향 이동
마우스 방향 360도 캐릭터 회전
캐릭터 방향 화살표 표시
마우스 휠로 탑뷰/쿼터뷰 카메라 전환

TAB 타겟팅
더블 TAB 타겟 해제
WoW식 타겟 스킬
탑뷰 액션식 논타겟 투사체
근접 논타겟 부채꼴/원형 판정
WoW/LOL식 범위 지정 스킬

자동 기본 공격
글로벌 쿨다운 1초
스킬 입력 버퍼
캐스팅 바
시전 중 이동 취소
히트박스 판정
투사체 예상 경로
범위 스킬 경고 표시

마법사, 도적, 흑마법사, 전사
마나, 기력, 분노 자원
체력 자연 회복
체력 회복 아이템

WoW 스타일 UI
좌상단 플레이어 프레임
중앙 상단 타겟 프레임
하단 2층 단축창
인벤토리
스킬창
캐릭터창
전투 로그
훈련장 패널
피해량 통계
디버그 모드

드래그 가능한 UI
스킬/아이템 단축창 드래그 배치
localStorage 저장
```

---

# 2. 기술 스택

권장 기술 스택은 다음과 같다.

```txt
TypeScript
React
Three.js 또는 React Three Fiber
Zustand 또는 유사한 상태 관리
HTML/CSS 기반 UI 또는 React UI
브라우저 기반 실행
Vite 기반 개발 서버 권장
```

## 2.1 구현 원칙

```txt
로직과 렌더링을 분리한다.
밸런스 수치를 하드코딩하지 않는다.
스킬/아이템/효과/AI는 데이터 기반으로 정의한다.
UI는 게임 상태를 표시하고 입력 의도를 전달할 뿐, 전투 계산을 직접 수행하지 않는다.
전투 시스템은 향후 서버 권위형 구조로 이전할 수 있도록 순수 함수에 가깝게 작성한다.
```

---

# 3. 전체 프로젝트 구조

아래 구조를 기본으로 사용한다.

```txt
src/
  main.tsx
  App.tsx

  game/
    GameRoot.tsx
    GameLoop.ts
    GameScene.tsx
    GameStore.ts
    gameEvents.ts
    gameEventBus.ts

  core/
    math/
      vector.ts
      angle.ts
      collision.ts
      easing.ts
    constants.ts
    types.ts
    ids.ts
    time.ts

  input/
    InputManager.ts
    keyboard.ts
    mouse.ts
    tabTargetingInput.ts
    InputBufferSystem.ts
    inputTypes.ts

  hotkeys/
    HotkeyManager.ts
    actionBarHotkeys.ts
    uiHotkeys.ts

  camera/
    CameraController.ts
    cameraConfig.ts

  units/
    Unit.ts
    Player.ts
    Enemy.ts
    unitFactory.ts
    unitStats.ts
    unitTypes.ts
    unitSelectors.ts

  combat/
    CombatSystem.ts
    DamageSystem.ts
    HealingSystem.ts
    ResourceSystem.ts
    CooldownSystem.ts
    TargetingSystem.ts
    ProjectileSystem.ts
    AreaSystem.ts
    MeleeSystem.ts
    BasicAttackSystem.ts
    CastSystem.ts
    HitboxSystem.ts
    AimPreviewSystem.ts
    LineSkillshotSystem.ts
    CombatLogSystem.ts
    CombatStatisticsSystem.ts
    CombatFeedbackSystem.ts

  skills/
    SkillSystem.ts
    skillTypes.ts
    skillDefinitions.ts
    mageSkills.ts
    rogueSkills.ts
    warlockSkills.ts
    warriorSkills.ts
    skillValidator.ts
    skillExecutor.ts
    skillFailureMessages.ts

  effects/
    EffectSystem.ts
    effectTypes.ts
    effectDefinitions.ts
    dotEffects.ts
    crowdControlEffects.ts
    buffEffects.ts
    effectStackingRules.ts

  items/
    ItemSystem.ts
    itemTypes.ts
    itemDefinitions.ts
    consumableItems.ts
    itemExecutor.ts

  inventory/
    InventorySystem.ts
    inventoryTypes.ts
    initialInventory.ts

  actionbar/
    ActionBarSystem.ts
    actionBarTypes.ts
    defaultActionBar.ts

  dragdrop/
    DragDropSystem.ts
    dragTypes.ts

  classes/
    classDefinitions.ts
    mage.ts
    rogue.ts
    warlock.ts
    warrior.ts

  ai/
    EnemyAISystem.ts
    aiTypes.ts
    meleeChaserAI.ts
    rangedKiterAI.ts
    casterAI.ts
    aiStateMachine.ts

  training/
    TrainingGround.tsx
    TrainingGroundSystem.ts
    TrainingDummyFactory.ts
    TrainingControlPanel.tsx
    trainingTypes.ts

  ui/
    HUD.tsx
    PlayerFrame.tsx
    TargetFrame.tsx
    ActionBar.tsx
    ActionBarSlot.tsx
    CooldownOverlay.tsx
    SkillBook.tsx
    Inventory.tsx
    InventorySlot.tsx
    CharacterPanel.tsx
    Tooltip.tsx
    BuffDebuffList.tsx
    FloatingDamageText.tsx
    CastBar.tsx
    DeathOverlay.tsx
    DraggableFrame.tsx
    DragHandle.tsx
    CombatLogPanel.tsx
    CombatStatisticsPanel.tsx
    TrainingControlPanel.tsx
    FailureMessageToast.tsx

  render/
    PlayerRenderer.tsx
    EnemyRenderer.tsx
    DirectionArrow.tsx
    TargetHighlight.tsx
    RangePreview.tsx
    ProjectileRenderer.tsx
    AreaEffectRenderer.tsx
    BufferedActionIndicator.tsx
    CastBarRenderer.tsx
    HitboxDebugRenderer.tsx
    AimPreviewRenderer.tsx
    ProjectileTrajectoryPreview.tsx
    FloatingCombatTextRenderer.tsx

  data/
    balance.ts
    classBalance.ts
    skillBalance.ts
    itemBalance.ts
    uiConfig.ts
    movementBalance.ts
    hitboxBalance.ts
    basicAttackBalance.ts
    aiBalance.ts
    trainingBalance.ts
    aimPreviewBalance.ts
    wowTbcCooldowns.ts
    wowTbcDurations.ts
    wowTbcCastTimes.ts
```

---

# 4. 설정 데이터와 모듈 관계

모든 밸런스 값, 이동속도, 히트박스, 쿨다운, 지속 시간, 시전 시간, 아이템 효과, AI 설정, UI 위치, 단축키 설정은 `data/` 폴더에서 관리한다.

## 4.1 설정 파일 책임

```txt
balance.ts
- 전역 기본 밸런스
- 기본 체력
- 체력 자연 회복
- 글로벌 쿨다운
- 입력 버퍼 시간
- 전투 이탈 시간
- 기본 데미지 프리셋

classBalance.ts
- 클래스별 기본 체력
- 클래스별 자원 타입
- 클래스별 시작 자원
- 클래스별 이동속도
- 클래스별 기본 스탯

skillBalance.ts
- 스킬별 데미지
- 스킬별 자원 소모량
- 스킬별 사거리
- 스킬별 투사체 속도
- 스킬별 범위 반경
- 스킬별 override 값

itemBalance.ts
- 회복 아이템 효과량
- 아이템 쿨다운
- 아이템 최대 중첩 수
- 기본 지급 아이템 수량

movementBalance.ts
- 기본 이동속도
- 클래스별 이동속도
- 적 타입별 이동속도
- 가속/감속
- 전력질주 배율
- 은신 이동속도 배율
- 감속 배율

hitboxBalance.ts
- 유닛 히트박스 반경
- 투사체 히트박스 반경
- 근접 공격 범위
- 부채꼴 판정 거리와 각도
- 범위 스킬 반경
- 디버그 표시 옵션

basicAttackBalance.ts
- 클래스별 기본 공격 타입
- 기본 공격 데미지
- 기본 공격 사거리
- 기본 공격 주기
- 전사 기본 공격 분노 획득량

aiBalance.ts
- 적 감지 거리
- 추격 거리
- 원거리 적 유지 거리
- 캐스터 시전 거리
- AI 공격 주기
- AI 리셋 거리

trainingBalance.ts
- 훈련장 더미 종류
- 더미 체력
- 더미 배치 위치
- 훈련장 편의 기능
- DPS 통계 초기화 규칙

aimPreviewBalance.ts
- 논타겟 예상 경로 표시 폭
- 예상 경로 색상
- 유효/무효 경로 표시 방식
- 벽 충돌 시 표시 방식
- LOL식 라인 프리뷰 설정

uiConfig.ts
- UI 기본 위치
- UI 크기
- 단축창 슬롯 수
- 단축창 키 배치
- 드래그 가능 여부
- localStorage 키
- 툴팁 표시 옵션

wowTbcCooldowns.ts
- WoW TBC 기준 스킬 쿨다운

wowTbcDurations.ts
- WoW TBC 기준 버프/디버프/DoT/HoT/CC 지속 시간

wowTbcCastTimes.ts
- WoW TBC 기준 원본 시전 시간
- 이 게임에서는 원본 시전 시간의 50%를 사용
```

## 4.2 설정 파일과 시스템 모듈 관계

```txt
data/balance.ts
  → CombatSystem
  → HealingSystem
  → ResourceSystem
  → CooldownSystem
  → InputBufferSystem

data/classBalance.ts
  → unitFactory
  → Player
  → Enemy
  → ResourceSystem
  → CharacterPanel
  → HUD

data/skillBalance.ts
  → SkillSystem
  → skillDefinitions
  → skillValidator
  → skillExecutor
  → ProjectileSystem
  → AreaSystem
  → MeleeSystem
  → CombatLogSystem
  → CombatStatisticsSystem

data/itemBalance.ts
  → itemDefinitions
  → ItemSystem
  → itemExecutor
  → InventorySystem
  → ActionBarSystem
  → HUD

data/movementBalance.ts
  → InputManager
  → Player
  → EnemyAISystem
  → meleeChaserAI
  → rangedKiterAI
  → casterAI
  → EffectSystem

data/hitboxBalance.ts
  → HitboxSystem
  → ProjectileSystem
  → AreaSystem
  → MeleeSystem
  → AimPreviewSystem
  → HitboxDebugRenderer

data/basicAttackBalance.ts
  → BasicAttackSystem
  → ResourceSystem
  → CombatLogSystem
  → CombatStatisticsSystem

data/aiBalance.ts
  → EnemyAISystem
  → meleeChaserAI
  → rangedKiterAI
  → casterAI

data/trainingBalance.ts
  → TrainingGroundSystem
  → TrainingDummyFactory
  → TrainingControlPanel
  → CombatStatisticsSystem
  → CombatLogSystem

data/aimPreviewBalance.ts
  → AimPreviewSystem
  → LineSkillshotSystem
  → AimPreviewRenderer
  → ProjectileTrajectoryPreview

data/uiConfig.ts
  → HUD
  → PlayerFrame
  → TargetFrame
  → ActionBar
  → SkillBook
  → Inventory
  → CharacterPanel
  → CombatLogPanel
  → TrainingControlPanel
  → DraggableFrame
  → DragHandle
  → HotkeyManager
  → ActionBarSystem

data/wowTbcCooldowns.ts
  → skillDefinitions
  → SkillSystem
  → CooldownSystem
  → ActionBar
  → CooldownOverlay

data/wowTbcDurations.ts
  → skillDefinitions
  → EffectSystem
  → BuffDebuffList
  → CombatLogSystem

data/wowTbcCastTimes.ts
  → skillDefinitions
  → CastSystem
  → CastBar
  → CastBarRenderer
```

## 4.3 의존성 방향 원칙

반드시 아래 방향을 지킨다.

```txt
data/
  ↓
systems/
  ↓
state/store
  ↓
ui/render
```

금지되는 의존성:

```txt
data/ 파일이 UI 컴포넌트를 import하면 안 된다.
combat/ 모듈이 React UI 컴포넌트를 직접 import하면 안 된다.
skills/ 모듈이 DOM 이벤트를 직접 처리하면 안 된다.
ui/ 컴포넌트가 DamageSystem 내부 로직을 직접 호출하면 안 된다.
render/ 모듈이 밸런스 값을 하드코딩하면 안 된다.
input/ 모듈이 직접 피해를 적용하면 안 된다.
```

허용되는 흐름:

```txt
input/은 사용자의 의도를 생성한다.
HotkeyManager는 단축키를 액션으로 변환한다.
SkillSystem과 ItemSystem은 의도를 해석하고 검증한다.
CombatSystem은 전투 결과를 계산한다.
Store는 상태를 보관한다.
UI와 Render는 상태를 표시한다.
CombatLogSystem과 FloatingCombatTextSystem은 이벤트를 구독한다.
```

---

# 5. 전체 게임 루프와 시스템 업데이트 순서

`GameLoop`는 매 프레임 `deltaTime`을 받아 아래 순서로 업데이트한다.

```txt
1. 입력 상태 갱신
2. UI 입력/드래그 상태 갱신
3. 입력 버퍼 검사
4. 카메라 업데이트
5. 플레이어 이동 업데이트
6. AI 업데이트
7. 시전 상태 업데이트
8. 기본 공격 업데이트
9. 투사체 업데이트
10. 범위 장판 업데이트
11. 효과/DoT/HoT 업데이트
12. 자원 회복/감소 업데이트
13. 쿨다운 업데이트
14. 사망/리스폰 상태 업데이트
15. 전투 로그/통계 이벤트 처리
16. 렌더링 상태 갱신
```

구현 예시:

```ts
function updateGame(deltaTime: number) {
  InputManager.update(deltaTime);
  InputBufferSystem.update(deltaTime);
  CameraController.update(deltaTime);

  PlayerMovementSystem.update(deltaTime);
  EnemyAISystem.update(deltaTime);

  CastSystem.update(deltaTime);
  BasicAttackSystem.update(deltaTime);

  ProjectileSystem.update(deltaTime);
  AreaSystem.update(deltaTime);
  EffectSystem.update(deltaTime);

  ResourceSystem.update(deltaTime);
  CooldownSystem.update(deltaTime);

  DeathSystem.update(deltaTime);

  CombatLogSystem.flushEvents();
  CombatStatisticsSystem.flushEvents();
}
```

---

# 6. 이벤트 기반 처리

전투 결과와 UI 갱신은 가능하면 이벤트 기반으로 처리한다.

## 6.1 GameEvent

```ts
type GameEvent =
  | {
      type: "SKILL_CAST_STARTED";
      casterId: string;
      skillId: string;
    }
  | {
      type: "SKILL_CAST_COMPLETED";
      casterId: string;
      skillId: string;
    }
  | {
      type: "SKILL_CAST_CANCELLED";
      casterId: string;
      skillId: string;
      reason: string;
    }
  | {
      type: "DAMAGE_APPLIED";
      sourceId: string;
      targetId: string;
      amount: number;
      skillId?: string;
      isDot?: boolean;
    }
  | {
      type: "HEAL_APPLIED";
      sourceId: string;
      targetId: string;
      amount: number;
      itemId?: string;
      effectId?: string;
    }
  | {
      type: "RESOURCE_GAINED";
      unitId: string;
      resourceType: ResourceType;
      amount: number;
      reason: string;
    }
  | {
      type: "RESOURCE_SPENT";
      unitId: string;
      resourceType: ResourceType;
      amount: number;
      reason: string;
    }
  | {
      type: "EFFECT_APPLIED";
      sourceId: string;
      targetId: string;
      effectId: string;
    }
  | {
      type: "EFFECT_EXPIRED";
      targetId: string;
      effectId: string;
    }
  | {
      type: "UNIT_DIED";
      unitId: string;
      killerId?: string;
    }
  | {
      type: "UNIT_RESPAWNED";
      unitId: string;
    }
  | {
      type: "ITEM_USED";
      unitId: string;
      itemId: string;
    }
  | {
      type: "ACTION_FAILED";
      unitId: string;
      reason: string;
    };
```

## 6.2 이벤트 사용처

```txt
CombatLogSystem
  → 모든 전투 이벤트를 받아 텍스트 로그 생성

FloatingCombatTextSystem
  → DAMAGE_APPLIED, HEAL_APPLIED, RESOURCE_GAINED 이벤트를 받아 숫자 표시

CombatStatisticsSystem
  → DAMAGE_APPLIED, HEAL_APPLIED 이벤트를 받아 DPS/HPS/스킬별 통계 갱신

HUD
  → Store 상태를 구독하여 체력/자원/쿨다운/버프 표시

FailureMessageToast
  → ACTION_FAILED 이벤트를 받아 실패 메시지 표시
```

---

# 7. 카메라 시스템

게임은 3D 환경이지만 플레이어는 탑뷰 또는 쿼터뷰로 본다.

```txt
마우스 휠을 올리면 탑뷰에 가까워진다.
마우스 휠을 내리면 쿼터뷰에 가까워진다.
탑뷰에서는 거의 수직으로 내려다본다.
쿼터뷰에서는 비스듬한 각도로 캐릭터와 지형을 본다.
카메라는 항상 플레이어 캐릭터를 중심으로 따라간다.
카메라 각도 변화는 부드럽게 보간한다.
기본 카메라 회전은 고정해도 된다.
카메라 전환 중에도 마우스 월드 좌표 계산이 안정적으로 유지되어야 한다.
```

카메라 설정 예시:

```ts
export const CAMERA_CONFIG = {
  topView: {
    height: 18,
    angleDegrees: 88,
    distance: 2,
  },
  quarterView: {
    height: 10,
    angleDegrees: 55,
    distance: 10,
  },
  zoomLerpSpeed: 8,
  followLerpSpeed: 12,
};
```

---

# 8. 이동 및 방향 조작

## 8.1 이동 입력

```txt
W: 위쪽 이동
S: 아래쪽 이동
A: 왼쪽 이동
D: 오른쪽 이동
W+A, W+D, S+A, S+D: 대각선 이동
```

규칙:

```txt
총 8방향 이동 가능
대각선 이동 시 속도가 빨라지지 않도록 벡터 정규화
이동 방향과 캐릭터가 바라보는 방향은 독립 가능
캐릭터는 마우스 커서가 가리키는 월드 좌표 방향을 바라봄
캐릭터는 360도 회전 가능
캐릭터 현재 방향을 화살표로 표시
방향 화살표는 캐릭터가 바라보는 방향과 항상 일치
```

## 8.2 이동속도

유닛 이동속도는 **Ravenswatch류 탑뷰 액션 게임 체감**을 기준으로 한다.

목표 체감:

```txt
너무 빠른 아케이드 이동이 아님
캐릭터 무게감이 약간 있음
WASD 입력 반응은 즉각적
관성은 과하지 않음
마우스 조준과 이동 방향이 분리되어도 답답하지 않음
논타겟 투사체를 예측해서 피할 수 있음
범위 공격을 보고 피할 수 있음
근접 캐릭터가 원거리 캐릭터에게 접근 가능
```

기본값:

```ts
export const MOVEMENT_BALANCE = {
  baseMoveSpeed: 5.5,

  slowMoveSpeed: 4.5,
  fastMoveSpeed: 6.5,

  sprintMultiplier: 1.5,
  stealthMultiplier: 0.7,
  slowEffectMultiplier: 0.65,

  acceleration: 40,
  deceleration: 45,
};
```

클래스별 이동속도:

```ts
export const CLASS_MOVEMENT_SPEED = {
  mage: 5.4,
  rogue: 5.8,
  warlock: 5.3,
  warrior: 5.5,
};
```

적 이동속도:

```ts
export const ENEMY_MOVEMENT_SPEED = {
  grunt: 4.6,
  melee: 5.0,
  fastMelee: 6.2,
  ranged: 4.2,
  elite: 5.3,
  boss: 3.8,
};
```

---

# 9. 지형, 충돌, 이동 제한

```txt
맵에는 이동 가능한 영역과 이동 불가능한 영역이 있다.
플레이어와 적은 벽, 장애물, 맵 경계를 통과할 수 없다.
투사체는 기본적으로 벽에 충돌하면 사라진다.
스킬별로 투사체가 벽을 통과할 수 있게 설정 가능하다.
범위 지정 스킬은 이동 불가능한 지형 위에는 시전할 수 없거나, 가장 가까운 유효 위치로 보정한다.
논타겟 예상 경로는 벽에 막히는 지점까지 표시한다.
```

맵 충돌은 초기에는 단순한 AABB 또는 원형 장애물로 구현해도 된다.

---

# 10. 타겟팅 시스템

WoW와 유사한 타겟팅 시스템을 구현한다.

```txt
TAB 키를 누르면 주변 적 중 하나를 타겟팅한다.
다시 TAB을 누르면 다음 적을 타겟팅한다.
더블 TAB 입력은 현재 타겟을 취소한다.
타겟이 있는 경우 적 위에 타겟 표시 원형 UI 또는 하이라이트를 표시한다.
타겟팅 가능한 대상은 살아있는 적만 포함한다.
우선은 플레이어와 가까운 순서로 순환 타겟팅한다.
```

```ts
type TargetingState = {
  currentTargetId: string | null;
  lastTabPressTime: number;
  tabPressCount: number;
};
```

타겟 정렬 기준은 다음 순서로 확장 가능하게 한다.

```txt
1. 살아있는 적
2. 최대 타겟팅 거리 안
3. 플레이어와 가까운 순
4. 플레이어가 바라보는 방향에 가까운 순
5. 화면 중앙에 가까운 순
```

---

# 11. 기본 공격 시스템

스킬 외에 **기본 공격**을 반드시 구현한다.

기본 공격은 플레이어가 직접 매번 누르는 방식이 아니라, WoW처럼 조건이 맞으면 자동으로 반복 공격하는 방식이다.

## 11.1 자동 공격 조건

```txt
플레이어에게 현재 타겟이 있고,
타겟이 살아 있으며,
타겟이 기본 공격 사거리 안에 있고,
플레이어가 공격 가능한 상태라면,
일정 공격 주기마다 자동으로 기본 공격을 수행한다.
```

자동 공격 시작/중지 조건:

```txt
타겟을 선택한 상태에서 기본 공격 사거리 안에 들어가면 자동 공격 시작
타겟이 사거리 밖으로 나가면 자동 공격 일시 중지
다시 사거리 안에 들어오면 자동 공격 재개
타겟이 죽으면 자동 공격 중지 및 타겟 해제
변이, 기절, 사망, 시전 불가 상태에서는 자동 공격하지 않음
도적이 은신 중 기본 공격하면 은신 해제
```

## 11.2 기본 공격 데이터

```ts
type BasicAttackDefinition = {
  classId: string;
  attackType: "melee" | "ranged";
  damage: number;
  range: number;
  interval: number;
  projectileSpeed?: number;
  resourceGain?: {
    type: ResourceType;
    amount: number;
  };
};
```

예시:

```ts
export const BASIC_ATTACKS = {
  mage: {
    classId: "mage",
    attackType: "ranged",
    damage: 3,
    range: 16,
    interval: 2.0,
    projectileSpeed: 18,
  },

  warlock: {
    classId: "warlock",
    attackType: "ranged",
    damage: 3,
    range: 16,
    interval: 2.0,
    projectileSpeed: 18,
  },

  rogue: {
    classId: "rogue",
    attackType: "melee",
    damage: 5,
    range: 2.2,
    interval: 1.6,
  },

  warrior: {
    classId: "warrior",
    attackType: "melee",
    damage: 6,
    range: 2.4,
    interval: 2.0,
    resourceGain: {
      type: "rage",
      amount: 8,
    },
  },
};
```

## 11.3 기본 공격 흐름

```txt
GameLoop 매 프레임
  ↓
BasicAttackSystem.update(unit, deltaTime)
  ↓
현재 타겟 확인
  ↓
타겟 생존 여부 확인
  ↓
기본 공격 사거리 확인
  ↓
공격 가능 상태 확인
  ├─ 사망 아님
  ├─ 기절 아님
  ├─ 변이 아님
  ├─ 시전 불가 상태 아님
  └─ 기본 공격 타이머 완료
  ↓
executeBasicAttack
  ↓
HitboxSystem 또는 거리 판정
  ↓
DamageSystem 피해 적용
  ↓
전사라면 ResourceSystem으로 분노 획득
  ↓
CombatLogSystem 기록
  ↓
FloatingCombatText 생성
  ↓
CombatStatisticsSystem 갱신
```

---

# 12. 클래스와 스킬 목록

## 12.1 마법사

마법사는 마나를 사용하는 원거리 마법 딜러다.

```txt
비전 화살 - 타겟
화염구 - 논타겟 투사체
냉기화살 - 논타겟 투사체
얼음창 - 타겟
용의 숨결 - 근접 논타겟 부채꼴
냉기 돌풍 - 근접 논타겟 부채꼴
눈보라 - 범위 지정
점멸 - 이동기
마나 보호막 - 자기 버프
얼음 회오리 - 근접 논타겟 원형
변이 - 타겟 군중제어
```

## 12.2 도적

도적은 기력을 사용한다.

```txt
사악한 일격 - 근접 타겟
기습 - 근접 타겟
절개 - 근접 타겟
파열 - 근접 타겟 DoT

은신 - 액티브 자기 버프
비열한 습격 - 은신 필요, 근접 타겟
목조르기 - 은신 필요, 근접 타겟

소멸 - 자기 버프
회피 - 자기 버프
전력질주 - 자기 버프
```

## 12.3 흑마법사

흑마법사는 마나를 사용하는 지속 피해형 원거리 캐스터다.

```txt
고통 - DoT, 타겟
부패 - DoT, 타겟
고통의 저주 - DoT, 타겟

어둠의 화살 - 논타겟 투사체
제물 - 타겟

불의 비 - 범위 지정
부패의 씨앗 - 범위 지정

생명력 전환 - 체력 소모 후 마나 회복
영혼 흡수 - 타겟 채널링
언데드 계급장 - 자기 해제기
```

## 12.4 전사

전사는 분노를 사용한다.

```txt
분쇄 - 타겟 / 자동 시전
제압 - 타겟
마무리 일격 - 타겟
죽음의 일격 - 타겟

소용돌이 - 논타겟 원형

돌진 - 타겟 이동기
자루 공격 - 타겟 차단기

최후의 저항 - 회복 / 생존기
```

---

# 13. 스킬 타입

```ts
type SkillType =
  | "target"
  | "melee-target"
  | "non-target-projectile"
  | "non-target-cone"
  | "non-target-circle"
  | "area-target"
  | "self-buff"
  | "target-movement"
  | "channeling";
```

## 13.1 타겟 스킬

```txt
현재 타겟이 있어야 사용 가능
사거리 내에 있어야 함
사용 시 즉시 피해, DoT, 상태이상 등을 적용
```

## 13.2 근접 타겟 스킬

```txt
현재 타겟 필요
근접 사거리 이내여야 함
도적/전사 스킬에 사용
```

## 13.3 논타겟 투사체 스킬

```txt
타겟 없이 사용 가능
마우스 방향 또는 캐릭터가 바라보는 방향으로 발사
직선 투사체
적과 충돌하면 피해 적용
타겟이 있어도 유도되지 않음
```

## 13.4 근접 논타겟 스킬

```txt
타겟 없이 사용 가능
캐릭터 위치와 바라보는 방향 기준
전방 부채꼴, 원형, 짧은 직선 범위 가능
```

## 13.5 범위 지정 스킬

```txt
스킬 키를 누르면 범위 지정 모드 진입
마우스 위치에 원형 범위 미리보기 표시
좌클릭으로 위치 확정
우클릭 또는 ESC로 취소
확정 위치에 경고 표시 생성
경고 시간 후 피해 영역 활성화
```

---

# 14. 스킬 데이터 구조

```ts
type CooldownSource = "wow_tbc" | "prototype_override";
type DurationSource = "wow_tbc" | "prototype_override";
type CastTimeSource = "wow_tbc_half" | "instant" | "prototype_override";

type SkillDefinition = {
  id: string;
  name: string;
  classId: string;
  type: SkillType;

  cooldown: number;
  cooldownSource: CooldownSource;

  globalCooldown: number;
  ignoresGlobalCooldown?: boolean;

  castTime: number;
  originalWowCastTime?: number;
  castTimeSource: CastTimeSource;
  canMoveWhileCasting?: boolean;
  cancelOnMove?: boolean;

  duration?: number;
  durationSource?: DurationSource;
  durationOverride?: number;

  tickInterval?: number;
  tickIntervalSource?: "wow_tbc" | "prototype_override";

  resourceType?: ResourceType;
  resourceCost?: number;
  resourceGain?: number;

  damage?: number;
  damagePerTick?: number;
  healing?: number;

  range?: number;
  radius?: number;
  angle?: number;
  projectileSpeed?: number;
  projectileRadius?: number;

  aimPreview?: {
    enabled: boolean;
    previewType: "line" | "cone" | "circle";
    range: number;
    width?: number;
    radius?: number;
    showBlockedByObstacle: boolean;
  };

  appliesEffectIds?: string[];

  requiredStealth?: boolean;
  breaksStealth?: boolean;

  requiresFacingTarget?: boolean;
  requiresBehindTarget?: boolean;

  requiredTargetHealthPercentBelow?: number;

  description: string;
};
```

---

# 15. 자원 시스템

클래스별로 사용하는 자원이 다르다.

```ts
type ResourceType = "mana" | "energy" | "rage";

type UnitResource = {
  type: ResourceType;
  current: number;
  max: number;
};
```

기본 설정:

```ts
export const CLASS_RESOURCE_CONFIG = {
  mage: {
    type: "mana",
    max: 100,
    startsAt: 100,
  },

  warlock: {
    type: "mana",
    max: 100,
    startsAt: 100,
  },

  rogue: {
    type: "energy",
    max: 100,
    startsAt: 100,
  },

  warrior: {
    type: "rage",
    max: 100,
    startsAt: 0,
  },
};
```

## 15.1 마나

```txt
마법사와 흑마법사는 마나를 사용한다.
최대 마나: 100
시작 마나: 100
10초당 최대 마나의 20% 회복
100 마나 기준 10초당 20 회복
초당 2 회복
주요 스킬 약 6개를 연속 사용 가능하도록 평균 마나 소모량 15~18
```

## 15.2 기력

```txt
도적은 기력을 사용한다.
최대 기력: 100
시작 기력: 100
WoW 도적처럼 2초마다 20씩 회복
초당 평균 회복량 10
기력은 전투 중에도 회복
일반 공격으로 기력을 얻지 않음
도적 스킬은 기력을 소모
```

```ts
export const ENERGY_CONFIG = {
  max: 100,
  startsAt: 100,
  regenAmountPerTick: 20,
  regenTickInterval: 2,
};
```

## 15.3 분노

```txt
전사는 분노를 사용한다.
최대 분노: 100
시작 분노: 0
자연 회복 없음
일반 근접 공격으로 피해를 주면 분노 획득
피해를 받으면 분노 획득
스킬 사용 시 분노 소모
전투가 끝나면 분노가 서서히 감소
돌진 같은 일부 스킬은 분노 생성 가능
```

```ts
export const RAGE_CONFIG = {
  max: 100,
  startsAt: 0,
  rageFromBasicAttackHit: 8,
  rageFromTakingDamageMultiplier: 0.5,
  outOfCombatDecayPerSecond: 5,
};
```

---

# 16. 체력, 데미지, 회복 밸런스

모든 유닛의 기본 체력은 100이다.

```ts
export const BASE_UNIT_STATS = {
  maxHealth: 100,
  moveSpeed: 5.5,
};
```

임시 밸런스 기준:

```txt
기본 체력: 100
일반 공격 스킬 약 10회 적중 시 사망
평균 일반 스킬 데미지: 10
약한 스킬 데미지: 6~8
강한 스킬 데미지: 14~18
마무리 스킬 데미지: 24
DoT 1틱: 3
범위 장판 1틱: 4
```

```ts
export const DAMAGE_PRESETS = {
  weak: 6,
  normal: 10,
  strong: 14,
  burst: 18,
  execute: 24,
  dotTick: 3,
  areaTick: 4,
};
```

체력 자연 회복:

```txt
10초당 최대 체력의 15% 회복
체력 100 기준 10초당 15 회복
초당 1.5 회복
사망한 유닛은 회복하지 않음
```

---

# 17. WoW 기준 쿨다운

각 스킬의 쿨다운은 임의로 정하지 말고 **World of Warcraft: The Burning Crusade 기준값**을 우선 사용한다.

```txt
WoW TBC 원본 스킬 쿨다운을 우선 적용한다.
스킬 랭크가 여러 개일 경우 레벨 70 기준 또는 가장 높은 랭크 값을 사용한다.
논타겟/범위형으로 변경되었더라도 기본 쿨다운은 WoW 값을 유지한다.
WoW에서 별도 쿨다운이 없고 GCD만 있는 스킬은 cooldown: 0으로 둔다.
특성으로 쿨다운이 줄어드는 경우 기본값은 비특성 기준으로 둔다.
밸런스 조정이 필요하면 skillBalance.ts에서 override한다.
```

예시 데이터:

```ts
export const WOW_TBC_COOLDOWNS = {
  mage: {
    arcane_missile: 0,
    fireball: 0,
    frostbolt: 0,
    ice_lance: 0,
    dragons_breath: 20,
    cone_of_cold: 10,
    blizzard: 0,

    blink: 15,
    mana_shield: 0,
    frost_nova: 25,
    polymorph: 0,
  },

  rogue: {
    sinister_strike: 0,
    backstab: 0,
    eviscerate: 0,
    rupture: 0,

    stealth: 10,
    cheap_shot: 0,
    garrote: 0,

    vanish: 300,
    evasion: 300,
    sprint: 300,
  },

  warlock: {
    agony: 0,
    corruption: 0,
    curse_of_agony: 0,

    shadow_bolt: 0,
    immolate: 0,

    rain_of_fire: 0,
    seed_of_corruption: 0,

    life_tap: 0,
    drain_soul: 0,

    undead_insignia: 300,
  },

  warrior: {
    rend: 0,
    overpower: 5,
    execute: 0,
    mortal_strike: 6,

    whirlwind: 10,

    charge: 15,
    pummel: 10,

    last_stand: 480,
  },
};
```

---

# 18. 글로벌 쿨다운

모든 일반 스킬에는 **글로벌 쿨다운 1초**가 적용된다.  
따라서 스킬을 연속으로 즉시 난사할 수 없다.

```ts
export const GLOBAL_COOLDOWN = {
  default: 1,
};
```

규칙:

```txt
대부분의 스킬은 사용 시 글로벌 쿨다운 1초를 발생시킨다.
글로벌 쿨다운 중에는 다른 일반 스킬을 사용할 수 없다.
고유 쿨다운이 0초인 스킬도 글로벌 쿨다운의 영향을 받는다.
고유 쿨다운이 있는 스킬은 고유 쿨다운과 글로벌 쿨다운을 동시에 시작한다.
일부 예외 스킬은 ignoresGlobalCooldown: true로 분리할 수 있다.
```

단축창 UI:

```txt
글로벌 쿨다운 중에는 모든 일반 스킬 슬롯에 1초 쿨다운 오버레이 표시
스킬 자체 쿨다운이 더 길게 남아 있으면 고유 쿨다운을 우선 표시
글로벌 쿨다운은 빠르게 지나가는 회색 또는 반투명 오버레이로 표시
아이템 슬롯은 글로벌 쿨다운과 별도로 아이템 쿨다운 표시
```

---

# 19. 시전 시간과 캐스팅 바

논타겟 스킬도 짧은 시전 시간을 가진다.

WoW 원본 스킬에 시전 시간이 있는 경우, 이 게임에서는 **실제 WoW 시전 시간의 절반**을 사용한다.

```txt
WoW 원본 시전 시간이 있는 스킬:
이 게임에서는 원본 시전 시간 × 0.5

WoW 원본 즉시 시전 스킬:
이 게임에서도 즉시 시전

모든 일반 스킬은 글로벌 쿨다운 1초의 영향을 받는다.
```

예시:

```txt
WoW 화염구 시전 시간이 3.0초라면 이 게임에서는 1.5초
WoW 냉기화살 시전 시간이 2.5초라면 이 게임에서는 1.25초
WoW 어둠의 화살 시전 시간이 3.0초라면 이 게임에서는 1.5초
WoW 제물이 2.0초라면 이 게임에서는 1.0초
즉시 시전 스킬은 castTime: 0
```

캐스팅 바:

```txt
시전 시간이 있는 스킬을 사용할 때 캐스팅 바 표시
스킬 이름 표시
진행률 표시
남은 시간 표시
시전 완료 시 스킬 발동
시전 시간이 있는 대부분의 주문은 이동하면 취소
즉시 시전 스킬은 이동 중 사용 가능
시전이 취소되면 자원을 소모하지 않음
시전 완료 시점에 자원을 소모하고 효과 발생
시전 완료 시점에 타겟, 사거리, 생존 여부를 다시 검증
```

```ts
type CastingState = {
  skillId: string;
  skillName: string;
  elapsed: number;
  duration: number;
  canMoveWhileCasting: boolean;
  cancelOnMove: boolean;
};
```

---

# 20. WoW 기준 지속 시간

스킬의 버프, 디버프, DoT, HoT, CC 지속 시간은 임의로 만들지 말고 **World of Warcraft: The Burning Crusade 기준 지속 시간**을 우선 사용한다.

```txt
WoW TBC 기준 지속 시간을 우선 사용한다.
스킬 랭크가 여러 개일 경우 레벨 70 기준 또는 가장 높은 랭크 값을 사용한다.
특성으로 지속 시간이 변하는 경우 기본값은 비특성 기준으로 둔다.
PvP에서 지속 시간이 감소하는 규칙은 프로토타입에서는 우선 적용하지 않는다.
논타겟으로 변경된 스킬이라도 지속 시간은 원본 WoW 값을 유지한다.
테스트 중 너무 긴 지속 시간은 durationOverride 또는 PvP override로 조정 가능하게 한다.
```

예시:

```ts
export const WOW_TBC_DURATIONS = {
  mage: {
    frostbolt_slow: 9,
    frost_nova_root: 8,
    polymorph: 50,
    cone_of_cold_slow: 8,
    dragons_breath_disorient: 3,
    blizzard_duration: 8,
    mana_shield_duration: 60,
  },

  rogue: {
    stealth_duration: Infinity,
    cheap_shot_stun: 4,
    garrote_silence: 3,
    garrote_dot: 18,
    rupture_dot: 16,
    vanish_duration: 10,
    evasion_duration: 15,
    sprint_duration: 15,
  },

  warlock: {
    corruption_dot: 18,
    curse_of_agony_dot: 24,
    immolate_dot: 15,
    rain_of_fire_duration: 8,
    seed_of_corruption_duration: 18,
    drain_soul_duration: 15,
  },

  warrior: {
    rend_dot: 21,
    mortal_strike_healing_reduction: 10,
    charge_stun: 1,
    last_stand_duration: 20,
  },
};
```

---

# 21. 히트박스 판정

논타겟 투사체와 근접 범위 스킬이 있으므로 히트박스 판정을 반드시 구현한다.

투사체 판정은 **Ravenswatch류 탑뷰 액션 게임**을 벤치마크한다.  
즉, 피할 수 있지만 지나치게 빗나가지 않는 크기로 설정한다.

```ts
export const HITBOX_BALANCE = {
  unitRadius: 0.45,

  playerRadius: 0.45,
  enemyRadius: 0.45,

  projectileRadiusSmall: 0.22,
  projectileRadiusNormal: 0.3,
  projectileRadiusLarge: 0.42,

  meleeRange: 2.2,

  coneShortRange: 4.0,
  coneMediumRange: 5.5,

  areaSmallRadius: 3.0,
  areaNormalRadius: 5.0,
  areaLargeRadius: 6.5,
};
```

## 21.1 투사체

```txt
투사체는 생성 위치, 방향, 속도, 최대 거리, 충돌 반경을 가진다.
투사체는 매 프레임 이동한다.
투사체와 유닛의 원형 히트박스가 겹치면 적중 처리한다.
적중 시 피해와 효과를 적용한다.
기본 투사체는 첫 대상 적중 시 사라진다.
관통 투사체가 필요하면 pierceCount를 따로 둔다.
벽에 충돌하면 기본적으로 사라진다.
```

```ts
type Projectile = {
  id: string;
  ownerId: string;
  skillId: string;
  position: Vector3;
  direction: Vector3;
  speed: number;
  radius: number;
  maxDistance: number;
  traveledDistance: number;
  damage: number;
  effectIds?: string[];
  pierceCount?: number;
};
```

투사체 속도:

```ts
export const PROJECTILE_BALANCE = {
  normalSpeed: 16,
  fastSpeed: 22,
  slowHeavySpeed: 11,

  normalRadius: 0.3,
  largeRadius: 0.42,
};
```

## 21.2 부채꼴 판정

```txt
시전자의 위치를 기준으로 한다.
시전자의 바라보는 방향을 기준으로 한다.
대상이 부채꼴 거리 안에 있어야 한다.
대상이 부채꼴 각도 안에 있어야 한다.
대상의 원형 히트박스와 부채꼴 판정이 겹치면 적중으로 처리한다.
```

```ts
type ConeHitbox = {
  origin: Vector3;
  direction: Vector3;
  range: number;
  angleDegrees: number;
};
```

## 21.3 원형 판정

```txt
중심 위치와 반경을 가진다.
대상의 히트박스 원이 범위 원과 겹치면 적중 처리한다.
범위 장판은 tick마다 판정을 다시 수행한다.
```

```ts
type CircleHitbox = {
  center: Vector3;
  radius: number;
};
```

---

# 22. 논타겟 투사체 예상 경로

논타겟 투사체 스킬은 **League of Legends 방식의 예상 경로 표시**를 제공한다.

```txt
논타겟 스킬 키를 누르거나 누르고 있는 동안,
마우스 방향으로 투사체 예상 경로를 표시한다.

예상 경로는 LOL의 논타겟 스킬샷처럼 직선 라인으로 표시한다.

라인은 다음 정보를 포함한다.

발사 시작 위치
발사 방향
최대 사거리
투사체 폭
충돌 가능한 범위
벽이나 장애물에 막히는 경우 막히는 지점
```

UI 규칙:

```txt
예상 경로는 반투명한 직선형 바닥 표시
투사체 충돌 폭을 실제 히트박스보다 명확하게 보여줌
사거리 끝에는 둥근 끝 표시
사거리 내 유효 경로는 기본 색상
벽이나 장애물에 막히는 지점 이후는 표시하지 않거나 붉게 표시
마우스 방향이 바뀌면 예상 경로도 실시간 회전
스킬 사용 가능/불가능 상태에 따라 색상 변경
```

```ts
type SkillAimPreview = {
  skillId: string;
  type: "line" | "cone" | "circle";
  origin: Vector3;
  direction: Vector3;
  range: number;
  width: number;
  blockedAtDistance?: number;
  isValid: boolean;
};
```

---

# 23. 범위 스킬 경고 시간

범위 스킬은 즉시 피해를 주지 않고, WoW처럼 바닥에 범위가 먼저 표시되는 경고 시간을 가진다.

```txt
스킬 키 입력
→ 범위 지정 모드 진입
→ 마우스 위치에 범위 미리보기 표시
→ 유효 지형 검사
→ 좌클릭 확정
→ 확정 위치에 경고 표시 생성
→ 짧은 경고 시간 후 피해 영역 활성화
→ 지속 시간 동안 tick 피해 적용
→ 지속 시간이 끝나면 영역 제거
```

```ts
export const AREA_WARNING_CONFIG = {
  defaultWarningTime: 0.6,
  fastWarningTime: 0.3,
  slowWarningTime: 1.0,
};
```

---

# 24. 입력 버퍼

글로벌 쿨다운이 1초이므로, 조작감 향상을 위해 **스킬 입력 버퍼**를 구현한다.

```txt
글로벌 쿨다운이 0.15초 이하로 남았을 때 입력된 스킬은 버퍼에 저장한다.
버퍼 유지 시간은 0.2초로 한다.
버퍼된 스킬은 GCD가 끝나는 즉시 실행을 시도한다.
버퍼된 스킬도 자원, 사거리, 타겟, 쿨다운 검사를 다시 수행한다.
새로운 버퍼 입력이 들어오면 기존 버퍼 입력을 덮어쓴다.
버퍼된 스킬이 실행 불가능하면 폐기한다.
```

```ts
export const INPUT_BUFFER_CONFIG = {
  gcdBufferWindow: 0.15,
  bufferDuration: 0.2,
};
```

버퍼 UI:

```txt
버퍼 입력이 발생하면 캐릭터 머리 위에 작은 모래시계 아이콘을 표시한다.
모래시계 아이콘은 버퍼가 유지되는 동안만 표시한다.
버퍼가 실행되거나 만료되면 사라진다.
아이콘은 작고 명확해야 하며 전투 시야를 방해하지 않아야 한다.
아이콘은 캐릭터 머리 위 월드 UI로 표시한다.
```

---

# 25. 스킬 사용 검증 순서

스킬 사용 전 반드시 다음 조건을 검사한다.

```txt
1. 시전자가 살아있는가?
2. 스킬이 존재하는가?
3. 스킬이 현재 클래스에 속하는가?
4. 글로벌 쿨다운 중이 아닌가?
5. 스킬 자체 쿨다운 중이 아닌가?
6. 현재 시전 중인가?
7. 필요한 자원이 충분한가?
8. 타겟 스킬이라면 타겟이 존재하는가?
9. 타겟 스킬이라면 타겟이 살아있는가?
10. 타겟 스킬이라면 사거리 안인가?
11. 근접 스킬이라면 근접 사거리 안인가?
12. 방향 제한 스킬이라면 대상이 전방 각도 안에 있는가?
13. 기습류 스킬이라면 대상 뒤쪽 조건을 만족하는가?
14. 은신 전용 스킬이라면 은신 상태인가?
15. 마무리 스킬이라면 대상 체력 조건을 만족하는가?
16. 범위 스킬이라면 유효한 지형인가?
```

시전 시간이 있는 스킬은 **시전 완료 시점에 조건을 다시 검증**한다.

## 25.1 스킬 사용 상세 흐름

```txt
단축키 입력
  ↓
HotkeyManager
  ↓
ActionBarSystem
  ↓
ActionBarSlot의 assignedAction 확인
  ↓
assignedAction.type === "skill"
  ↓
SkillSystem.useSkill(skillId)
  ↓
skillValidator
  ├─ 생존 여부 검사
  ├─ 클래스 검사
  ├─ 글로벌 쿨다운 검사
  ├─ 스킬 자체 쿨다운 검사
  ├─ 자원 검사
  ├─ 타겟 검사
  ├─ 사거리 검사
  ├─ 방향 조건 검사
  ├─ 은신 조건 검사
  └─ 지형 유효성 검사
  ↓
CastSystem
  ├─ castTime > 0이면 캐스팅 시작
  └─ castTime === 0이면 즉시 실행
  ↓
시전 완료 시점에 skillValidator 재검사
  ↓
ResourceSystem 자원 소모
  ↓
CooldownSystem 쿨다운 시작
  ↓
skillExecutor
  ├─ target 스킬 → CombatSystem
  ├─ melee-target 스킬 → MeleeSystem
  ├─ non-target-projectile 스킬 → ProjectileSystem
  ├─ non-target-cone 스킬 → MeleeSystem / HitboxSystem
  ├─ non-target-circle 스킬 → AreaSystem
  ├─ area-target 스킬 → AreaSystem
  └─ self-buff 스킬 → EffectSystem
  ↓
DamageSystem / HealingSystem / EffectSystem
  ↓
CombatLogSystem 기록
  ↓
FloatingCombatText 생성
  ↓
HUD / ActionBar / BuffDebuffList 갱신
```

---

# 26. 실패 피드백

스킬 사용이 실패하면 이유를 즉시 표시한다.

```txt
대상이 없습니다.
사거리가 너무 멉니다.
기력이 부족합니다.
분노가 부족합니다.
마나가 부족합니다.
아직 사용할 수 없습니다.
시전 중입니다.
이동 중에는 사용할 수 없습니다.
은신 상태에서만 사용할 수 있습니다.
대상의 체력이 너무 높습니다.
아이템이 없습니다.
사망 상태에서는 사용할 수 없습니다.
유효하지 않은 위치입니다.
```

실패 메시지는 다음 위치 중 하나에 표시한다.

```txt
화면 중앙 하단
단축창 위
캐릭터 머리 위 작은 텍스트
전투 로그
```

---

# 27. 회복 아이템

회복 아이템은 **체력 회복 아이템만 존재**한다.  
마나, 기력, 분노를 회복하는 아이템은 만들지 않는다.

플레이어는 게임 시작 시 기본 회복 아이템을 지급받는다.

```txt
1. 지속 회복 물약
- 효과: 10초 동안 최대 체력의 50% 회복
- 체력 100 기준 총 50 회복
- 초당 5 회복
- 지급 수량: 2개

2. 즉시 회복 물약
- 효과: 즉시 최대 체력의 30% 회복
- 체력 100 기준 즉시 30 회복
- 지급 수량: 2개
```

아이템 데이터:

```ts
type ItemDefinition = {
  id: string;
  name: string;
  type: "consumable";
  icon: string;
  cooldown: number;
  stackable: boolean;
  maxStack: number;
  effects: ItemEffect[];
  description: string;
};

type ItemEffect =
  | {
      type: "instant-heal-percent";
      percent: number;
    }
  | {
      type: "heal-over-time-percent";
      percent: number;
      duration: number;
      tickInterval: number;
    };
```

정의:

```ts
export const itemDefinitions: ItemDefinition[] = [
  {
    id: "basic_regeneration_potion",
    name: "기본 재생 물약",
    type: "consumable",
    icon: "potion_red_regen",
    cooldown: 30,
    stackable: true,
    maxStack: 10,
    effects: [
      {
        type: "heal-over-time-percent",
        percent: 0.5,
        duration: 10,
        tickInterval: 1,
      },
    ],
    description: "10초 동안 최대 체력의 50%를 회복합니다.",
  },
  {
    id: "basic_healing_potion",
    name: "기본 치유 물약",
    type: "consumable",
    icon: "potion_red_instant",
    cooldown: 30,
    stackable: true,
    maxStack: 10,
    effects: [
      {
        type: "instant-heal-percent",
        percent: 0.3,
      },
    ],
    description: "즉시 최대 체력의 30%를 회복합니다.",
  },
];
```

초기 인벤토리:

```ts
export const initialInventory = [
  {
    itemId: "basic_regeneration_potion",
    quantity: 2,
  },
  {
    itemId: "basic_healing_potion",
    quantity: 2,
  },
];
```

아이템 사용 흐름:

```txt
단축키 입력 또는 인벤토리 클릭
  ↓
HotkeyManager 또는 Inventory UI
  ↓
ActionBarSystem 또는 InventorySystem
  ↓
ItemSystem.useItem(itemId)
  ↓
아이템 사용 가능 여부 검사
  ├─ 플레이어 생존 여부
  ├─ 아이템 존재 여부
  ├─ 수량 1개 이상 여부
  ├─ 아이템 쿨다운 여부
  └─ 아이템 타입 검사
  ↓
itemExecutor
  ├─ instant-heal-percent → HealingSystem
  └─ heal-over-time-percent → EffectSystem
  ↓
InventorySystem 수량 감소
  ↓
CooldownSystem 아이템 쿨다운 시작
  ↓
CombatLogSystem 기록
  ↓
FloatingCombatText 생성
  ↓
HUD / Inventory / ActionBar 갱신
```

---

# 28. 군중제어와 버프/디버프 규칙

## 28.1 군중제어

```txt
기절은 지속 시간이 끝날 때까지 유지된다.
이동 불가는 이동만 막고 스킬 사용은 허용할 수 있다.
감속은 이동속도만 감소시킨다.
변이는 행동 불능 상태이며 이동, 공격, 스킬 사용을 모두 막는다.
변이 상태의 대상이 피해를 받으면 변이는 해제된다.
은신 상태의 도적이 공격하거나 스킬을 사용하면 은신이 해제된다.
```

## 28.2 중첩 규칙

```txt
같은 시전자와 같은 효과 ID의 DoT는 중첩되지 않고 지속 시간이 갱신된다.
다른 효과 ID의 DoT는 동시에 적용 가능하다.
같은 감속 효과가 여러 개 걸리면 가장 강한 감속만 적용한다.
같은 보호막 효과는 중첩하지 않고 새 효과로 갱신한다.
버프/디버프는 남은 시간을 UI에 표시한다.
```

## 28.3 효과 시스템 흐름

```txt
DamageSystem / SkillExecutor / ItemExecutor
  ↓
EffectSystem.applyEffect
  ↓
효과 중첩 규칙 검사
  ├─ 같은 DoT면 지속 시간 갱신
  ├─ 다른 DoT면 동시 적용
  ├─ 감속은 가장 강한 값만 적용
  ├─ 보호막은 갱신
  └─ 변이는 피해 시 해제
  ↓
Unit.activeEffects 갱신
  ↓
EffectSystem.update(deltaTime)
  ├─ DoT tick
  ├─ HoT tick
  ├─ 버프 지속 시간 감소
  ├─ 디버프 지속 시간 감소
  └─ 만료 처리
  ↓
DamageSystem / HealingSystem
  ↓
BuffDebuffList UI 갱신
  ↓
CombatLogSystem 기록
```

---

# 29. 팀 / 피아 식별

```txt
모든 유닛은 teamId를 가진다.
플레이어와 같은 teamId는 아군, 다른 teamId는 적으로 처리한다.
공격 스킬은 기본적으로 적에게만 적용된다.
회복 아이템과 자기 버프는 자신에게만 적용된다.
범위 공격은 기본적으로 적에게만 피해를 준다.
나중에 friendlyFire 옵션을 추가할 수 있게 한다.
```

---

# 30. UI 구조

UI는 전체적으로 **World of Warcraft와 유사한 스타일**로 만든다.

```txt
판타지 MMORPG 느낌의 프레임
금속/가죽 질감 느낌
어두운 반투명 배경
테두리 있는 아이콘 슬롯
쿨다운 숫자
툴팁
버프/디버프 아이콘
단, 실제 WoW 에셋은 사용하지 않는다.
```

## 30.1 좌상단 플레이어 정보창

```txt
캐릭터 이름
클래스
레벨 또는 임시 레벨
체력바
자원바
자원 종류 표시
버프 아이콘
디버프 아이콘
```

자원바 색상:

```txt
마나: 파란색
기력: 노란색
분노: 빨간색
```

## 30.2 중앙 상단 타겟창

```txt
타겟 이름
타겟 체력바
타겟 자원바가 있다면 표시
타겟 버프/디버프
타겟 거리
타겟 상태
현재 타겟이 없으면 숨김
```

## 30.3 하단 단축창

```txt
하단 중앙 위치
2층 구조
각 슬롯에는 스킬 또는 아이템 배치 가능
스킬과 아이템 모두 드래그 앤 드롭으로 배치 가능
사용 가능한 단축키를 슬롯에 표시
쿨다운 중인 스킬/아이템은 어둡게 오버레이 표시
남은 쿨다운 숫자 표시
자원이 부족하면 슬롯을 흐리게 표시
사거리 밖이면 피드백 표시
마우스 오버 시 툴팁 표시
```

단축키:

```txt
1층: 1, 2, 3, 4, 5, 6, 7, 8, 9, 0
2층: Q, E, R, T, F, G, C, V
```

---

# 31. 창 UI와 단축키

```txt
F1: 캐릭터 창 열기/닫기
F2: 인벤토리 열기/닫기
F3: 스킬창 열기/닫기

I: 인벤토리 열기/닫기
S: 스킬창 열기/닫기

TAB: 타겟 순환
Double TAB: 타겟 해제
ESC: 범위 지정 취소 또는 열린 UI 닫기
우클릭: 범위 지정 취소
좌클릭: 범위 지정 확정
마우스 휠: 카메라 탑뷰/쿼터뷰 전환

F8: 훈련장 패널 열기/닫기
F9: 디버그 히트박스 표시 켜기/끄기
F10: 전투 로그 표시 켜기/끄기
```

주의:

```txt
F 키는 2층 단축창에도 사용된다.
F1, F2, F3은 기능키이며 일반 F 키와 충돌하지 않는다.
UI 입력 중 텍스트 입력창이 열려 있다면 전투 단축키는 비활성화한다.
```

---

# 32. 드래그 앤 드롭

스킬과 아이템은 단축창에 드래그해서 배치할 수 있다.

```txt
스킬창의 스킬 아이콘을 드래그해서 단축창 슬롯에 배치 가능
인벤토리의 아이템 아이콘을 드래그해서 단축창 슬롯에 배치 가능
단축창에 이미 배치된 항목을 다른 슬롯으로 이동 가능
단축창 슬롯끼리 서로 교환 가능
빈 슬롯으로 드래그하면 이동
단축창 밖으로 드래그하면 슬롯에서 제거 가능
```

```ts
type DragPayload =
  | {
      type: "skill";
      skillId: string;
      source: "skillBook" | "actionBar";
      sourceSlotId?: string;
    }
  | {
      type: "item";
      itemId: string;
      source: "inventory" | "actionBar";
      sourceSlotId?: string;
      inventorySlotId?: string;
    };
```

---

# 33. 드래그 가능한 UI 창

다음 UI는 드래그 가능해야 한다.

```txt
좌상단 플레이어 정보창
중앙 상단 타겟 정보창
하단 2층 단축창
캐릭터 창
인벤토리 창
스킬창
전투 로그 패널
훈련장 패널
```

드래그 가능한 UI에는 표시를 둔다.

```txt
창 상단에 작은 손잡이 영역 표시
점무늬 그립 아이콘 표시
마우스 오버 시 cursor: grab
드래그 중 cursor: grabbing
드래그 중 창이 살짝 밝아지거나 테두리 강조
```

UI 위치는 상태로 저장하고 가능하면 localStorage에 보존한다.

```ts
type UIPreferences = {
  frames: Record<string, { x: number; y: number }>;
};
```

---

# 34. 스킬창

스킬창은 보유한 스킬 목록을 보여준다.

```txt
S: 스킬창 열기/닫기
F3: 스킬창 열기/닫기
```

요구사항:

```txt
현재 클래스의 스킬 목록 표시
스킬 아이콘 표시
스킬 이름 표시
스킬 설명 표시
스킬 타입 표시
자원 소모량 표시
쿨다운 표시
사거리 표시
시전 시간 표시
지속 시간 표시
마우스 오버 시 상세 툴팁 표시
스킬 아이콘을 드래그해서 하단 단축창 슬롯에 배치 가능
이미 배치된 스킬도 다른 슬롯으로 이동 가능
```

---

# 35. 인벤토리

```txt
I: 인벤토리 열기/닫기
F2: 인벤토리 열기/닫기
```

요구사항:

```txt
가방 형태의 슬롯 UI
WoW와 유사한 격자형 아이템 슬롯
아이템 아이콘 표시
아이템 수량 표시
마우스 오버 시 툴팁 표시
회복 아이템 사용 가능
아이템을 드래그해서 단축창에 배치 가능
단축창에 배치된 아이템은 단축키로 사용 가능
소모품 사용 시 수량 감소
수량이 0이면 인벤토리와 단축창에서 제거 또는 비활성화
```

---

# 36. 캐릭터 창

```txt
F1: 캐릭터 창 열기/닫기
```

요구사항:

```txt
캐릭터 이름
클래스
레벨 또는 임시 레벨
최대 체력
현재 체력
자원 종류
최대 자원
현재 자원
이동 속도
공격력
주문력
현재 적용 중인 주요 버프
임시 장비 슬롯 UI는 나중에 확장 가능
```

---

# 37. 단축창 자동 배치

프로토타입 시작 시 기본 스킬과 회복 아이템을 단축창에 자동 배치한다.

```txt
1층 단축창에는 주요 공격 스킬 배치
2층 단축창에는 이동기, 생존기, 특수기, 회복 아이템 배치
사용자는 이후 스킬창과 인벤토리에서 드래그하여 배치 변경 가능
```

예시:

```txt
1: 주 공격 스킬
2: 보조 공격 스킬
3: 제어기
4: 범위 스킬
5: 추가 공격 스킬
6: 디버프 스킬
7: 예비 슬롯
8: 예비 슬롯
9: 예비 슬롯
0: 예비 슬롯

Q: 이동기
E: 생존기
R: 특수기
T: 유틸기
F: 클래스 특수기
G: 예비 슬롯
C: 즉시 회복 물약
V: 지속 회복 물약
```

마법사 기본 배치 예시:

```ts
export const DEFAULT_MAGE_ACTION_BAR = {
  layer1: {
    "1": { type: "skill", skillId: "mage_arcane_missile" },
    "2": { type: "skill", skillId: "mage_fireball" },
    "3": { type: "skill", skillId: "mage_frostbolt" },
    "4": { type: "skill", skillId: "mage_ice_lance" },
    "5": { type: "skill", skillId: "mage_blizzard" },
    "6": { type: "skill", skillId: "mage_polymorph" },
    "7": null,
    "8": null,
    "9": null,
    "0": null,
  },

  layer2: {
    "Q": { type: "skill", skillId: "mage_blink" },
    "E": { type: "skill", skillId: "mage_mana_shield" },
    "R": { type: "skill", skillId: "mage_frost_nova" },
    "T": { type: "skill", skillId: "mage_dragon_breath" },
    "F": { type: "skill", skillId: "mage_cone_of_cold" },
    "G": null,
    "C": { type: "item", itemId: "basic_healing_potion" },
    "V": { type: "item", itemId: "basic_regeneration_potion" },
  },
};
```

---

# 38. UI 관계도

```txt
Game State / Zustand Store
  ↓
HUD
  ├─ PlayerFrame
  │   ├─ 체력바
  │   ├─ 자원바
  │   └─ 버프/디버프
  │
  ├─ TargetFrame
  │   ├─ 타겟 이름
  │   ├─ 타겟 체력바
  │   └─ 타겟 버프/디버프
  │
  ├─ ActionBar
  │   ├─ ActionBarSlot
  │   ├─ CooldownOverlay
  │   └─ Tooltip
  │
  ├─ SkillBook
  │   └─ 스킬 드래그 시작
  │
  ├─ Inventory
  │   └─ 아이템 드래그 시작
  │
  ├─ CharacterPanel
  │
  ├─ CombatLogPanel
  │
  └─ TrainingControlPanel
```

드래그 가능한 UI 관계:

```txt
DraggableFrame
  ├─ PlayerFrame
  ├─ TargetFrame
  ├─ ActionBar
  ├─ CharacterPanel
  ├─ Inventory
  ├─ SkillBook
  ├─ CombatLogPanel
  └─ TrainingControlPanel

DragHandle
  ↓
UI 위치 변경
  ↓
uiConfig 기본값 또는 localStorage 저장값 갱신
```

---

# 39. 저장 데이터 관계도

`localStorage`에는 다음 데이터를 저장한다.

```txt
localStorage
  ├─ actionBarLayout
  │   └─ ActionBarSystem에서 사용
  │
  ├─ uiFramePositions
  │   └─ DraggableFrame에서 사용
  │
  ├─ uiVisibilityPreferences
  │   └─ HUD / 각 패널에서 사용
  │
  └─ debugPreferences
      └─ HitboxDebugRenderer / TrainingControlPanel에서 사용
```

저장 규칙:

```txt
단축창 배치가 변경되면 즉시 actionBarLayout 저장
UI 창 위치가 변경되면 uiFramePositions 저장
디버그 표시 상태가 변경되면 debugPreferences 저장
초기화 버튼을 누르면 localStorage 값을 삭제하고 기본값 복원
```

---

# 40. 사거리와 사용 가능 UI

스킬 사용 가능 여부를 UI로 명확히 표시한다.

```txt
타겟 스킬은 사거리 밖이면 단축창 아이콘을 붉게 표시한다.
범위 지정 스킬은 최대 사거리 밖으로 마우스를 이동하면 범위 표시를 붉게 표시한다.
논타겟 스킬은 최대 사거리 또는 투사체 예상 경로를 표시한다.
근접 스킬은 타겟이 근접 사거리 밖이면 사용할 수 없고 실패 메시지를 표시한다.
자원이 부족한 스킬은 단축창 아이콘을 흐리게 표시한다.
쿨다운 중인 스킬은 남은 시간을 숫자로 표시한다.
```

---

# 41. 적 AI

프로토타입에서도 기본 전투 검증을 위해 적 AI를 구현한다.

```ts
type EnemyAIType =
  | "training_dummy"
  | "melee_chaser"
  | "ranged_kiter"
  | "caster";
```

## 41.1 근접 적

```txt
플레이어를 감지한다.
플레이어에게 접근한다.
근접 사거리 안에 들어오면 기본 공격한다.
플레이어가 멀어지면 다시 추격한다.
```

## 41.2 원거리 적

```txt
플레이어를 감지한다.
적정 사거리를 유지한다.
너무 멀면 접근한다.
너무 가까우면 뒤로 물러난다.
사거리 안에서는 원거리 기본 공격 또는 간단한 투사체를 사용한다.
```

## 41.3 캐스터 적

```txt
일정 거리에서 멈춘다.
간단한 시전 스킬을 사용한다.
시전 중에는 캐스팅 바를 표시할 수 있다.
플레이어가 너무 가까우면 짧게 도망가거나 이동한다.
```

## 41.4 훈련 더미

```txt
움직이지 않는다.
공격하지 않는다.
체력과 피격 판정만 가진다.
스킬 테스트용으로 사용한다.
```

---

# 42. 사망, 리스폰, 전투 이탈

## 42.1 유닛 사망 처리

```txt
체력이 0 이하가 되면 사망 상태가 된다.
사망한 유닛은 이동하지 못한다.
사망한 유닛은 스킬을 사용할 수 없다.
사망한 유닛은 기본 공격을 하지 않는다.
사망한 유닛은 타겟팅 대상에서 제외된다.
현재 타겟이 사망하면 타겟을 해제한다.
사망 시 진행 중인 시전은 취소된다.
사망 시 버퍼된 입력은 폐기된다.
```

## 42.2 플레이어 사망

```txt
플레이어가 사망하면 입력을 비활성화한다.
화면 중앙에 사망 UI를 표시한다.
R 키 또는 UI 버튼으로 리스폰할 수 있다.
리스폰 시 체력과 자원은 기본값으로 회복한다.
위치는 시작 위치 또는 안전 위치로 이동한다.
```

## 42.3 적 사망

```txt
적이 사망하면 타겟팅 대상에서 제외된다.
적 사망 애니메이션 또는 색상 변경을 표시한다.
일정 시간 후 사라지거나 리스폰한다.
프로토타입에서는 5초 후 리스폰해도 된다.
```

## 42.4 전투 이탈

```txt
일정 시간 동안 피해를 주거나 받지 않으면 전투 이탈 상태가 된다.
전투 이탈 후 전사의 분노는 서서히 감소한다.
전투 이탈 후에도 체력 자연 회복은 유지한다.
```

---

# 43. 훈련장 모드

전투 테스트를 위해 **훈련장 모드**를 구현한다.

## 43.1 목표

```txt
스킬 데미지 테스트
쿨다운 테스트
시전 시간 테스트
투사체 히트박스 테스트
범위 스킬 판정 테스트
기본 공격 테스트
자원 회복/소모 테스트
버프/디버프 지속 시간 테스트
전투 로그 확인
```

## 43.2 구성

```txt
평평한 테스트 맵
훈련 더미 여러 개
움직이는 더미
근접 적 AI
원거리 적 AI
캐스터 적 AI
벽/장애물 테스트 구역
범위 스킬 테스트 구역
투사체 경로 테스트 구역
```

훈련 더미 종류:

```ts
type TrainingDummyType =
  | "stationary"
  | "moving"
  | "melee_ai"
  | "ranged_ai"
  | "caster_ai"
  | "boss_dummy";
```

## 43.3 편의 기능

```txt
훈련 더미 체력 리셋
플레이어 체력/자원 회복
쿨다운 초기화
전투 로그 초기화
피해량 통계 초기화
더미 생성/삭제
더미 이동 여부 토글
AI 활성/비활성 토글
히트박스 디버그 표시 토글
투사체 예상 경로 표시 토글
```

---

# 44. 피해량 표시와 전투 로그

피해량 표시와 전투 로그를 반드시 구현한다.

## 44.1 플로팅 피해량

```txt
피해 발생 시 대상 머리 위에 플로팅 피해 숫자 표시
치명타가 있다면 더 크게 표시
회복 발생 시 회복 숫자 표시
DoT 피해는 일반 피해보다 작게 표시 가능
피해 숫자는 위로 떠오르며 서서히 사라짐
```

```ts
type FloatingCombatText = {
  id: string;
  unitId: string;
  value: number;
  type: "damage" | "heal" | "miss" | "immune" | "resource";
  createdAt: number;
  duration: number;
};
```

## 44.2 전투 로그

전투 로그는 화면 하단 또는 별도 패널에 표시한다.

기록 항목:

```txt
스킬 사용
기본 공격 적중
피해량
회복량
DoT tick
버프 적용
디버프 적용
버프 만료
디버프 만료
시전 시작
시전 완료
시전 취소
스킬 실패 사유
아이템 사용
사망
리스폰
```

```ts
type CombatLogEventType =
  | "skill_cast_start"
  | "skill_cast_complete"
  | "skill_cast_cancel"
  | "skill_hit"
  | "basic_attack_hit"
  | "damage"
  | "heal"
  | "dot_tick"
  | "buff_apply"
  | "buff_expire"
  | "debuff_apply"
  | "debuff_expire"
  | "item_use"
  | "resource_gain"
  | "resource_spend"
  | "death"
  | "respawn"
  | "error";

type CombatLogEvent = {
  id: string;
  timestamp: number;
  type: CombatLogEventType;
  sourceUnitId?: string;
  targetUnitId?: string;
  skillId?: string;
  itemId?: string;
  effectId?: string;
  amount?: number;
  message: string;
};
```

전투 로그 UI:

```txt
전투 로그 패널은 접거나 펼칠 수 있다.
F10으로 표시/숨김을 전환할 수 있다.
로그는 최신 항목이 아래에 쌓인다.
로그가 너무 많아지면 오래된 항목부터 제거한다.
기본 최대 로그 수는 200개로 한다.
필터 기능을 둘 수 있다.
```

필터:

```txt
전체
피해
회복
자원
스킬
아이템
버프/디버프
시스템
```

## 44.3 피해량 통계

훈련장 모드에서는 피해량 통계를 제공한다.

```txt
총 피해량
초당 피해량, DPS
총 회복량
초당 회복량, HPS
스킬별 피해량
기본 공격 피해량
DoT 피해량
적중 횟수
빗나감 횟수
전투 지속 시간
```

---

# 45. 디버그 모드

개발용 디버그 모드를 구현한다.

```txt
F9로 디버그 모드를 켜고 끈다.
디버그 모드에서는 유닛 히트박스, 투사체 히트박스, 범위 스킬 반경, 부채꼴 판정, 이동 경로를 표시한다.
논타겟 예상 경로와 실제 투사체 경로를 비교할 수 있게 한다.
```

디버그 표시 항목:

```txt
플레이어 히트박스
적 히트박스
투사체 히트박스
투사체 이동 경로
범위 장판 반경
범위 장판 경고 영역
부채꼴 판정
근접 공격 사거리
AI 감지 거리
타겟팅 가능 거리
```

---

# 46. 저장과 초기화

```txt
단축창 배치와 UI 위치는 localStorage에 저장한다.
새로고침 후에도 단축창 배치와 UI 위치가 유지된다.
설정 초기화 버튼을 제공하여 기본 UI 위치와 기본 단축창 배치로 되돌릴 수 있다.
```

초기화 대상:

```txt
단축창 배치
UI 창 위치
UI 표시/숨김 상태
디버그 표시 옵션
전투 로그 패널 위치
훈련장 패널 위치
```

---

# 47. 구현 우선순위

처음부터 모든 기능을 완벽하게 만들지 말고 다음 순서로 구현한다.

## 47.1 1단계: 기본 조작

```txt
3D 바닥 생성
플레이어 캐릭터 생성
WASD 이동
마우스 방향 회전
방향 화살표 표시
카메라 추적
마우스 휠 탑뷰/쿼터뷰 전환
```

## 47.2 2단계: 타겟팅과 적 더미

```txt
적 더미 여러 마리 생성
TAB 타겟 순환
더블 TAB 타겟 해제
타겟 하이라이트
중앙 상단 타겟창 표시
```

## 47.3 3단계: 기본 UI

```txt
좌상단 플레이어 정보창
중앙 상단 타겟창
하단 2층 단축창
쿨다운 오버레이
툴팁
드래그 가능한 UI 프레임
```

## 47.4 4단계: 기본 전투

```txt
기본 공격
타겟 스킬 1개
논타겟 투사체 스킬 1개
근접 논타겟 스킬 1개
범위 지정 스킬 1개
쿨다운 처리
글로벌 쿨다운
피해 처리
자원 소모 처리
```

## 47.5 5단계: 시전/버퍼/피드백

```txt
캐스팅 바
시전 중 이동 취소
입력 버퍼
머리 위 모래시계 아이콘
스킬 실패 메시지
플로팅 피해량
```

## 47.6 6단계: 창 UI

```txt
F1 캐릭터 창
I / F2 인벤토리
S / F3 스킬창
```

## 47.7 7단계: 드래그 앤 드롭

```txt
스킬창 → 단축창 드래그 배치
인벤토리 → 단축창 드래그 배치
단축창 슬롯 이동
단축창 슬롯 교환
UI 창 드래그
localStorage 저장
```

## 47.8 8단계: 아이템 시스템

```txt
지속 회복 물약
즉시 회복 물약
아이템 쿨다운
수량 감소
단축창 아이템 사용
```

## 47.9 9단계: 클래스별 자원

```txt
마법사/흑마법사 마나
도적 기력
전사 분노
```

## 47.10 10단계: 클래스별 스킬 추가

```txt
마법사 전체 스킬
도적 스킬
흑마법사 스킬
전사 스킬
```

## 47.11 11단계: 훈련장/로그/디버그

```txt
훈련장 모드
전투 로그
피해량 통계
F9 히트박스 디버그
F10 전투 로그 패널
```

---

# 48. 프로토타입 완료 기준

아래 조건을 만족하면 1차 프로토타입이 완료된 것으로 본다.

```txt
브라우저에서 실행된다.
3D 바닥과 플레이어, 적 더미가 보인다.
WASD 8방향 이동이 된다.
마우스 방향으로 캐릭터가 회전한다.
방향 화살표가 표시된다.
마우스 휠로 탑뷰/쿼터뷰 전환이 된다.
TAB으로 타겟을 잡고 더블 TAB으로 해제할 수 있다.
타겟창이 중앙 상단에 표시된다.
플레이어 정보창이 좌상단에 표시된다.
하단 단축창이 2층 구조로 표시된다.
단축키로 스킬을 사용할 수 있다.
글로벌 쿨다운 1초가 적용된다.
스킬 쿨다운이 단축창에 표시된다.
논타겟 스킬은 LOL식 예상 경로가 표시된다.
시전 시간이 있는 스킬은 캐스팅 바가 표시된다.
입력 버퍼가 작동하고 머리 위 모래시계가 표시된다.
기본 공격이 자동으로 작동한다.
전사는 기본 공격으로 분노를 얻는다.
도적은 기력이 2초마다 20씩 회복된다.
마법사/흑마법사는 마나가 자연 회복된다.
회복 아이템 2종이 인벤토리에 있다.
회복 아이템을 단축창에 배치하고 사용할 수 있다.
스킬창에서 스킬을 단축창으로 드래그할 수 있다.
인벤토리에서 아이템을 단축창으로 드래그할 수 있다.
UI 창을 드래그할 수 있다.
UI 위치와 단축창 배치가 localStorage에 저장된다.
전투 로그가 표시된다.
플로팅 피해량이 표시된다.
훈련장 모드가 있다.
F9 디버그 모드로 히트박스가 보인다.
```

---

# 49. 최종 개발 지시

위 내용을 기반으로 먼저 전체 프로젝트 구조를 설계하고, 그 다음 실행 가능한 웹 게임 프로토타입 코드를 작성하라.

반드시 지킬 것:

```txt
입력, 카메라, 유닛 상태, 전투, 스킬, 효과, 아이템, 인벤토리, 단축창, UI, 렌더링, AI, 훈련장, 밸런스 데이터를 서로 분리한다.

스킬과 아이템은 하드코딩하지 말고 데이터 기반으로 관리한다.

쿨다운, 시전 시간, 지속 시간은 모두 데이터 파일로 분리한다.
wowTbcCooldowns.ts, wowTbcDurations.ts, wowTbcCastTimes.ts, skillBalance.ts에서 관리하고 스킬 실행 로직에 직접 하드코딩하지 않는다.

각 스킬의 쿨다운은 World of Warcraft: The Burning Crusade 기준값을 따른다.

각 스킬의 지속 시간은 World of Warcraft: The Burning Crusade 기준값을 따른다.

WoW에서 시전 시간이 있는 스킬은 이 게임에서 원본 시전 시간의 절반을 사용한다.

논타겟 투사체 스킬은 League of Legends 방식의 예상 경로 표시를 제공한다.

투사체 판정은 Ravenswatch류 탑뷰 액션 게임을 벤치마크한다.

기본 체력은 100이며, 일반 공격 스킬 약 10회 적중 시 사망하도록 평균 데미지를 10으로 설정한다.

마법사와 흑마법사는 마나를 사용한다.
도적은 기력을 사용한다.
전사는 분노를 사용한다.

체력은 10초당 최대 체력의 15%를 회복한다.
마나는 10초당 최대 마나의 20%를 회복한다.
기력은 2초마다 20씩 회복한다.
분노는 일반 공격과 피격으로 획득하며, 전투 이탈 시 감소한다.

글로벌 쿨다운은 1초다.
글로벌 쿨다운 중에는 스킬 연속 사용이 불가능하다.

입력 버퍼를 구현하고, 버퍼 입력 중 캐릭터 머리 위에 작은 모래시계 아이콘을 표시한다.

범위 스킬은 확정 후 경고 표시를 먼저 보여주고, 짧은 경고 시간이 지난 뒤 피해를 적용한다.

기본 공격은 반드시 구현한다.
기본 공격은 현재 타겟이 사거리 안에 있을 때 자동으로 반복 실행된다.

UI는 WoW와 유사한 스타일로 구성한다.
좌상단에는 플레이어 정보창, 중앙 상단에는 타겟창, 하단에는 2층 단축창을 배치한다.

단축창은 1층 1~0, 2층 Q/E/R/T/F/G/C/V 키를 사용한다.

F1은 캐릭터 창, F2는 인벤토리, F3은 스킬창을 연다.
I로 인벤토리를 열 수 있고, S로 스킬창을 열 수 있다.

스킬창의 스킬과 인벤토리의 아이템은 단축창에 드래그해서 배치할 수 있다.

회복 아이템은 체력 회복 아이템만 존재한다.
기본 지급 아이템은 10초 동안 최대 체력의 50%를 회복하는 지속 회복 물약 2개와, 즉시 최대 체력의 30%를 회복하는 즉시 회복 물약 2개다.
마나, 기력, 분노를 회복하는 아이템은 만들지 않는다.

단축창, 플레이어 정보창, 타겟 정보창, 캐릭터 창, 인벤토리 창, 스킬창, 전투 로그 패널, 훈련장 패널은 드래그 가능해야 한다.

드래그 가능한 UI에는 손잡이 영역, 점무늬 그립, grab 커서 등 사용자가 알 수 있는 드래그 표시를 둔다.

단축창 배치와 UI 위치는 localStorage에 저장한다.

훈련장 모드를 구현한다.
훈련장에서는 정지 더미, 이동 더미, 근접 AI 더미, 원거리 AI 더미, 캐스터 AI 더미, 보스 더미를 테스트할 수 있다.

피해량 표시와 전투 로그를 구현한다.
훈련장에서는 DPS, 스킬별 피해량, 기본 공격 피해량, DoT 피해량, 적중 횟수 등의 통계를 제공한다.

F9 디버그 모드를 구현하여 히트박스, 투사체, 범위, 부채꼴 판정을 시각화한다.

그래픽 리소스는 임시 도형이어도 된다.
하지만 조작감, 전투 판정, UI 피드백, 단축창 사용 흐름, 스킬 사용 흐름은 명확하게 동작해야 한다.
```
