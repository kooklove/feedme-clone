# Product

## Definition

개발자가 웹페이지 URL을 입력하면 광고·네비게이션 등 잡음 없이 본문만 추출해 깨끗한 Markdown으로 변환해주는 일회성 웹 도구.

## Users and situations

개발자가 기술 문서나 블로그 글을 LLM 컨텍스트로 넣으려 할 때 이 도구를 찾는다.

## Problem and current alternatives

지금은 웹페이지를 그대로 복사해서 LLM 채팅에 붙여넣는다. 이 방식은 광고·네비게이션·댓글 등 본문과 무관한 내용이 섞여 토큰을 낭비하고 LLM을 혼란스럽게 만든다.

## Promised change

잡음 없이 본문만 깔끔하게 담긴 결과를 수정 없이 바로 쓸 수 있게 된다.

## Core loop

URL을 입력하면 서비스가 해당 페이지를 가져와 본문을 추출해 Markdown으로 변환하고, 사용자는 그 결과를 확인한 뒤 LLM에 전달한다. 한 번에 하나의 URL만 처리한다.

## Capabilities and boundaries

- 오직 웹페이지(HTML)만 변환 대상으로 한다. PDF, 이미지 등 다른 문서 형식은 범위 밖이다.
- 로그인이 필요한 페이지(유료 콘텐츠, 사내 문서 등)는 지원하지 않는다.
- 계정이나 변환 이력 관리 기능은 두지 않는다. 매번 새 URL을 입력해 변환하는 일회성 도구다.

## Experience principles

- 코드 블록, 표, 링크 같은 구조가 정확히 보존되어야 한다.

## Success signals

- 변환된 Markdown을 수정 없이 그대로 LLM에 붙여넣어도 될 정도로 깨끗하다.

## Assumptions and unknowns

None identified.
