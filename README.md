# WolfHUD-Custom-by-Shane
You need update to latest [SuperBLT](https://superblt.znix.xyz/)<br>
[SuperBLT](https://superblt.znix.xyz/)를 최신버전으로 업데이트 해야합니다.

## About this
Fixes crashes, updates, add features and changes as mystyle.<br>
이 모드는 기존의 울프허드의 튕김 및 버그 해결, 기능들을 추가하여 업데이트 한 모드 입니다. 또한 복잡한 기존 허드에서 최소한의 필요한 정보만 보여주도록 기본 옵션을 변경하였습니다.

간단하게 사용하고 싶지만 이전 울프허드의 설정이 불어와졌다면, (옵션>모드옵션>울프허드 옵션) 으로 들어가서 *설정 초기화*를 눌러주세요.

<br>
Original mod by Kamikaze94's WolfHUD<br>
https://github.com/Kamikaze94/WolfHUD

<br><br>
Show English [Changelog](https://github.com/Shane1230/WolfHUD-Custom-by-Shane?tab=readme-ov-file#changelog)
## 변경사항

### 7.0.2
- 브리핑룸에서 레이턴시 표시 추가
- 크라임넷 필터 리셋 버튼 삭제
- 크리스마스 테마 하이스트 활동상태 추가
- 해상도 변경 시 주사율 변경 메뉴 추가 (주사율 설정은 전체화면에서만 작동합니다.)
- 게임 첫 로딩 진입 시 현재 설정된 밝기를 강제로 재적용합니다. (재실행 시 기본값으로 초기화되는 문제를 해결하기 위함)
---
### 7.0.1 (Diesel 3.0)
- 64비트 패치 이후 팀원 로드아웃에서 무기 스킨이 제대로 보이지 않던 문제 해결
- 낙찰 활동상태 추가 및 허드리스트 정보 추가
- 레거시 버전 플레이 시 활동상태 추가
- 체력바: 이제 적 체력이 완전히 0이 될때만 빨간색으로 표시합니다
---
### 6.1
- 에셋 구매, 사전계획창 및 프로필 변경 단축키가 브리핑룸 로딩과 여부와 관련하여 발생하던 여러 문제 해결
  > 이로 인해 별도의 파일로 BLT 단에서 작동하던 코드를 울프허드 내부 스크립트로 통합(키설정은 이전과 동일한 'BLT모드 키설정')
- 스팀 활동상태에서 메인메뉴 표시 안함 추가(At the main menu)
  > 브리핑룸 진입시 잠시동안 메인메뉴로 뜨는 문제를 해결하기 위해 옵션 추가.
- 브리핑룸에서 플레이타임이 표시되도록 변경
- 브리핑룸에서 무기 스킨이 제대로 보이지 않던 문제 해결
- 차량과 상호작용할때 간헐적으로 튕기는 문제 해결
- 보조 배치장비 갯수가 제대로 표시되지 않던 문제 해결
- 점사모드 삭제
---
### 6.0
- **버그 수정:** 플레이 타임이 보이지 않던 문제 해결
- **버그 수정:** 일부 차량에서 DrivingHUD 사용시 튕기는 문제 해결
- **버그 수정:** 킬카운터 이후 작동하는 이름 줄이기 작동시 색상 위치가 밀려서 적용되던 문제 해결
- **버그 수정:** 최종 스탯창에서 최다 데미지가 제대로 표시되지 않던 문제 해결
- **버그 수정:** 허드리스트에서 페이저 거리와 방향이 제대로 표시되지 않던 문제 해결
- 스팀 활동상태
  - 커스텀 활동상태 비활성화 옵션, 비공개방 표시 안함 옵션 추가
  - 브리핑룸과 게임중 구분해서 표시
  - 원다운 표시 추가
  - 싱글플레이에서는 플레이어 인원수를 표시하지 않도록 변경
  - 홀드아웃 웨이브 즉시 동기화
  - n일차 하이스트 표시 형식 변경 (ex Framing Frame-Day1, 1/4)
- 단축키
  - 프로필 단축키가 준비완료 후 작동하지 않도록 변경
  - 에셋 모두구매 단축키를 연타해도 사전계획 창이 한번만 열리도록 변경
  - 에셋 재구매가 가능하다면, 사전계획 창이 열리는 대신 에셋 재구매가 실행됩니다.
- 사전계획 구조가 변경되었습니다.(vanillahudplus와 유사한 방식)
  > 에셋 재구매 형식을 이용해 계획을 불러오도록 하여 팀원 수 많큼 투표를 진행합니다. 팀원들은 이후에 언제라도 투표를 변경 할 수 있습니다.<br>
  > 하지만 이 방식을 이용하려면 계획을 새로 저장해야합니다. 오래된 형식이라는 경고 문구가 뜨는 계획은 다시 저장해주세요.
- 모드리스트에서 자신의 모드 목록도 확인 가능하도록 변경
- 더 이상 울프허드에서 존윅 이름을 수정하지 않도록 변경
- 브리핑룸 로드아웃에서 본인 슬롯에 화살표 표시 추가 (ex > 크루치프)
- 탭스탯 팀원 장비보기에서 플레이어 이름에 악명 없이 이름만 표시하도록 변경
- 탭스탯 팀원 스킬 보기 옵션 추가
- 플레이어 허드의 명중률 아이콘이 찌그러지지 않도록 변경
- 플레이어 허드의 이름 줄이기 즉시 동기화
- 스크림 버그 픽스 삭제
- 시민 옮기기의 길찾기 픽스 삭제
---
### 5.0
- **울프허드의 기본 옵션 변경**
  > 대부분의 옵션을 비활성화 하고 간략하게 표시 되도록 함<br>
  > 이 설정을 원할 시 (옵션>모드옵션>울프허드 옵션) 으로 들어가서 *설정 초기화*를 눌러주세요.
- 버그 수정:
  - 허드리스트:
    - 조커 피통이 게스트일 때 제대로 보이지 않던 문제 해결
	- 카피캣 퍽덱의 무적 쿨타임이 제대로 보이지 않던 문제 해결
	- 기습공격(Unseen Strike) 스킬 활성화 중 쿨타임이 동작하는 문제 해결
	- 시카리오 퍽덱의 회피 버프가 합산되게 수정
  - DrivingHUD 이미지 표시 안되던 문제 해결
  - 태그팀 힐이 제대로 작동하지 않던 문제 해결
  - 프로필 변경 메뉴에서 로드아웃이 제대로 보이지 않던 문제 해결
- 허드 리스트 추가:
  - 시카리오 퍽덱의 회피 디버프 추가
  - 활 차지 시간 옵션 추가
  - 근접공격 차지 시간 옵션 추가
  - 재장전 시간 옵션 추가
- 아나키스트 무적 옵션을 아머 손실 무적시간 옵션으로 변경(아나키, 아머러 공통 옵션)
- Contractor Heat 옵션 삭제(기능 삭제됨)
- Fed.NET 이미지 옵션 삭제(기능 삭제됨)
- 한글 번역 추가 및 오타 수정
- 팀원의 빨간 레이저를 비활성화 하는 기능 추가(옵션 설정 가능) (https://modworkshop.net/mod/21990)
- 인게임 버그 픽스 기능 추가:
  - 스크림 버프 픽스 추가 (https://modworkshop.net/mod/41227)
  - 시민 옮기기의 길찾기 픽스 추가 (https://modworkshop.net/mod/23732)
---
### 4.7
- 허드리스트
  - 카피캣 장전 킬 수 추가
  - 카피캣 무적 효과음(퍽덱 쿨타임 종료 효과음) 추가
	> 옵션에서 변경 가능합니다.
  - **버그 수정:** 일렉션데이 1일차를 라우드로 완료시 투표함 부수기 맵에서 키카드를 표시하던 문제 해결.
---
### 4.6
- 허드채팅
  - **버그 수정:** 채팅창을 사용중이지 않을때 사라지지 않던 문제 주정.
- v4.4의 누락된 변경사항 추가
---
### 4.5
- 허드채팅
  - **버그 수정:** 통계창에서 채팅이 사라지던 문제를 해결했습니다.
  - 통계창에서 ESC를 다시 사용할 수 있게 되돌렸습니다.
  - 이제 인게임 채팅창에서 ***Insert*** 키를 사용하여 클립보드 텍스트를 붙여넣을 수 있습니다.
---
### 4.4
- 허드채팅
  - 튕김 문제 해결
- 허드리스트
  - 왼쪽 버프리스트의 *Lv.1* 그리고 *Lv.2* 재머의 텍스트를 이제 빨간색으로 표시합니다.
---
### 4.3
- 로비 코드 보기를 간소화 하였습니다.
- 커뮤니티 장터 바로가기의 튕김을 고쳤습니다.
- 기본 단축키 설정
  - 에셋 모두 구매: **E**
  - 이전 프로필: ***왼쪽** 방향키*
  - 다음 프로필: ***오른쪽** 방향키*
---
### 4.2
- 허드리스트
  - 가방 추가: 국격 횡단 - 브리칭 폭약
  - 가방 추가: 티후아나에서의 아침을 - 유압 프레스
  - 표시 안함: 트랜스포트: 열차 - 3x 카메라
  - (버그픽스) 표시 안함: 국경: 마약제조 - 4x 로마 아머
---
### 4.1
- 허드리스트
  - 이제 Lost Tapes 키카드 표시를 표시 하지 않습니다:
	- 다이아몬드 하이스트 (2x 키카드)
	- 국경: 마약 제조 (6x 키카드)
---
### 4.0
- 허드리스트
  - 이제 Lost Tapes 키카드 표시를 표시 하지 않습니다:
	- 쉐도우 레이드 (2x 키카드)
	- 국경 횡단 (2x 키카드)
  - 정지된 타이머들을 표시하지 않습니다.
    - 드래곤 하이스트: 타임락, C4
    - 산주: 옥상의 도전과제 버튼
---
### 3.0
- 단축키 추가
  > (*ESC- 모드 키설정*) 옵션에서 설정 가능합니다.
  >> 만약 기본 게임 키와 똑같이 설정하고 싶다면, *모드 키설정*을 먼저 한다음 *기본 게임키*를 설정하세요.
  - 에셋 모두 구매 (혹은 사전계획 페이지 열기)
  - 이전 프로필
  - 다음 프로필
    - ***팁:** "R" 키를 눌러 "준비완료"를 할 수 있습니다. (모드없이 가능)*
- 스팀 친구목록 활동 내역 (Rich Presence)
  - 누락된 하이스트 이름 추가.
  - 이제 팀원 수 확인이 가능합니다.
- 허드리스트
  - 더 이상 얻을 수 없는 아이템들을 표시하지 않습니다.
    - 산주 - 2x 아티팩트
    - 빅뱅크 홀드아웃 - 1x 키카드
    - 일렉션데이: 투표함 부수기 - 1x 키카드
  - 적 추가: City of Gold 갱단.
  - 내륙목장: 무기 파츠 우선순위 변경.
  - 비니스 더 마운틴 에서 프로토타입의 잘못된 정보 표시 수정.
 - 허드채팅
	- 방향키를 눌러 3줄을 스크롤 합니다. (기본 1줄)
	> 옵션에서 변경이 가능합니다.
 - 현실 무기 이름 추가.
---
### 2.0
- 데미지 팝업 수정(2배로 보이던 문제)
- 다운횟수 표시와 함께 이전 전의 팀원 도트(dot)를 되돌립니다.
- PocoHud3와 같이 사용했을때 닉네임 색이 안맞던 문제를 수정합니다.
- 버프리스트 추가
  - **리치:** 약병 시간
  - **카피캣:** 무적 지속시간, 헤드샷 체력회복 쿨타임
- 허드리스트 추가
  - **기업 사냥:** 연구문서, 프로토타입 (NEO-2)
  - **국경 횡단:** 청사진, 유니폼
  - **티후아나에서 아침을:** 메달
  - **내륙 목장:** 각 무기 파츠, 편자
  - **백악관:** 사면장
  - **버스 오브 스카이:** 반지 아이콘 변경
---
### 1.2
- LobbyPlayerInfo 모드와 같이 사용했을때 튕기던 문제 해결.
> 대신 로비인포를 사용중이라면 로비인포 설정의 "탭스크린에서 스킬보기" 옵션을 수동으로 꺼야합니다. (더 이상 자동으로 꺼지는걸 지원하지 않습니다.)
---
### 1.1
- 이제 고장났던 기능인 더블우클릭으로 보조장비 장착을 사용할 수 있습니다.
---
### 1.0 (최초 버전)
- 튕김 해결
- 탭 스크린 리뉴얼
- 에셋 모두 구매기능 되돌리기
- 고품질 텍스쳐 기능 삭제 (Fed.net 아이콘)

---
<br>

## Changelog

###
- English translations within the mod will continue to be added, but patch notes will no longer be provided. Please use a translator.
### 5.0
- **Default WolfHUD options changed**
  > Most options are now disabled and simplified by default.<br> 
  > If you want this setup, go to (Options > Mod Options > WolfHUD) Options and click Reset to Default.
- Bug Fixes:
  - HUD List:
    - Fixed an issue where Joker health didn't show properly for clients.
	- Fixed Copycat invincibility cooldown not displaying.
	- Fixed Unseen Strike cooldown running during activation.
	- Fixed Sicario dodge buff not stacking correctly.
  - Fixed DrivingHUD images not displaying.
  - Fixed Tag Team healing not working properly.
  - Fixed loadouts not displaying correctly in the profile switch menu.
- HUD List:
  - Added Sicario dodge defuff.
  - Added bow charge time option.
  - Added melee charge time option.
  - Added reload time option.
- Changed Anarchist invincibility option to armor break invincibility option. (shared with Armorer)
- Removed Contractor Heat option (feature removed)
- Removed Fed.NET image option (feature removed)
- Added feature to disable teammate's red lasers (configurable option) (https://modworkshop.net/mod/21990)
- Added in-game bug fix features:
  - Add Scream Buf Fix (https://modworkshop.net/mod/41227)
  - Add Civillian Follow Fix (https://modworkshop.net/mod/23732)
---
### 4.7
- HUDList
  - Add Copycat reload kill count.
  - Add Copycat Invulnerability effect sound (perkdeck cool over sfx)
	> you can change in option.
  - **Fixed an issue:** Not Discount the Breaking Ballot keycard when D1 is loud.
---
### 4.6
- HUDChat
  - **Fixed an issue:** Did not disappear when out of focus.
- Add missing changelog at v4.4
---
### 4.5
- HUDChat
  - **Fixed an issue:** Unable disappearing chat in Endscreen.
  - Restore ESC key in Endscreeen.
  - Now you can paste text in-game chat using the ***Insert*** key.
---
### 4.4
- HUDChat
  - Fixed crash
- HudList
  - *Lv.1* and *Lv.2* jammer is now show the red color in Left-List
---
### 4.3
- Show LOBBY CODE has been simplified.
- Fixed community market links.
- Set default key binds
  - Buy All Assets: **E**
  - Previous Profile: ***Left** arrow*
  - Next Profile: ***Right** arrow*
---
### 4.2
- HUDList
  - Add bag count: Border Crossing - Breaching Charges
  - Add bag count: Breakfast in Tijuana - Door Breaker
  - Discount: Transport: Train - 3x Camera
  - (Bug fixed) Discount: Border Crystal - 4x Roman armor
---
### 4.1
- HUDList
  - Discount Lost Tapes keycards:
	- Diamond Heist (2x keycard)
	- Border: Crystals (6x keycard)
---
### 4.0
- HUDList
  - Discount Lost Tapes keycards:
	- Shadow Raid (2x keycard)
	- Border Crossing (2x keycard)
  - Hide paused timer
    - Dragon Heist: time lock, C4
    - Mountaim Mater: achievement button on roof
---
### 3.0
- Add keyBind
  > (*ESC- Mod Keybinds*) option to set keybinds.
  >> If you want same key as basic game key, Set *mod-keybinds* first then set your *basic game keybinds*.
  - Buy All Assets (Or open preplanning page)
  - Previous Profile
  - Next Profile
    - ***Tip:** you can press "R" key to "READY". (without mod)*
- Rich Presence (Steam friend list)
  - Add missing heist name.
  - Now show up player count.
- HUDList
  - No longer displays unobtainable items anymore.
    - Mountain Master - 2x Atrifacts
    - Big Bank Holdout - 1x Keycard
    - Election Day: Breaking Ballot - 1x Keycard
  - Add Enemy: City of Gold gangs.
  - Midland Ranch: Change weapon part priority.
  - Fix wrong display of prototype in Beneath the Mountain.
 - HUDChat
	- Press arrow to scroll 3 lines (default is 1)
	> You can change in option.
 - Add Real weapon name.
---
### 2.0
- Fix DamagePopup(show double damage)
- Restoration player dot indicator with down counter.
- Fix name color when using with PocoHud3.
- Add BuffList
  - **Leech:** Ampule time
  - **CopyCat:** Health Invulnerability time, Headshot Health Regen cooldown
- HUDList
  - **Hostile Takeover:** Reserch documents, Prototype (NEO-2)
  - **Border Crossing:** blueprint, uniforms
  - **Breakfast in Tijuana:** medals
  - **Midland Ranch:** Each Weapon parts, horseshoes
  - **White House:** Pardons
  - **Birth of Sky:** Change Ring icon.
- Change default option.
  - CustomHUD = disable
  - HUDChat = Change some value to better.
---
### 1.2
- Fix crash when not using LobbyPlayerInfo mod.
> Instead if you using LPI mod, disable LPI's "SHOW SKILLS IN TAB SCREEN" option yourself. didn't support auto anymore
---
### 1.1
- Now you can use old "double-right-click" to equip secondary deployable.
---
### 1.0 (First version)
- Fix crashes
- Renewal the TabScreen
- Restore "BUY ALL ASSETS" button
- Delete Federal Inventory skin (Fed.net icons)