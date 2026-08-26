# LLM 채팅으로 열기 내보내기 방식

## Decisions

- "ChatGPT로 열기"와 "Claude로 열기"는 동일하게 동작한다: 결과(선택된 프롬프트 + Markdown 본문)를 클립보드에 복사한 뒤 해당 서비스의 새 탭을 열고, 사용자가 직접 붙여넣도록 안내한다.
- URL 파라미터를 통한 자동 프리필(예: ChatGPT `?q=`)은 사용하지 않는다.

## Boundaries

- 이 규칙은 "ChatGPT·Claude로 열기" 내보내기 버튼에만 적용된다. "복사하기"·".md 다운로드" 내보내기는 프롬프트를 붙이지 않고 순수 변환 결과만 다룬다.

## Why

Claude.ai는 2025년 10월경 채팅 프리필용 `?q=` URL 파라미터를 제거해 더 이상 지원하지 않는다. ChatGPT는 동일한 파라미터가 비공식적으로 남아 있지만, 긴 웹페이지 본문은 URL 길이 제한을 넘기기 쉬워 그대로 쓰면 잘리거나 실패할 수 있다. 두 버튼을 같은 방식(복사 후 새 탭)으로 통일하면 문서 길이와 무관하게 항상 동작하고, 사용자 경험도 일관된다.

## Reconsider when

- ChatGPT 또는 Claude가 채팅 프리필을 위한 공식 URL 파라미터나 API를 다시 제공할 때.

## Evidence worth preserving

- ChatGPT `?q=` 프리필 확인: https://community.openai.com/t/url-query-param-to-open-chat-with-initial-message/64167
- Claude.ai `?q=` 파라미터가 2025년 10월경 제거되었다는 확인: 검색 결과 요약(2026-08-26 기준), 공식 문서에는 별도 언급 없음.
