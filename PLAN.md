# 오늘의 투두 — 구현 계획

> 기획: Antigravity CLI (`agy`)

## 요구사항
- 바닐라 HTML/CSS/JS, `index.html` 단일 파일, 외부 라이브러리 없음
- 할 일 추가(Enter/버튼), 완료 체크, 삭제
- 전체·진행중·완료 필터 (`aria-pressed`로 활성 상태 표시)
- `localStorage` 저장 (키: `today_todos_v1`), 손상된 JSON이어도 중단 없이 복구
- 완료율 텍스트와 프로그레스 바 (`role="progressbar"`), 0개일 때 0%
- 모바일 반응형 (최대 너비 560px, 360px에서도 가로 스크롤 없음)
- XSS 방지: `innerHTML` 대신 `createElement` + `textContent`

## 데이터 구조
- Todo: `{ id: string, text: string, completed: boolean, createdAt: number }`
- 상태: `todos: Todo[]`, `currentFilter: 'all' | 'active' | 'completed'`

## 핵심 함수
- `loadTodos` / `saveTodos` / `addTodo` / `toggleTodo` / `deleteTodo`
- `setFilter` / `getFilteredTodos` / `getCompletionStats` / `render`

## 수용 기준
- 공백 입력은 추가되지 않음
- 새로고침 후 목록·완료 상태 복원
- 필터와 무관하게 완료율은 전체 기준으로 즉시 갱신
- HTML 특수문자 입력 시 텍스트로만 표시
