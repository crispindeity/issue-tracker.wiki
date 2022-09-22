# API 분석

<details>
<summary>📌로그인/회원가입 API</summary>

## 로그인/회원가입 필요 API

- 아이디/비번 로그인 API
- GitHub 로그인 API
- 회원가입 API

### 아이디/비번 로그인 API

#### 로그인 시 Client -> Server Request

> POST `/signin`

```json
{
  "userId": "작성자 아이디",
  "password": "1234"
}
```

### 회원가입 API

#### 회원가입 시 Client -> Server Request

> POST `/signup`

```json
{
  "userId": "작성자 아이디",
  "password": "1234",
  "email": "TestID@gmail.com"
}
```

</details>

<details>
<summary>📌이슈 리스트 API</summary>

## 이슈 리스트 필요 API

- 모든 이슈 리스트 API
- 열린 이슈 리스트 API(default)
- 닫힌 이슈 리스트 API

### 모든 이슈 리스트 API

#### 모든 이슈 리스트 확인 시 Server -> Client Response

> GET `/api/issues`

```json
{
    "openIssueCount": 6,
    "closedIssueCount": 3,
    "issues": [
        {
            "id": 1,
            "title": "검봉 이슈1",
            "author": "78953393",
            "commentCount": 1,
            "content": "검봉 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 1,
                    "author": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4",
                    "content": "안녕하세요 검봉 입니다. 테스트용 댓글 입니다1.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [
                {
                    "id": 2,
                    "title": "🎨 Design",
                    "description": "Styling",
                    "backgroundColor": "#FEF2C0",
                    "textColor": "#0A071B"
                },
                {
                    "id": 1,
                    "title": "✨ Feature",
                    "description": "New features",
                    "backgroundColor": "#a2eeef",
                    "textColor": "#0A071B"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
                }
            ]
        },
        {
            "id": 2,
            "title": "검봉 이슈2",
            "author": "78953393",
            "commentCount": 1,
            "content": "검봉 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 2,
                    "author": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4",
                    "content": "안녕하세요 검봉 입니다. 테스트용 댓글 입니다2.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [
                {
                    "id": 3,
                    "title": "🧊 EPIC",
                    "description": "The largest unit of work",
                    "backgroundColor": "#23026B",
                    "textColor": "#FEFEFE"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
                }
            ]
        },
        {
            "id": 3,
            "title": "검봉 이슈3",
            "author": "78953393",
            "commentCount": 0,
            "content": "검봉 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [],
            "comments": [],
            "labels": [
                {
                    "id": 4,
                    "title": "🔨 Refactor",
                    "description": "Code refactoring",
                    "backgroundColor": "#f29a4e",
                    "textColor": "#0A071B"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
                }
            ]
        },
        {
            "id": 4,
            "title": "밀리 이슈 1",
            "author": "85419343",
            "commentCount": 1,
            "content": "밀리 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 2,
                    "title": "[FE] Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Common Components",
                    "milestoneStatus": "open",
                    "openIssueCount": 2,
                    "closeIssueCount": 0
                }
            ],
            "comments": [
                {
                    "id": 3,
                    "author": "jaypedia",
                    "image": "https://avatars.githubusercontent.com/u/85419343?v=4",
                    "content": "안녕하세요 밀리 입니다. 테스트용 댓글 입니다1.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [
                {
                    "id": 5,
                    "title": "✅ Test",
                    "description": "Testing(storybook, jest...)",
                    "backgroundColor": "#ccffc4",
                    "textColor": "#0A071B"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
                }
            ]
        },
        {
            "id": 5,
            "title": "밀리 이슈 2",
            "author": "85419343",
            "commentCount": 2,
            "content": "밀리 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 2,
                    "title": "[FE] Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Common Components",
                    "milestoneStatus": "open",
                    "openIssueCount": 2,
                    "closeIssueCount": 0
                }
            ],
            "comments": [
                {
                    "id": 5,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                },
                {
                    "id": 4,
                    "author": "jaypedia",
                    "image": "https://avatars.githubusercontent.com/u/85419343?v=4",
                    "content": "안녕하세요 밀리 입니다. 테스트용 댓글 입니다2.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": []
        },
        {
            "id": 6,
            "title": "밀리 이슈 3",
            "author": "85419343",
            "commentCount": 1,
            "content": "밀리 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [],
            "comments": [
                {
                    "id": 6,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": []
        },
        {
            "id": 7,
            "title": "타니 이슈 1",
            "author": "79444040",
            "commentCount": 1,
            "content": "타니 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 7,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        },
        {
            "id": 8,
            "title": "타니 이슈2",
            "author": "79444040",
            "commentCount": 0,
            "content": "타니 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        },
        {
            "id": 9,
            "title": "타니 이슈3",
            "author": "79444040",
            "commentCount": 0,
            "content": "타니 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        }
    ]
}


/*
List 형태로 각 이슈가 담긴다.
모든 이슈가 보이기 때문에 Open, closed 이슈 모두가 담겨야 한다. 
각 이슈 객체는 milestoneTitle, comment 리스트, labels 리스트, assignees 리스트를 가진다.
위의 리스트들과 milestoneTitle 은 비어있을 수도 있다.
만약 비어있다면 milestoneTitle 은 공백 또는 null, 리스트는 빈 값으로 Response 된다.
*/
```

