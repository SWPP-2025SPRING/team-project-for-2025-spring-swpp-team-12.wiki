# 0526 Sprint3 planning

참여: 박세희, 유동훈, 박건형, 강연진


# 지난주 한 내용

박세희 → game manager 작성

유동훈 → 게임 ui → item 인벤토리 PR

박세희: 기능별로 manager 만들어서 사용하면 될듯

passive(passive slot. 획득한 즉시 몇초동안. 시간), active(슬롯, 상호작용 버튼, 사용 횟수), consumable(체력 물약, 스테미나 물약)

박건형 → game manager를 이용할지 말지 고민되어 장애물 상호작용 아직 개발x

강연진 → 아이템 상호작용 필요

아이템의 효과는 아이템별 스크립트(액티브)
패시브 → 아이템 효과 → game manage

# 이번주

모델링 → [meshy.ai](http://meshy.ai) 이용하는 걸로 → 크레딧

유동훈: 한 번 모여서 코딩하는 게 어떨지? (찬성)

장애물 상호작용 구현

아이템 class 구현 → 개별 아이템 상호작용(script) 구현 

적 상호작용 구현(공격 방식)

stage1 맵 만들기 + stage 1 코드

- 맵 만들기(타일 + 장애물 배치 + 아이템 배치): 박건형
- 적, 장애물 상호작용 구현: 박건형
- 개별 아이템 상호작용: 강연진
    - 패시브
        - 일정 시간 동안: 불 데미지 감소 / 장화, 감전 회피 / 자연회복 - 장애물 구현된 뒤에
    - consumable
        - HP회복, 스테미나 회복, 속도 증가
    - 액티브
        - 적 스턴
        - 실드
        - 무적 대쉬(창살 등이 막고 있어도 대쉬 가능)
- 적 공격방식 (heatbox 움직이는 방식): 유동훈
- game manager, interface 등 디자인 패턴 적용: 박세희
- player 상태 효과: 박세희
- tile 무너짐: 박세희

- 아이템 에셋: 조형준
- 허름한 tile → 편집: 강연진
- 맵 상의 object 움직임: 떨어지는 타일, 움직이는 아이템(특정 주기, 일회성 움직임 booltype, position list 따라서 이동). script: 강연진
- 타일 무너지는 거 respawn: 유동훈

stage1 완성 

- 최종검토
- scenemanager
- audiomanager

목요일 17시 30분

강연진: 허름 tile 에셋 오늘 추가, consumable 아이템, 움직이는 item script

박건형: 장애물 상호작용 script, 맵조립

유동훈: 아이템 구조 반영해서 PR