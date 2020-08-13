```javascript

{
  entities: {
    questions: {
      1: {
        id: 1,
        body: "Should I learn javascript or ruby?",
        authorId: 9,
        answererIds: [55],
      },
      2: {
        id: 2,
        body: "What SSD should I buy?",
        authorId: 55,
        answererIds: [],
      },
      3: {
        id: 3,
        body: "What should I do during quarantine?",
        authorId: 55,
        answererIds: [9],
      }
    },
    users: {
      9: {
        id: 9,
        username: "kg9",
        authoredQuestionIds: [1],
        answeredQuestionIds: [3],       
      },
      55: {
        id: 55,
        username: "app55",
        authoredStoryIds: [2, 3],
        answeredQuestionIds: [1], 
      }
    },
    answers: {
        1: {
            id: 1,
            body: "Both",
            answererId: 55
        },
        2: {
            id: 2,
            body: "Self-Enlightenment",
            answererId: 9
        }
    },
    comments: {
        1: {
            id: 1,
            body: "Nahhh, learn assembly",
            commenterId: 55
        },
        2: {
            id: 2,
            body: "Climb a tree",
            commenterId: 9
        }
    },
    topics: {
        1: {
            id: 1,
            name: "Coding",
            questionId: 1
        },
        2: {
            id: 2,
            name: "Boredom",
            questionId: 3
        }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    quesstionForm: ["Question cannot be blank"],
  },
  session: { currentUserId: 55 }
}

```