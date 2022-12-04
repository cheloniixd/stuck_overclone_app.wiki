# JavaScript Routes

- `/`
  - `Splash`

- `/login`
  - `SessionForm`

- `/signup`
  - `SessionForm`

- `/feed`
  - `QuestionIndex`
    - `QuestionIndexItem`

- `/users/:userId`
  - `ProfileComponent`
  - `UpVoteComponent`
  - `DownVoteComponent`
  - `QuestionIndex`
    - `QuestionIndexItem`
  - `AnswerIndex`
    - `AnswerIndexItem`

- `/questions/new`
  - `QuestionForm`

- `/answers/new`
  - `AnswerForm`

- `/questions/:questionId`
  - `QuestionShow`

- `/answers/:answerId`
  - `AnswerShow`

- `/questions/:questionId/edit`
  - `QuestionForm`

- `/answers/:answerId/edit`
  - `AnswerForm`
