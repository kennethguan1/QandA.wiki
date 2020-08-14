The components are organized as follows:

* `Root`
    * `App`
        * `NavBar`
        * (main component)
        * `Footer`
 
The following routes, defined in App, will render components between NavBar and Footer
* `/`
    * `Splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/feed`
    * `QuestionsIndex`
        * `QuestionIndexItem`
* `/users/:userId`
    * `UserProfile`
    * `QuestionIndex`
        * `QuestionIndexItem`
* `/questions/new`
    * `QuestionForm`
* `/questions/:questionId`
    * `QuestionShow`
        * `AnswerForm`
* `/questions/:questionId/edit`
    * `QuestionForm`
* `/answers/new`
    * `QuestionForm`
* `/answers/:answerId`
    * `AnswerShow`
        * `CommentForm`
* `/questions/:answerId/edit`
    * `AnswerForm`
* `/comments/new`
    * `CommentForm`
* `/comments/:commentId`
    * `CommentShow`
* `/comments/:commentId/edit`
    * `CommentForm`