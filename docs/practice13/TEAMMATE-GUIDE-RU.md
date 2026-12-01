# Practice 13 — инструкция для Салтанат (ревьюер PR #3 и автор Issue #2)

Репозиторий: https://github.com/alukaw/smart-campus-room-checker
Мой PR на ревью: https://github.com/alukaw/smart-campus-room-checker/pull/3
Твой issue: https://github.com/alukaw/smart-campus-room-checker/issues/2

Роли в группе:
- **Алуа** — владелец репозитория, автор Issue #1 и PR #3, ревьюер твоего PR.
- **Салтанат** — ревьюер PR #3, автор Issue #2 и своего PR.

Правило: свой PR сам себе не одобряешь и в `main` напрямую не пушишь. GitHub этого и не даст, `main` защищён.

---

## Шаг 0. Принять приглашение (1 минута)

На почту `s_kubiyeva@kbtu.kz` придёт письмо от GitHub «alukaw invited you to collaborate». Нажми **View invitation → Accept**. Можно открыть и напрямую: https://github.com/alukaw/smart-campus-room-checker/invitations

Если почта не привязана к твоему GitHub-аккаунту, приглашение может не дойти. Тогда пришли мне свой ник на GitHub.

---

## Шаг 1. Ревью PR #3 (Task 06), примерно 15 минут

1. Открой PR #3 и прочитай описание и Issue #1 (там критерии приёмки).
2. Вкладка **Checks**: CI должен быть зелёным (tests, type check, lint, build).
3. Вкладка **Files changed**: изменены 2 файла (`src/contract.ts`, `src/contract.test.ts`). Проверь:
   - **Поведение.** 121 → новое сообщение; 0, −5, 1.5 → старое; 120 по-прежнему разрешено. Код ответа везде `INVALID_DURATION`.
   - **Безопасность.** Нет секретов и новых зависимостей, не тронуты `src/data.ts` и логика бронирования.
   - **Читаемость.** Понятны ли названия (`DURATION_TOO_LONG_MESSAGE`, `tooLong`) и текст сообщения.
   - **Регрессии и тесты.** Достаточно ли тестов? Что не покрыто?
4. Оставь **минимум 2 содержательных комментария или вопроса** к конкретным строкам: наведи на строку в Files changed, нажми синий **+** → напиши → **Start a review**. Пиши своими словами о том, что сама заметила. Например, о тексте сообщения, о том, где ещё в коде записано число 120, или о том, каких тестов не хватает.
5. Справа вверху **Review changes** → выбери:
   - **Request changes**, если что-то нужно исправить (с объяснением), или
   - **Approve**, если всё ок (с коротким обоснованием: что проверила).
6. Если я отвечу и что-то поправлю, посмотри ещё раз и поставь **Approve**.
7. Сделай скриншоты своего ревью: комментарии и итоговое решение.

> Мержить PR #3 буду я после твоего одобрения.

---

## Шаг 2. Твой Issue #2: регрессионный тест (после того как PR #3 смержен)

1. Открой Issue #2 → справа **Assignees → assign yourself**.
2. Там же справа **Development → Create a branch**, имя `test/duration-121`, source `main` → **Create branch**.
3. Перейди в ветку `test/duration-121` → файл `src/components/ContractChecker.test.tsx` → карандаш **Edit**. Добавь тест перед тестом `'shows the two A101 bookings read-only…'`. Пример (можно написать по-своему):

```tsx
  it('T5 through the form: duration 121 shows the too-long message (Issue #2)', async () => {
    const user = userEvent.setup();
    await user.type(screen.getByLabelText(/start time/i), '13:30');
    await user.type(screen.getByLabelText(/duration/i), '121');
    await user.click(screen.getByRole('button', { name: 'Check A101' }));
    expect(
      screen.getByText(
        'Invalid input: duration is longer than the 120-minute maximum. Choose 1 to 120 minutes.'
      )
    ).toBeInTheDocument();
    expect(screen.getByText(/INVALID_DURATION/)).toBeInTheDocument();
  });
```

   **Commit changes…** → «Commit directly to the `test/duration-121` branch». Сообщение: `Add UI regression test for 121 minutes (#2)`.

4. Так же отредактируй `src/contract.test.ts` в той же ветке: добавь перед тестом `'parseStartTime: …'`:

```ts
  it('Issue #2: 120 is allowed, 121 gets the too-long message, other invalid durations keep the general message', () => {
    expect(contract('13:30', '120').reasonCode).toBe('AVAILABLE');
    expect(contract('13:30', '121').message).toBe(
      'Invalid input: duration is longer than the 120-minute maximum. Choose 1 to 120 minutes.'
    );
    for (const bad of ['0', '-5', '1.5', '']) {
      expect(contract('13:30', bad).message).toBe(
        'Invalid input: duration must be a whole number from 1 to 120 minutes.'
      );
    }
  });
```

   Сообщение коммита: `Add boundary test for duration messages (#2)`.

   (Оба примера заранее проверены: с исправлением проходят все 82 теста, а на старом сообщении новые тесты падают. Значит, они действительно защищают поведение.)

5. Открой PR: **Compare & pull request**, base `main` ← `test/duration-121`. В описании:
   - `Closes #2`
   - Problem (почему нужен тест), Changed files (2 тестовых файла, продакшен-код не менялся), Test evidence (зелёный CI, сколько тестов), Risks (нет).
6. Справа **Reviewers → alukaw**. Сама не одобряй.
7. Дождись зелёного CI и моего ревью. Ответь на мои комментарии. После моего **Approve** нажми **Squash and merge**, если я не смержу сама.

---

## Шаг 3. Docs PR с отчётом (2 минуты)

Я открою PR только с документацией (`docs/practice13/...`). Проверь, что там нет секретов и изменений кода, и поставь **Approve**.

---

## Шаг 4. Своё письмо преподавателю

Тема: `AI-Driven Software Engineering Practice #14, <Имя Фамилия>, <ID>` (так в шаблоне на слайде 31).
В письме: время и день занятий; участники группы (Алуа Кудайбергенова — автор PR #3; ты — ревьюер PR #3 и автор PR по Issue #2) со ссылками на PR, коммиты и issues; AI-инструмент; ссылка на репозиторий и отчёт; скриншоты твоего ревью и твоего PR. Никаких OneDrive/ZIP/RAR.

Если что-то непонятно, пиши мне.
