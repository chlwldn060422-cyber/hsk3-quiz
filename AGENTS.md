# AGENTS.md — HSK 3 Vocabulary Quiz

## Project

Single HTML file (`index.html`) — vanilla JS, no build step, no dependencies. Open in any browser.

## Architecture

- **4 screens** (`.screen`): `screen-home`, `screen-quiz`, `screen-result`, `screen-review`
- **Screen switching**: `showScreen(id)` hides all `.screen`, shows `#id`
- **State**: global `state` object — `questions[]`, `currentIndex`, `wrongWords[]`, `isReviewMode`
- **QuizEngine**: `generateSession(allWords, count)` → questions; `generateReviewSession(wrongWords)` → review questions; `checkAnswer(question, choice)` → bool
- **StorageManager**: wraps `localStorage` key `hsk3_stats` — `load()`, `save()`, `getStats()`, `updateStats(correct, total)`

## Key flow

1. Home → `startQuiz()` generates 20 questions, shows quiz screen
2. Quiz → `handleChoiceClick()` records answer, tracks wrong words; auto-advances on correct; shows "다음 문제 →" on wrong
3. `advanceQuiz()` → calls `finishQuiz()` when all questions done
4. `finishQuiz()` → saves stats only if NOT `isReviewMode`, calls `showScreen('screen-result')` + `renderResult()`
5. Result → shows score card, wrong words list (pills), "오답 복습하기" (hidden if no wrong words), "홈으로 돌아가기"
6. `startReview()` → generates review session from `state.wrongWords`, resets `wrongWords = []`, sets `isReviewMode = true`, shows quiz
7. After review completes → `finishQuiz()` shows simplified result: "복습 완료! X / Y 정답" + "홈으로 돌아가기" only

## Conventions

- Korean UI labels throughout
- Score color: green (`#2DC653`) if ≥ 70%, red (`#E63946`) if < 70%
- Wrong words shown as inline-flex pills with `border-radius: 20px`
- Stats persist on page refresh via `localStorage` key `hsk3_stats`

## Commands

- No dev server needed — open `index.html` directly in browser
- No tests, linter, or typechecker configured