### 열린 이슈 리스트 API(default)

#### 열린 이슈 리스트 확인 시 Server -> Client Response

> GET `/api/issues/{status}`

```json
{
    "openIssueCount": 6,
    "closedIssueCount": 3,
    "issues": [
        {
            "id": 1,
            "title": "검봉 이슈1",
            "author": "78953393",
            "commentCount": 1,
            "content": "검봉 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 1,
                    "author": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4",
                    "content": "안녕하세요 검봉 입니다. 테스트용 댓글 입니다1.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [
                {
                    "id": 2,
                    "title": "🎨 Design",
                    "description": "Styling",
                    "backgroundColor": "#FEF2C0",
                    "textColor": "#0A071B"
                },
                {
                    "id": 1,
                    "title": "✨ Feature",
                    "description": "New features",
                    "backgroundColor": "#a2eeef",
                    "textColor": "#0A071B"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
                }
            ]
        },
        {
            "id": 2,
            "title": "검봉 이슈2",
            "author": "78953393",
            "commentCount": 1,
            "content": "검봉 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 2,
                    "author": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4",
                    "content": "안녕하세요 검봉 입니다. 테스트용 댓글 입니다2.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [
                {
                    "id": 3,
                    "title": "🧊 EPIC",
                    "description": "The largest unit of work",
                    "backgroundColor": "#23026B",
                    "textColor": "#FEFEFE"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
                }
            ]
        },
        {
            "id": 4,
            "title": "밀리 이슈 1",
            "author": "85419343",
            "commentCount": 1,
            "content": "밀리 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 2,
                    "title": "[FE] Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Common Components",
                    "milestoneStatus": "open",
                    "openIssueCount": 2,
                    "closeIssueCount": 0
                }
            ],
            "comments": [
                {
                    "id": 3,
                    "author": "jaypedia",
                    "image": "https://avatars.githubusercontent.com/u/85419343?v=4",
                    "content": "안녕하세요 밀리 입니다. 테스트용 댓글 입니다1.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [
                {
                    "id": 5,
                    "title": "✅ Test",
                    "description": "Testing(storybook, jest...)",
                    "backgroundColor": "#ccffc4",
                    "textColor": "#0A071B"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
                }
            ]
        },
        {
            "id": 5,
            "title": "밀리 이슈 2",
            "author": "85419343",
            "commentCount": 2,
            "content": "밀리 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 2,
                    "title": "[FE] Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Common Components",
                    "milestoneStatus": "open",
                    "openIssueCount": 2,
                    "closeIssueCount": 0
                }
            ],
            "comments": [
                {
                    "id": 5,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                },
                {
                    "id": 4,
                    "author": "jaypedia",
                    "image": "https://avatars.githubusercontent.com/u/85419343?v=4",
                    "content": "안녕하세요 밀리 입니다. 테스트용 댓글 입니다2.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": []
        },
        {
            "id": 7,
            "title": "타니 이슈 1",
            "author": "79444040",
            "commentCount": 1,
            "content": "타니 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 7,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        },
        {
            "id": 9,
            "title": "타니 이슈3",
            "author": "79444040",
            "commentCount": 0,
            "content": "타니 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        }
    ]
}
```

### 닫힌 이슈 리스트 API

#### 닫힌 이슈 리스트 확인 시 Server -> Client Response

> GET `api/issues/{status}`

