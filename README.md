# Explorer / Researcher 캐릭터 + Mixamo 리타게팅

Mixamo에서 받은 애니메이션을 두 캐릭터에 바로 옮길 수 있게 설정해 둔 **Unreal Engine 5.7** 프로젝트입니다.
IK Rig와 리타게터가 이미 들어 있어서 본 연결 작업을 새로 할 필요가 없습니다.

## 가장 중요한 것: 캐릭터별 짝

캐릭터마다 기준이 되는 Mixamo 캐릭터가 다릅니다. **Mixamo에서 애니메이션을 받기 전에 먼저 확인하세요.**

| 적용할 캐릭터 | Mixamo에서 고를 캐릭터 | 가져올 때 고를 스켈레톤 | 사용할 리타게터 |
|---|---|---|---|
| **Explorer** | **Y Bot** | `Y_Bot_Skeleton` | `Characters/Explorer/RTG_Mixamo_to_Explorer` |
| **Researcher** | **X Bot** | `X_Bot_Skeleton` | `Characters/Resercher/Rig/RTG_Mixamo_to_Researcher` |

두 캐릭터에 같은 동작을 넣으려면 Y Bot용과 X Bot용으로 각각 받으세요.

---

## 1. 내려받기

준비물: Unreal Engine 5.7 (Epic Games Launcher 설치판), [Git](https://git-scm.com/downloads) 최신 버전, [Git LFS](https://git-lfs.com)

```
git lfs install
git clone <저장소 주소>
```

- GitHub의 **Download ZIP은 쓰지 마세요.** 모델 파일 대신 1KB짜리 텍스트 파일이 받아질 수 있습니다.
- `UnrealModelTest/MixamoRetarget.uproject`를 더블클릭하면 열립니다. 처음에는 셰이더 컴파일 때문에 시간이 걸립니다.

## 2. Mixamo에서 애니메이션 받기

1. [mixamo.com](https://www.mixamo.com)의 **Characters** 탭에서 위 표에 맞는 캐릭터(Y Bot 또는 X Bot)를 고릅니다.
2. **Animations** 탭에서 원하는 동작을 고릅니다. 걷기나 달리기처럼 제자리에서 반복할 동작은 **In Place**를 켭니다.
3. **Download**를 누르고 다음과 같이 설정합니다.
   - Format: **FBX Binary (.fbx)**
   - Skin: **Without Skin**
   - Frames per Second: **30**
   - Keyframe Reduction: **none**

## 3. 언리얼로 가져오기

1. Content Browser에서 폴더를 엽니다.
   - Y Bot용: `Characters/Mixamo/Y_Animation`
   - X Bot용: `Characters/Mixamo/X_Animations`
2. 받은 FBX를 끌어다 놓습니다.
3. 가져오기 창에서 다음을 설정하고 **Import**를 누릅니다.
   - **Skeleton**: 위 표의 스켈레톤
   - **Import Only Animations**: 켜기

> 스켈레톤을 비워 두면 새 스켈레톤이 생기고, 리타게터 목록에 애니메이션이 나타나지 않습니다.

## 4. 리타게팅

1. 위 표의 **리타게터**(`RTG_...`)를 더블클릭합니다. 원본과 대상 캐릭터는 이미 지정되어 있습니다.
2. **Asset Browser** 탭에서 방금 가져온 애니메이션을 더블클릭해 미리 봅니다.
3. 애니메이션을 선택하고 **Export Selected Animations**를 누릅니다. 여러 개를 한꺼번에 선택해도 됩니다.
4. 저장할 폴더를 고릅니다.
   - Explorer: `Characters/Explorer/Animations`
   - Researcher: `Characters/Resercher/Animations`

저장된 애니메이션은 일반 Animation Sequence이므로 애님 블루프린트나 몽타주에서 바로 쓸 수 있습니다.

> 처음이라면 들어 있는 `Y_Animation/Fast_Run_Anim`으로 4번만 먼저 해 보세요. 아직 Explorer로 옮기지 않은 동작입니다.

## 5. 캐릭터에서 애니메이션 확인하기

`BP_Explorer`와 `BP_Researcher`는 애니메이션 테스트용입니다. 레벨에 놓고 **Play**를 누르면 지정된 애니메이션이 반복 재생됩니다. 조작이나 이동 기능은 없습니다.

다른 애니메이션으로 바꾸려면:

1. `ABP_Explorer` 또는 `ABP_Researcher`를 열고 **AnimGraph**로 갑니다.
2. **Layered blend per bone**의 **Base Pose**에 연결된 애니메이션 노드(기본은 Walking)를 선택합니다.
3. Details 패널의 **Sequence**를 원하는 애니메이션으로 바꿉니다. 연결되지 않은 채 놓여 있는 노드를 대신 이어도 됩니다.
4. **Compile**을 누릅니다.

눈 깜빡임과 옷·머리카락 흔들림은 어떤 애니메이션에든 함께 적용됩니다.

---

## 다른 언리얼 프로젝트에 적용하기

상황에 맞는 방법을 하나 고르세요.

| 방법 | 이럴 때 |
|---|---|
| **A. Migrate로 추출** (추천) | 필요한 모델이나 애니메이션만 옮길 때 |
| **B. 폴더 통째로 복사** | 두 캐릭터와 리타게팅 설정을 모두 옮길 때 |
| **C. FBX로 추출** | 상대 프로젝트가 Unreal Engine 5.6 이하일 때 |

A와 B는 상대 프로젝트가 5.7 이상이어야 합니다.

### A. Migrate로 필요한 것만 추출하기

1. `MixamoRetarget.uproject`를 열고 Content Browser에서 옮길 에셋을 선택합니다. 여러 개를 함께 선택해도 됩니다.

   | 옮기고 싶은 것 | 선택할 에셋 |
   |---|---|
   | 모델만 | `Explorer` 또는 `Researcher` (Skeletal Mesh) |
   | 애니메이션 | `Animations` 폴더에서 원하는 애니메이션 |
   | 바로 재생되는 캐릭터 | `BP_Explorer` 또는 `BP_Researcher` |
   | Mixamo 리타게팅 설정 | `RTG_Mixamo_to_Explorer` 또는 `RTG_Mixamo_to_Researcher` |

2. 마우스 오른쪽 버튼을 누르고 **Asset Actions > Migrate...**를 선택합니다.
3. 함께 옮겨질 파일 목록을 확인합니다. 스켈레톤, 재질, 텍스처처럼 연결된 에셋은 자동으로 포함됩니다.
4. 상대 프로젝트의 **`Content` 폴더**를 선택합니다. 그 안의 하위 폴더가 아니라 `Content` 자체를 골라야 합니다.
5. `BP_...`나 `ABP_...`를 옮겼다면 아래의 **KawaiiPhysics 플러그인 설치**도 하세요. Migrate는 플러그인을 옮겨 주지 않습니다.

> 선택한 에셋과 연결되지 않은 애니메이션은 따라오지 않습니다. 예를 들어 `BP_Researcher`만 옮기면 `eyelookanim`과 `mouthanim`은 빠지니, 필요하면 함께 선택하세요.

### B. 폴더 통째로 복사하기

1. 언리얼 에디터를 닫습니다.
2. 이 저장소의 `UnrealModelTest/Content/Characters` 안에 있는 `Explorer`, `Resercher`, `Mixamo` 폴더를 상대 프로젝트의 `Content/Characters`에 복사합니다.
3. 아래의 **KawaiiPhysics 플러그인 설치**를 합니다.

### C. FBX로 추출하기 (5.6 이하)

1. **애니메이션 추출:** `MixamoRetarget.uproject`에서 애니메이션을 오른쪽 클릭하고 **Asset Actions > Export...**로 FBX를 저장합니다.
2. **모델 가져오기:** 상대 프로젝트에 `ModelFBX` 폴더의 `Explorer.fbx` 또는 `Researcher.fbx`를 끌어다 놓습니다. **Skeleton**은 비워 둡니다. 텍스처는 FBX 안에 들어 있습니다.
3. **애니메이션 가져오기:** 1번에서 저장한 FBX를 끌어다 놓고, **Skeleton**으로 2번에서 만들어진 스켈레톤을 고릅니다. 메시는 가져오지 않습니다.

FBX로는 리타게터, 블루프린트, 언리얼에서 조정한 재질 설정이 옮겨지지 않습니다. 리타게팅은 이 프로젝트에서 끝낸 뒤 결과 애니메이션만 추출하세요.

### KawaiiPhysics 플러그인 설치

두 캐릭터의 애님 블루프린트가 치마와 머리카락 흔들림에 사용합니다. 모델이나 애니메이션만 옮겼다면 필요 없습니다.

1. 언리얼 에디터를 닫고 `UnrealModelTest/Plugins/KawaiiPhysics` 폴더를 상대 프로젝트의 `Plugins`에 복사합니다. `Plugins` 폴더가 없으면 `.uproject` 파일 옆에 새로 만듭니다.
2. 프로젝트를 열고 **Edit > Plugins**에서 **KawaiiPhysics**가 켜져 있는지 확인합니다.

### 옮긴 뒤 사용하기

- **캐릭터 확인:** `BP_Explorer`나 `BP_Researcher`를 레벨에 놓고 **Play**를 누릅니다.
- **내 캐릭터 블루프린트에 모델 넣기:** **Mesh** 컴포넌트의 **Skeletal Mesh Asset**을 `Explorer`나 `Researcher`로 바꿉니다. **Anim Class**에는 같은 스켈레톤으로 만든 애님 블루프린트를 지정합니다.
- **애니메이션 하나만 재생하기:** **Mesh** 컴포넌트의 **Animation Mode**를 **Use Animation Asset**으로 바꾸고 애니메이션을 고릅니다.
- 애니메이션은 **같은 캐릭터의 스켈레톤에서만** 바로 쓸 수 있습니다. 다른 캐릭터에 쓰려면 그 캐릭터용 리타게터를 따로 만들어야 합니다.

### 주의할 점

- **경로를 똑같이 유지하세요.** 에셋끼리 `/Game/Characters/...` 경로로 연결되어 있어서, 탐색기에서 폴더를 옮기거나 이름을 바꾸면 연결이 끊어집니다. `Resercher`라는 철자도 그대로 두세요. 위치를 바꾸려면 옮긴 뒤 언리얼의 Content Browser 안에서 바꾸세요.
- 같은 이름의 에셋이 이미 있으면 덮어쓰게 될 수 있습니다. 먼저 백업하거나 커밋하세요.
- `ABP_Researcher`는 원래 게임 프로젝트의 이동 기능(C++)을 뺀 테스트용입니다. **이동 기능이 있는 게임 프로젝트로는 `ABP_Researcher`와 `BP_Researcher`를 옮기지 마세요.** 덮어쓰면 걷기·달리기 전환이 사라집니다.

## 들어 있는 것

| 위치 | 내용 |
|---|---|
| `UnrealModelTest/Content/Characters/Explorer` | 캐릭터, IK Rig, 리타게터, `BP_Explorer`, `ABP_Explorer`, 애니메이션(Idle, Walking, 눈 깜빡임) |
| `UnrealModelTest/Content/Characters/Resercher` | 캐릭터, IK Rig, 리타게터, `BP_Researcher`, `ABP_Researcher`, 애니메이션(Idle, Walking, Medium Run, 눈 깜빡임, 시선, 입) |
| `UnrealModelTest/Content/Characters/Mixamo` | X Bot, Y Bot과 각각의 IK Rig, 원본 애니메이션 |
| `UnrealModelTest/Plugins/KawaiiPhysics` | 본 흔들림 플러그인 1.21.0 ([원본 저장소](https://github.com/pafuhana1213/KawaiiPhysics)) |
| `ModelFBX` | 캐릭터와 눈 깜빡임 애니메이션의 원본 FBX. 5.6 이하 프로젝트로 옮길 때 사용합니다. |

## 문제가 생기면

| 증상 | 해결 |
|---|---|
| clone 중 `active post-checkout hook found` 오류 | Git 2.45.1의 문제입니다. Git을 최신 버전으로 업데이트하고 다시 clone하세요. |
| 에셋이 안 열리거나 파일이 1KB 정도로 작음 | LFS 파일을 못 받은 상태입니다. 저장소 폴더에서 `git lfs install`, `git lfs pull`을 차례로 실행하세요. |
| 리타게터의 Asset Browser에 애니메이션이 없음 | 스켈레톤을 잘못 골랐습니다. 가져온 파일을 지우고 표의 스켈레톤으로 다시 가져오세요. |
| 팔이나 몸 비율이 어색함 | X Bot용과 Y Bot용이 바뀌지 않았는지 확인하세요. |
| 캐릭터가 앞으로 나갔다가 제자리로 튕김 | Mixamo에서 **In Place**를 켜고 다시 받으세요. |
| 옮긴 애님 블루프린트에서 KawaiiPhysics 노드 오류가 남 | 플러그인이 없는 상태입니다. 저장하지 말고 에디터를 닫은 뒤 **KawaiiPhysics 플러그인 설치**를 먼저 하세요. |
| KawaiiPhysics를 다시 빌드하겠냐고 물음 | 엔진이 Launcher용 5.7이 아닌 경우입니다. 빌드하려면 Visual Studio의 C++ 도구가 필요합니다. |
