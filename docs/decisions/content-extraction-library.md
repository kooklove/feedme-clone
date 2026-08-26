# Content extraction library

## Decisions

- 웹페이지 본문 추출과 HTML→Markdown 변환은 `defuddle` 라이브러리로 한다. Node.js 환경에서는 `defuddle/node`를 `linkedom`과 함께 사용한다.

## Boundaries

- `Defuddle(document, url, { markdown: true })` 호출로 `title`, `author`, `content`(HTML), `contentMarkdown`(Markdown)를 얻는다.
- 저자 정보가 없는 페이지는 `author`가 비어 있을 수 있다.

## Why

defuddle은 광고·네비게이션·댓글 등 잡음을 제거하고 본문만 추출하면서, 코드 블록·표·링크 구조를 보존하는 Markdown 출력을 기본으로 지원한다. 별도의 DOM 파서(`linkedom`)만 추가하면 Node.js 서버 환경에서 그대로 쓸 수 있어 직접 파서를 구현하는 것보다 신뢰도가 높다.

## Reconsider when

- defuddle이 특정 사이트 구조(SPA, 페이월 등)에서 본문을 제대로 추출하지 못하는 사례가 반복 확인될 때.

## Evidence worth preserving

- https://defuddle.md/docs 확인: npm 패키지명 `defuddle`, Node 사용 예시 `import { Defuddle } from 'defuddle/node'`, `parseHTML`은 `linkedom`에서 가져옴, `markdown: true` 옵션으로 `contentMarkdown` 반환.