```json
{
    "openIssueCount": 6,
    "closedIssueCount": 3,
    "issues": [
        {
            "id": 3,
            "title": "검봉 이슈3",
            "author": "78953393",
            "commentCount": 0,
            "content": "검봉 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [],
            "comments": [],
            "labels": [
                {
                    "id": 4,
                    "title": "🔨 Refactor",
                    "description": "Code refactoring",
                    "backgroundColor": "#f29a4e",
                    "textColor": "#0A071B"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
                }
            ]
        },
        {
            "id": 6,
            "title": "밀리 이슈 3",
            "author": "85419343",
            "commentCount": 1,
            "content": "밀리 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [],
            "comments": [
                {
                    "id": 6,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": []
        },
        {
            "id": 8,
            "title": "타니 이슈2",
            "author": "79444040",
            "commentCount": 0,
            "content": "타니 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        }
    ]
}
```

</details>

<details>
<summary>📌이슈 필터 API</summary>

```text
필터는 현재 3가지로 나눌 수 있다.

내가 작성한 이슈, 나에게 할당된 이슈, 내가 댓글을 남긴 이슈


클릭하는 필터는 한번에 하나만 할 수 있도록 한다. 
검색으로 필터링을 할 때, 여러 조건을 걸 수 있도록 한다. (각자 Querydsl 공부 후 적용)
```

## 이슈 필터 필요 API

- 내가 작성한 이슈 API
- 자신에게 할당된 이슈 API
- 내가 댓글을 남긴 이슈 API

### 내가 작성한 이슈 API 

#### 자신이 작성한 이슈 중 모든 이슈 조회 Server -> Client Response

