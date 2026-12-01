---
title: Tripo MCP로 그림자 길드 활 만들기
description: Claude Code나 Codex에서 Tripo를 연결하고, 활 원화 한 장으로 게임에 쓸 3D 메시를 만들었습니다.
pubDate: 2026-12-01
draft: false
language: ko
translation: en/tripo-mcp-shadow-bow
---

Tripo Studio에 MCP가 생겼습니다. 이제 Claude Code나 Codex에 원화를 주고 3D 메시를 만들어 달라고 할 수 있습니다. Tripo API를 직접 호출하는 코드를 짤 필요가 없습니다. 모델 생성에는 Tripo Studio 계정의 크레딧을 쓰므로 API 크레딧을 따로 구매할 필요가 없습니다.

## 설치와 첫 로그인

Claude Desktop에 “Tripo Studio MCP 설치해 줘”라고 요청하면 됩니다. 처음 연결할 때는 브라우저에서 Tripo Studio 계정으로 한 번 로그인하고 연결을 승인합니다. Codex용 설치 문구도 [Tripo Studio MCP 설정 페이지](https://studio.tripo3d.ai/mcp)에 있습니다.

## 원화에서 3D 메시 만들기

아래는 이번 예제에서 사용할 그림자 길드 활의 측면 원화입니다.

![그림자 길드 활의 측면 원화](../../assets/blog/tripo-mcp-shadow-bow-concept.png)

MCP를 설치한 후에는 원화 파일을 지정하고 Claude Code나 Codex에 “이 활을 3D 메시로 만들어 줘”라고 요청하면 됩니다. 에이전트가 MCP로 이미지를 Tripo에 보내고 완성된 모델을 받아옵니다. 아래는 이 원화 한 장으로 만든 [그림자 길드 활 GLB](/models/blog/shadow-guild-bow/source.glb)를 렌더링한 모습입니다. 프롬프트에서 폴리곤 수를 지정하지 않았더니 삼각형이 9,112개인 메시가 나왔습니다. 게임용 활 하나로는 다소 많은 편입니다.

![Tripo가 생성한 활 메시의 측면 렌더](../../assets/blog/tripo-mcp-shadow-bow-model.png)

## 게임에서 장착한 모습

측면 원화만 보고 생성한 활대는 두께가 약 8.6cm였습니다. 게임용 모델에서는 이를 5cm로 줄이고 손잡이 위치를 기존 활에 맞췄습니다. 아래는 캐릭터가 그림자 길드 활을 장착한 모습입니다.

![눈밭에서 그림자 길드 활을 손에 든 캐릭터와 열린 가방](../../assets/blog/tripo-mcp-shadow-bow-equipped.png)

[이 링크를 눌러 트리포에 가입하시면 할인을 받을 수 있습니다.](https://studio.tripo3d.ai/?utm_source=creator_invite&utm_medium=linkcopy&utm_campaign=referral_landing_page&invite_code=W0EX4I&uid=8878291)

[OpenMMO에서 직접 플레이해 볼 수 있습니다.](https://openmmo.to.nexus)

이 작업에 사용한 프롬프트와 중간 단계 원화 등 제작 자료는 [OpenMMO GitHub 저장소](https://github.com/Julian-adv/OpenMMO)에서 볼 수 있습니다.

[Tripo 공식 카카오톡 오픈채팅방](https://open.kakao.com/o/p9QNacSi)

[Tripo 공식 네이버 카페](https://cafe.naver.com/tripokorea)