> GET `api/issues/created_by/me
```json
{
    "openIssueCount": 2,
    "closedIssueCount": 1,
    "issues": [
        {
            "id": 7,
            "title": "타니 이슈 1",
            "author": "79444040",
            "commentCount": 1,
            "content": "타니 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 7,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        },
        {
            "id": 8,
            "title": "타니 이슈2",
            "author": "79444040",
            "commentCount": 0,
            "content": "타니 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        },
        {
            "id": 9,
            "title": "타니 이슈3",
            "author": "79444040",
            "commentCount": 0,
            "content": "타니 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        }
    ]
}
```

#### 자신이 작성한 이슈 중 닫힌 이슈일 때 Server -> Client Response 

> GET `/api/issues/created_by/me?status=closed`

```json
{
    "openIssueCount": 2,
    "closedIssueCount": 1,
    "issues": [
        {
            "id": 8,
            "title": "타니 이슈2",
            "author": "79444040",
            "commentCount": 0,
            "content": "타니 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        }
    ]
}
```

#### 자신이 작성한 이슈 중 열린 이슈일 때 Server -> Client Response

> GET `/api/issues/created_by/me?status=open`

```json
{
    "openIssueCount": 2,
    "closedIssueCount": 1,
    "issues": [
        {
            "id": 7,
            "title": "타니 이슈 1",
            "author": "79444040",
            "commentCount": 1,
            "content": "타니 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 7,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        },
        {
            "id": 9,
            "title": "타니 이슈3",
            "author": "79444040",
            "commentCount": 0,
            "content": "타니 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        }
    ]
}
```

### 자신에게 할당된 이슈 API

#### 자신에게 할당된 모든 이슈 조회 Server -> Client Response

> GET `/api/issues/assignee_by/me
```json
{
    "openIssueCount": 2,
    "closedIssueCount": 1,
    "issues": [
        {
            "id": 7,
            "title": "타니 이슈 1",
            "author": "79444040",
            "commentCount": 1,
            "content": "타니 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 7,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        },
        {
            "id": 8,
            "title": "타니 이슈2",
            "author": "79444040",
            "commentCount": 0,
            "content": "타니 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        },
        {
            "id": 9,
            "title": "타니 이슈3",
            "author": "79444040",
            "commentCount": 0,
            "content": "타니 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        }
    ]
}
```

#### 닫힌 이슈 중 자신에게 할당된 이슈일 때, Server -> Client Response

> GET `/api/issues/assignee_by/me?status=closed`

```json
{
    "openIssueCount": 2,
    "closedIssueCount": 1,
    "issues": [
        {
            "id": 8,
            "title": "타니 이슈2",
            "author": "79444040",
            "commentCount": 0,
            "content": "타니 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        }
    ]
}
```

#### 열린 이슈 중 자신에게 할당된 이슈일 때, Server -> Client Response

> GET `/api/issues/assignee_by/me?status=open`

```json
{
    "openIssueCount": 2,
    "closedIssueCount": 1,
    "issues": [
        {
            "id": 7,
            "title": "타니 이슈 1",
            "author": "79444040",
            "commentCount": 1,
            "content": "타니 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 7,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        },
        {
            "id": 9,
            "title": "타니 이슈3",
            "author": "79444040",
            "commentCount": 0,
            "content": "타니 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        }
    ]
}
```

### 내가 댓글을 남긴 이슈 API

####
내가 댓글을 남긴 모든 이슈 조회 Server -> Client Response

> GET `/api/issues/commented_by/me
```json
{
    "openIssueCount": 2,
    "closedIssueCount": 1,
    "issues": [
        {
            "id": 5,
            "title": "밀리 이슈 2",
            "author": "85419343",
            "commentCount": 2,
            "content": "밀리 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 2,
                    "title": "[FE] Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Common Components",
                    "milestoneStatus": "open",
                    "openIssueCount": 2,
                    "closeIssueCount": 0
                }
            ],
            "comments": [
                {
                    "id": 4,
                    "author": "jaypedia",
                    "image": "https://avatars.githubusercontent.com/u/85419343?v=4",
                    "content": "안녕하세요 밀리 입니다. 테스트용 댓글 입니다2.",
                    "createdAt": "2022-08-17"
                },
                {
                    "id": 5,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": []
        },
        {
            "id": 7,
            "title": "타니 이슈 1",
            "author": "79444040",
            "commentCount": 1,
            "content": "타니 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 7,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        },
        {
            "id": 6,
            "title": "밀리 이슈 3",
            "author": "85419343",
            "commentCount": 1,
            "content": "밀리 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [],
            "comments": [
                {
                    "id": 6,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": []
        }
    ]
}
```

#### 내가 댓글을 남긴 이슈 중 닫힌 이슈일 때 Server -> Client Response

> GET `/api/issues/commented_by/me?status=closed`

```json
{
    "openIssueCount": 1,
    "closedIssueCount": 2,
    "labelCount": 3,
    "issues": [
        {
            "id": 2,
            "title": "issueTitle2",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-07-28",
            "issueStatus": "closed",
            "milestoneTitle": "마일스톤 타이틀\n",
            "comments": [
                {
                    "id": 2,
                    "author": "juni8453",
                    "image": "Comment image2",
                    "content": "Comment content2",
                    "createdAt": "2022-08-03"
                }
            ],
            "labels": [],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 4,
            "title": "issueContent3",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-07-28",
            "issueStatus": "closed",
            "milestoneTitle": " ",
            "comments": [
                {
                    "id": 3,
                    "author": "juni8453",
                    "image": "Comment image3",
                    "content": "Comment content3",
                    "createdAt": "2022-08-03"
                }
            ],
            "labels": [],
            "assignees": []
        }
    ]
}
```

#### 내가 댓글을 남긴 이슈 중 열린 이슈일 때 Server -> Client Response

> GET `/api/issues/commented_by/me?status=open`

```json
{
    "openIssueCount": 2,
    "closedIssueCount": 1,
    "issues": [
        {
            "id": 5,
            "title": "밀리 이슈 2",
            "author": "85419343",
            "commentCount": 2,
            "content": "밀리 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 2,
                    "title": "[FE] Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Common Components",
                    "milestoneStatus": "open",
                    "openIssueCount": 2,
                    "closeIssueCount": 0
                }
            ],
            "comments": [
                {
                    "id": 4,
                    "author": "jaypedia",
                    "image": "https://avatars.githubusercontent.com/u/85419343?v=4",
                    "content": "안녕하세요 밀리 입니다. 테스트용 댓글 입니다2.",
                    "createdAt": "2022-08-17"
                },
                {
                    "id": 5,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": []
        },
        {
            "id": 7,
            "title": "타니 이슈 1",
            "author": "79444040",
            "commentCount": 1,
            "content": "타니 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 7,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        }
    ]
}

```

</details>


<details>
<summary>📌이슈 검색 API</summary>

## 이슈 검색 필요 API

- 제목 검색 API (클릭이 아닌 직접 제목을 검색해서 필터링 하는 것, 제목을 이슈1 이라고 검색했다고 가정한다.)

### 제목 검색 API

#### 이슈 제목으로 검색 시 해당하는 모든 이슈 조회 Server -> Client Response

> GET `/api/issues?title=검색하고픈 이슈 타이틀`
- 이슈 로 검색했을 때

```json
{
    "openIssueCount": 6,
    "closedIssueCount": 3,
    "issues": [
        {
            "id": 1,
            "title": "검봉 이슈1",
            "author": "78953393",
            "commentCount": 1,
            "content": "검봉 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 1,
                    "author": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4",
                    "content": "안녕하세요 검봉 입니다. 테스트용 댓글 입니다1.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [
                {
                    "id": 1,
                    "title": "✨ Feature",
                    "description": "New features",
                    "backgroundColor": "#a2eeef",
                    "textColor": "#0A071B"
                },
                {
                    "id": 2,
                    "title": "🎨 Design",
                    "description": "Styling",
                    "backgroundColor": "#FEF2C0",
                    "textColor": "#0A071B"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
                }
            ]
        },
        {
            "id": 2,
            "title": "검봉 이슈2",
            "author": "78953393",
            "commentCount": 1,
            "content": "검봉 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 2,
                    "author": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4",
                    "content": "안녕하세요 검봉 입니다. 테스트용 댓글 입니다2.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [
                {
                    "id": 3,
                    "title": "🧊 EPIC",
                    "description": "The largest unit of work",
                    "backgroundColor": "#23026B",
                    "textColor": "#FEFEFE"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
                }
            ]
        },
        {
            "id": 3,
            "title": "검봉 이슈3",
            "author": "78953393",
            "commentCount": 0,
            "content": "검봉 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [],
            "comments": [],
            "labels": [
                {
                    "id": 4,
                    "title": "🔨 Refactor",
                    "description": "Code refactoring",
                    "backgroundColor": "#f29a4e",
                    "textColor": "#0A071B"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
                }
            ]
        },
        {
            "id": 4,
            "title": "밀리 이슈 1",
            "author": "85419343",
            "commentCount": 1,
            "content": "밀리 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 2,
                    "title": "[FE] Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Common Components",
                    "milestoneStatus": "open",
                    "openIssueCount": 2,
                    "closeIssueCount": 0
                }
            ],
            "comments": [
                {
                    "id": 3,
                    "author": "jaypedia",
                    "image": "https://avatars.githubusercontent.com/u/85419343?v=4",
                    "content": "안녕하세요 밀리 입니다. 테스트용 댓글 입니다1.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [
                {
                    "id": 5,
                    "title": "✅ Test",
                    "description": "Testing(storybook, jest...)",
                    "backgroundColor": "#ccffc4",
                    "textColor": "#0A071B"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
                }
            ]
        },
        {
            "id": 5,
            "title": "밀리 이슈 2",
            "author": "85419343",
            "commentCount": 2,
            "content": "밀리 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 2,
                    "title": "[FE] Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Common Components",
                    "milestoneStatus": "open",
                    "openIssueCount": 2,
                    "closeIssueCount": 0
                }
            ],
            "comments": [
                {
                    "id": 4,
                    "author": "jaypedia",
                    "image": "https://avatars.githubusercontent.com/u/85419343?v=4",
                    "content": "안녕하세요 밀리 입니다. 테스트용 댓글 입니다2.",
                    "createdAt": "2022-08-17"
                },
                {
                    "id": 5,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": []
        },
        {
            "id": 6,
            "title": "밀리 이슈 3",
            "author": "85419343",
            "commentCount": 1,
            "content": "밀리 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [],
            "comments": [
                {
                    "id": 6,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": []
        },
        {
            "id": 7,
            "title": "타니 이슈 1",
            "author": "79444040",
            "commentCount": 1,
            "content": "타니 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 7,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        },
        {
            "id": 8,
            "title": "타니 이슈2",
            "author": "79444040",
            "commentCount": 0,
            "content": "타니 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        },
        {
            "id": 9,
            "title": "타니 이슈3",
            "author": "79444040",
            "commentCount": 0,
            "content": "타니 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        }
    ]
}
```

#### 이슈 제목으로 검색 시 모든 닫힌 이슈 조회 Server -> Client Response

> GET `api/issues?title=이슈타이틀&status=closed`
이슈로 검색 했을때

```json
{
    "openIssueCount": 6,
    "closedIssueCount": 3,
    "issues": [
        {
            "id": 3,
            "title": "검봉 이슈3",
            "author": "78953393",
            "commentCount": 0,
            "content": "검봉 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [],
            "comments": [],
            "labels": [
                {
                    "id": 4,
                    "title": "🔨 Refactor",
                    "description": "Code refactoring",
                    "backgroundColor": "#f29a4e",
                    "textColor": "#0A071B"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
                }
            ]
        },
        {
            "id": 6,
            "title": "밀리 이슈 3",
            "author": "85419343",
            "commentCount": 1,
            "content": "밀리 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [],
            "comments": [
                {
                    "id": 6,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": []
        },
        {
            "id": 8,
            "title": "타니 이슈2",
            "author": "79444040",
            "commentCount": 0,
            "content": "타니 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "closed",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        }
    ]
}
```

#### 이슈 제목으로 검색 시 모든 열린 이슈 조회 Server -> Client Response

> GET `/api/issues?title=이슈타이틀&status=open`
이슈로 검색 했을때

```json
{
    "openIssueCount": 6,
    "closedIssueCount": 3,
    "issues": [
        {
            "id": 1,
            "title": "검봉 이슈1",
            "author": "78953393",
            "commentCount": 1,
            "content": "검봉 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 1,
                    "author": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4",
                    "content": "안녕하세요 검봉 입니다. 테스트용 댓글 입니다1.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [
                {
                    "id": 2,
                    "title": "🎨 Design",
                    "description": "Styling",
                    "backgroundColor": "#FEF2C0",
                    "textColor": "#0A071B"
                },
                {
                    "id": 1,
                    "title": "✨ Feature",
                    "description": "New features",
                    "backgroundColor": "#a2eeef",
                    "textColor": "#0A071B"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
                }
            ]
        },
        {
            "id": 2,
            "title": "검봉 이슈2",
            "author": "78953393",
            "commentCount": 1,
            "content": "검봉 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 2,
                    "author": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4",
                    "content": "안녕하세요 검봉 입니다. 테스트용 댓글 입니다2.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [
                {
                    "id": 3,
                    "title": "🧊 EPIC",
                    "description": "The largest unit of work",
                    "backgroundColor": "#23026B",
                    "textColor": "#FEFEFE"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
                }
            ]
        },
        {
            "id": 4,
            "title": "밀리 이슈 1",
            "author": "85419343",
            "commentCount": 1,
            "content": "밀리 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 2,
                    "title": "[FE] Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Common Components",
                    "milestoneStatus": "open",
                    "openIssueCount": 2,
                    "closeIssueCount": 0
                }
            ],
            "comments": [
                {
                    "id": 3,
                    "author": "jaypedia",
                    "image": "https://avatars.githubusercontent.com/u/85419343?v=4",
                    "content": "안녕하세요 밀리 입니다. 테스트용 댓글 입니다1.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [
                {
                    "id": 5,
                    "title": "✅ Test",
                    "description": "Testing(storybook, jest...)",
                    "backgroundColor": "#ccffc4",
                    "textColor": "#0A071B"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "geombong",
                    "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
                }
            ]
        },
        {
            "id": 5,
            "title": "밀리 이슈 2",
            "author": "85419343",
            "commentCount": 2,
            "content": "밀리 이슈 내용2",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 2,
                    "title": "[FE] Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Common Components",
                    "milestoneStatus": "open",
                    "openIssueCount": 2,
                    "closeIssueCount": 0
                }
            ],
            "comments": [
                {
                    "id": 4,
                    "author": "jaypedia",
                    "image": "https://avatars.githubusercontent.com/u/85419343?v=4",
                    "content": "안녕하세요 밀리 입니다. 테스트용 댓글 입니다2.",
                    "createdAt": "2022-08-17"
                },
                {
                    "id": 5,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": []
        },
        {
            "id": 7,
            "title": "타니 이슈 1",
            "author": "79444040",
            "commentCount": 1,
            "content": "타니 이슈 내용1",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [
                {
                    "id": 7,
                    "author": "tany",
                    "image": "https://avatars.githubusercontent.com/u/79444040?v=4",
                    "content": "안녕하세요 타니 입니다. 테스트용 댓글입니다.",
                    "createdAt": "2022-08-17"
                }
            ],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        },
        {
            "id": 9,
            "title": "타니 이슈3",
            "author": "79444040",
            "commentCount": 0,
            "content": "타니 이슈 내용3",
            "createdAt": "2022-08-17",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-08-24",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 4,
                    "closeIssueCount": 1
                }
            ],
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "tany",
                    "image": "null"
                }
            ]
        }
    ]
}
```

</details>

---
> 시간 관계상 보류된 API
<details>
<summary>📌이슈 탭 API</summary>

## 이슈 탭 필요 API

- 레이블 목록 API

> GET `/labels`

- 마일스톤 목록 API

> GET `/milestones`

> Server -> Client 로 Response 하는 JSON 데이터는 위와 동일하다.

</details>

<details>
<summary>📌이슈 상태 수정 API</summary>

## 이슈 상태 수정 필요 API

- 단일선택 이슈 상태 수정 API
- 다중선택 이슈 상태 수정 API

### 단일선택 이슈 상태 수정 API

#### 하나의 이슈 상태를 수정할 때 Client -> Server Request

> POST `api/issues/{id}/{status}
> 이슈의 상태는 현재 상태의 반대를 요청한다. 예를 들어 `open`인 이슈는 `closed`를 보내고, `closed`이슈는 `open`을 보낸다.

```json
{
  "id": "1",
  "status": "closed"
}

/*
현재 1 번 이슈의 상태는 open 상태이기 때문에, 반대 boolean 타입을 Request 한다.
*/
```

### 다중선택 이슈 상태 수정 API

#### 여러 개의 이슈 상태를 수정할 때 Client -> Server Request

> POST `/api/issues/{issueId}/{requestIssueStatus}`
> 이슈의 상태는 현재 상태의 반대를 요청한다. 예를 들어 `open`인 이슈는 `closed`를 보내고, `closed`이슈는 `open`을 보낸다.
> 예시: `/issues/1,2,3/open`

```json
{
  "issues": [
    {
      "id": "1",
      "status": "open"
    },
    {
      "id": "2",
      "status": "open"
    },
    {
      "id": "3",
      "status": "open"
    }
  ]
}

/*
리스트 형태로 선택한 이슈의 번호와 원하는 상태를 Request 한다.
현재 1,3 번 이슈는 open 상태라 closed를 Request 한다.
*/
```

</details>

---

<details>
<summary>📌새로운 이슈 작성 API</summary>

## 새로운 이슈 작성 필요 API

- 이슈 작성 API

### 작성 API

#### 이슈 작성 시 Client -> Server Request

> POST `/api/issues`

```json
{
    "title": "Issue Title",
    "content": "Issue Content",
    "assigneeIds" : [
        1
    ],
    "labelIds": [
        1
    ],
    "milestoneIds": [
        1
    ]
}
```

</details>

<details>
<summary>📌이슈 상세 조회 API</summary>

## 이슈 상세 조회 필요 API

- 이슈 상세 페이지 API
- 제목편집 API
- 코멘트 작성 API
- 코멘트 편집 API

### 이슈 상세 페이지 API

#### 이슈 상세 페이지 접속 시, Server -> Client Response

> GET `/api/issues/{id}`
id 를 1로 했을때

```json
{
    "id": 1,
    "title": "검봉 이슈1",
    "author": "78953393",
    "commentCount": 1,
    "content": "검봉 이슈 내용1",
    "createdAt": "2022-08-17",
    "issueStatus": "open",
    "milestones": [
        {
            "id": 1,
            "title": "[BE] New Week 1",
            "dueDate": "2022-08-24",
            "description": "Make API",
            "milestoneStatus": "open",
            "openIssueCount": 4,
            "closeIssueCount": 1
        }
    ],
    "comments": [
        {
            "id": 1,
            "author": "geombong",
            "image": "https://avatars.githubusercontent.com/u/78953393?v=4",
            "content": "안녕하세요 검봉 입니다. 테스트용 댓글 입니다1.",
            "createdAt": "2022-08-17"
        }
    ],
    "labels": [
        {
            "id": 1,
            "title": "✨ Feature",
            "description": "New features",
            "backgroundColor": "#a2eeef",
            "textColor": "#0A071B"
        },
        {
            "id": 2,
            "title": "🎨 Design",
            "description": "Styling",
            "backgroundColor": "#FEF2C0",
            "textColor": "#0A071B"
        }
    ],
    "assignees": [
        {
            "id": 1,
            "title": "geombong",
            "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
        }
    ]
}

/*
assignees, labels, milestiones 는 빈 값이 Response 될 때도 있다.
*/
```

### 제목편집 API

#### 제목 편집 시 Client -> Server Request

> POST `/api/issues/{id}`

```json
{
  "title": "변경할 제목"
}
```

### 코멘트 작성 API

#### 코멘트 작성 시 Client -> Server Request

> POST `/api/comments`

```json
{
  "issueId": 1,
  "content": "댓글 내용"
}
```

### 코멘트 편집 API

#### 코멘트 편집 시 Client -> Server Request

> POST `/api/comments/{id}`

```json
{
  "content": "수정할 댓글 내용"
}
```

</details>

<details>
<summary>📌레이블 API</summary>

## 레이블 필요 API

- 레이블 목록 조회 API
- 레이블 추가 API
- 레이블 편집 API
- 레이블 삭제 API

### 레이블 목록 조회 API

#### 레이블 목록에 접속했을 때, Server -> Client Response

> GET `/api/labels`

```json
{
    "labelCount": 7,
    "labels": [
        {
            "id": 1,
            "title": "✨ Feature",
            "description": "New features",
            "backgroundColor": "#a2eeef",
            "textColor": "#0A071B"
        },
        {
            "id": 2,
            "title": "🎨 Design",
            "description": "Styling",
            "backgroundColor": "#FEF2C0",
            "textColor": "#0A071B"
        },
        {
            "id": 3,
            "title": "🧊 EPIC",
            "description": "The largest unit of work",
            "backgroundColor": "#23026B",
            "textColor": "#FEFEFE"
        },
        {
            "id": 4,
            "title": "🔨 Refactor",
            "description": "Code refactoring",
            "backgroundColor": "#f29a4e",
            "textColor": "#0A071B"
        },
        {
            "id": 5,
            "title": "✅ Test",
            "description": "Testing(storybook, jest...)",
            "backgroundColor": "#ccffc4",
            "textColor": "#0A071B"
        },
        {
            "id": 6,
            "title": "⚙ Setting",
            "description": "Development environment settings",
            "backgroundColor": "#e3dede",
            "textColor": "#0A071B"
        },
        {
            "id": 7,
            "title": "🥰 Accessibility",
            "description": "Web accessibility",
            "backgroundColor": "#facfcf",
            "textColor": "#0A071B"
        }
    ]
}
```

### 레이블 추가 API

#### 레이블 추가 시 Client -> Server Request

> POST `/api/labels`

```json
{
  "title": "레이블 제목",
  "description": "레이블 설명",
  "backgroundColor": "배경색",
  "textColor" : "글자색"
}
```

### 레이블 편집 API

#### 레이블 편집 시 Client -> Server Request

> POST `/api/labels/{id}`

```json
{
  "title": "레이블 제목",
  "description": "레이블 설명",
  "backgroundColor": "배경색",
  "textColor" : "글자색"
}
```

### 레이블 삭제 API

#### 레이블 삭제 시 Client -> Server Request

> DELETE `/api/labels/{id}`

```json
{
  "id": 1
}
```

</details>

<details>
<summary>📌마일스톤 API</summary>

## 마일스톤 필요 API

- 마일스톤 목록 API
- 마일스톤 추가 API
- 마일스톤 편집 API
- 마일스톤 삭제 API

### 마일스톤 목록 API

#### 마일스톤 목록 접속 시 Server -> Client Response

> GET `/api/milestones`

```json
{
    "allMilestoneCount": 2,
    "openMilestoneCount": 2,
    "closeMilestoneCount": 0,
    "milestones": [
        {
            "id": 1,
            "title": "[BE] New Week 1",
            "dueDate": "2022-08-24",
            "description": "Make API",
            "milestoneStatus": "open",
            "openIssueCount": 4,
            "closeIssueCount": 1
        },
        {
            "id": 2,
            "title": "[FE] Week 1",
            "dueDate": "2022-08-24",
            "description": "Common Components",
            "milestoneStatus": "open",
            "openIssueCount": 2,
            "closeIssueCount": 0
        }
    ]
}
```

### 마일스톤 추가 API

#### 마일스톤 추가 시 Client -> Server Request

> POST `/api/milestones`

```json
{
  "title": "[BE] New Week 1",
  "dueDate": "2022-07-20",
  "updatedAt": "2022-07-11",
  "description": 'Make API',
}

```

### 마일스톤 편집 API

#### 마일스톤 편집 시 Client -> Server Request

> POST `/api/milestones/{id}`

```json
{
  "title": "[BE] New Week 1",
  "dueDate": "2022-07-20",
  "updatedAt": "2022-07-11",
  "description": 'Make API',
}
```

### 마일스톤 삭제 API

#### 마일스톤 삭제 시 Client -> Server Request

> DELETE `/api/milestones/{id}`

```json
{
  "id": 1
}
```

</details>

<details>
<summary>📌담당자 API</summary>

## 담당자 필요 API

- 담당자 목록 API

### 담당자 목록 API

#### 담당자 목록 (+ 버튼 클릭) 클릭 시, Sever -> Client Response

> GET `/api/assignees`

```json
{
    "assignees": [
        {
            "id": 1,
            "userId": "geombong",
            "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
        },
        {
            "id": 2,
            "userId": "tany",
            "image": "null"
        }
    ]
}

/*
담당자가 없는 경우 빈 리스트 [] 를 반환한다.
담당자 이미지로 null 값이 들어올 수도 있다.
*/
```

</details>