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
    "openIssueCount": 5,
    "closedIssueCount": 3,
    "labelCount": 3,
    "issues": [
        {
            "id": 1,
            "title": "Update Validation Test",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-07-28",
            "issueStatus": "open",
            "milestoneTitle": "마일스톤 타이틀\n",
            "comments": [
                {
                    "id": 4,
                    "author": "juni8453",
                    "image": "Comment image4",
                    "content": "Comment content4",
                    "createdAt": "2022-08-03"
                },
                {
                    "id": 1,
                    "author": "juni8453",
                    "image": "Comment image",
                    "content": "Comment content",
                    "createdAt": "2022-08-03"
                }
            ],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                },
                {
                    "id": 3,
                    "title": "test3",
                    "description": "test3",
                    "backgroundColor": "#345345",
                    "textColor": "#345345"
                },
                {
                    "id": 2,
                    "title": "test2",
                    "description": "test2",
                    "backgroundColor": "#234234",
                    "textColor": "#234234"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                },
                {
                    "id": 2,
                    "title": "test2",
                    "image": "test2"
                }
            ]
        },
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
        },
        {
            "id": 5,
            "title": "issueContent4",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-01",
            "issueStatus": "closed",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "test2",
                    "image": "test2"
                }
            ]
        },
        {
            "id": 6,
            "title": "issueTitle5",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-01",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 7,
            "title": "issueTitle6",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-01",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 8,
            "title": "issueTitle7",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-02",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 9,
            "title": "",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-09",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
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
    "openIssueCount": 5,
    "closedIssueCount": 3,
    "labelCount": 3,
    "issues": [
        {
            "id": 1,
            "title": "Update Validation Test",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-07-28",
            "issueStatus": "open",
            "milestoneTitle": "마일스톤 타이틀\n",
            "comments": [
                {
                    "id": 4,
                    "author": "juni8453",
                    "image": "Comment image4",
                    "content": "Comment content4",
                    "createdAt": "2022-08-03"
                },
                {
                    "id": 1,
                    "author": "juni8453",
                    "image": "Comment image",
                    "content": "Comment content",
                    "createdAt": "2022-08-03"
                }
            ],
            "labels": [
                {
                    "id": 3,
                    "title": "test3",
                    "description": "test3",
                    "backgroundColor": "#345345",
                    "textColor": "#345345"
                },
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                },
                {
                    "id": 2,
                    "title": "test2",
                    "description": "test2",
                    "backgroundColor": "#234234",
                    "textColor": "#234234"
                }
            ],
            "assignees": [
                {
                    "id": 2,
                    "title": "test2",
                    "image": "test2"
                },
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 6,
            "title": "issueTitle5",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-01",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 7,
            "title": "issueTitle6",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-01",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 8,
            "title": "issueTitle7",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-02",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 9,
            "title": "",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-09",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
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
    "openIssueCount": 5,
    "closedIssueCount": 3,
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
        },
        {
            "id": 5,
            "title": "issueContent4",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-01",
            "issueStatus": "closed",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [],
            "assignees": [
                {
                    "id": 2,
                    "title": "test2",
                    "image": "test2"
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
    "openIssueCount": 3,
    "closedIssueCount": 2,
    "labelCount": 3,
    "issues": [
        {
            "id": 1,
            "title": "Update Validation Test",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-07-28",
            "issueStatus": "open",
            "milestoneTitle": "마일스톤 타이틀\n",
            "comments": [
                {
                    "id": 4,
                    "author": "juni8453",
                    "image": "Comment image4",
                    "content": "Comment content4",
                    "createdAt": "2022-08-03"
                },
                {
                    "id": 1,
                    "author": "juni8453",
                    "image": "Comment image",
                    "content": "Comment content",
                    "createdAt": "2022-08-03"
                }
            ],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                },
                {
                    "id": 2,
                    "title": "test2",
                    "description": "test2",
                    "backgroundColor": "#234234",
                    "textColor": "#234234"
                },
                {
                    "id": 3,
                    "title": "test3",
                    "description": "test3",
                    "backgroundColor": "#345345",
                    "textColor": "#345345"
                }
            ],
            "assignees": [
                {
                    "id": 2,
                    "title": "test2",
                    "image": "test2"
                },
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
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
        },
        {
            "id": 8,
            "title": "issueTitle7",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-02",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 9,
            "title": "",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-09",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        }
    ]
}
```

#### 자신이 작성한 이슈 중 닫힌 이슈일 때 Server -> Client Response

> GET `/api/issues/created_by/me?status=close`

```json
{
    "openIssueCount": 3,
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

#### 자신이 작성한 이슈 중 열린 이슈일 때 Server -> Client Response

> GET `/api/issues/created_by/me?status=open`

```json
{
    "openIssueCount": 3,
    "closedIssueCount": 2,
    "labelCount": 3,
    "issues": [
        {
            "id": 1,
            "title": "Update Validation Test",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-07-28",
            "issueStatus": "open",
            "milestoneTitle": "마일스톤 타이틀\n",
            "comments": [
                {
                    "id": 1,
                    "author": "juni8453",
                    "image": "Comment image",
                    "content": "Comment content",
                    "createdAt": "2022-08-03"
                },
                {
                    "id": 4,
                    "author": "juni8453",
                    "image": "Comment image4",
                    "content": "Comment content4",
                    "createdAt": "2022-08-03"
                }
            ],
            "labels": [
                {
                    "id": 2,
                    "title": "test2",
                    "description": "test2",
                    "backgroundColor": "#234234",
                    "textColor": "#234234"
                },
                {
                    "id": 3,
                    "title": "test3",
                    "description": "test3",
                    "backgroundColor": "#345345",
                    "textColor": "#345345"
                },
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                },
                {
                    "id": 2,
                    "title": "test2",
                    "image": "test2"
                }
            ]
        },
        {
            "id": 8,
            "title": "issueTitle7",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-02",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 9,
            "title": "",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-09",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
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
    "openIssueCount": 5,
    "closedIssueCount": 1,
    "labelCount": 3,
    "issues": [
        {
            "id": 1,
            "title": "Update Validation Test",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-07-28",
            "issueStatus": "open",
            "milestoneTitle": "마일스톤 타이틀\n",
            "comments": [
                {
                    "id": 4,
                    "author": "juni8453",
                    "image": "Comment image4",
                    "content": "Comment content4",
                    "createdAt": "2022-08-03"
                },
                {
                    "id": 1,
                    "author": "juni8453",
                    "image": "Comment image",
                    "content": "Comment content",
                    "createdAt": "2022-08-03"
                }
            ],
            "labels": [
                {
                    "id": 2,
                    "title": "test2",
                    "description": "test2",
                    "backgroundColor": "#234234",
                    "textColor": "#234234"
                },
                {
                    "id": 3,
                    "title": "test3",
                    "description": "test3",
                    "backgroundColor": "#345345",
                    "textColor": "#345345"
                },
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                },
                {
                    "id": 2,
                    "title": "test2",
                    "image": "test2"
                }
            ]
        },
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
            "id": 6,
            "title": "issueTitle5",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-01",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 7,
            "title": "issueTitle6",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-01",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 8,
            "title": "issueTitle7",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-02",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 9,
            "title": "",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-09",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        }
    ]
}
```

#### 닫힌 이슈 중 자신에게 할당된 이슈일 때, Server -> Client Response

> GET `/api/issues/assignee_by/me?status=close`

```json
{
    "openIssueCount": 5,
    "closedIssueCount": 1,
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
        }
    ]
}
```

#### 열린 이슈 중 자신에게 할당된 이슈일 때, Server -> Client Response

> GET `/api/issues/managed_by?status=open&id=myID`
> myID: 현재 로그인 되어있는 계정의 아이디

```json
{
  "openIssueCount": "열린 이슈 개수",
  "closedIssueCount": "닫힌 이슈 개수",
  "labelCount": "레이블 개수",
  "milleStoneCount": "마일스톤 개수",
  "issues": [
    {
      "id": 1,
      "title": "이슈 타이틀",
      "content": "Issue content",
      "author": "작성자 아이디",
      "createdAt": "yyyy-mm-dd",
      "labels": [
        {
          "id": 1,
          "title": "레이블 이름",
          "backgroundColor": "배경색",
          "textColor" : "글자색"
        },
        {
          "id": 2,
          "title": "레이블 이름",
          "backgroundColor": "배경색",
          "textColor" : "글자색"
        }
      ],
      "mileStoneTitle": "마일스톤 이름",
      "assignees": [
        {
          "id": 1,
          "image": "담당자 프로필 이미지"
        },
        {
          "id": 2,
          "image": "담당자 프로필 이미지"
        }
      ],
      "image": "이슈 작성자 프로필 이미지",
      "status": "open"
    },
    {
      "id": 3,
      "title": "이슈 타이틀",
      "content": "Issue content",
      "author": "작성자 아이디",
      "createdAt": "yyyy-mm-dd",
      "labels": [
        {
          "id": 1,
          "title": "레이블 이름",
          "backgroundColor": "배경색",
          "textColor" : "글자색"
        },
        {
          "id": 2,
          "title": "레이블 이름",
          "backgroundColor": "배경색",
          "textColor" : "글자색"
        }
      ],
      "mileStoneTitle": "마일스톤 이름",
      "assignees": [
        {
          "id": 1,
          "image": "담당자 프로필 이미지"
        },
        {
          "id": 2,
          "image": "담당자 프로필 이미지"
        }
      ],
      "image": "이슈 작성자 프로필 이미지",
      "status": "open"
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
        },
        {
            "id": 1,
            "title": "Update Validation Test",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-07-28",
            "issueStatus": "open",
            "milestoneTitle": "마일스톤 타이틀\n",
            "comments": [
                {
                    "id": 1,
                    "author": "juni8453",
                    "image": "Comment image",
                    "content": "Comment content",
                    "createdAt": "2022-08-03"
                },
                {
                    "id": 4,
                    "author": "juni8453",
                    "image": "Comment image4",
                    "content": "Comment content4",
                    "createdAt": "2022-08-03"
                }
            ],
            "labels": [
                {
                    "id": 3,
                    "title": "test3",
                    "description": "test3",
                    "backgroundColor": "#345345",
                    "textColor": "#345345"
                },
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                },
                {
                    "id": 2,
                    "title": "test2",
                    "description": "test2",
                    "backgroundColor": "#234234",
                    "textColor": "#234234"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                },
                {
                    "id": 2,
                    "title": "test2",
                    "image": "test2"
                }
            ]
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
    "openIssueCount": 1,
    "closedIssueCount": 2,
    "labelCount": 3,
    "issues": [
        {
            "id": 1,
            "title": "Update Validation Test",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-07-28",
            "issueStatus": "open",
            "milestoneTitle": "마일스톤 타이틀\n",
            "comments": [
                {
                    "id": 4,
                    "author": "juni8453",
                    "image": "Comment image4",
                    "content": "Comment content4",
                    "createdAt": "2022-08-03"
                },
                {
                    "id": 1,
                    "author": "juni8453",
                    "image": "Comment image",
                    "content": "Comment content",
                    "createdAt": "2022-08-03"
                }
            ],
            "labels": [
                {
                    "id": 3,
                    "title": "test3",
                    "description": "test3",
                    "backgroundColor": "#345345",
                    "textColor": "#345345"
                },
                {
                    "id": 2,
                    "title": "test2",
                    "description": "test2",
                    "backgroundColor": "#234234",
                    "textColor": "#234234"
                },
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                },
                {
                    "id": 2,
                    "title": "test2",
                    "image": "test2"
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

> GET `/api/issues?title=이슈타이틀`
- title 로 검색했을 때

```json
{
    "openIssueCount": 3,
    "closedIssueCount": 1,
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
            "id": 6,
            "title": "issueTitle5",
            "author": "000000",
            "createAt": "2022-08-01",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 7,
            "title": "issueTitle6",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-01",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 8,
            "title": "issueTitle7",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-02",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        }
    ]
}
```

#### 이슈 제목으로 검색 시 모든 닫힌 이슈 조회 Server -> Client Response

> GET `api/issues?title=이슈타이틀&status=close`

```json
{
    "openIssueCount": 3,
    "closedIssueCount": 1,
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
        }
    ]
}
```

#### 이슈 제목으로 검색 시 모든 열린 이슈 조회 Server -> Client Response

> GET `/api/issues?title=이슈타이틀&status=open`

```json
{
    "openIssueCount": 3,
    "closedIssueCount": 1,
    "labelCount": 3,
    "issues": [
        {
            "id": 6,
            "title": "issueTitle5",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-01",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 7,
            "title": "issueTitle6",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-01",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
                }
            ]
        },
        {
            "id": 8,
            "title": "issueTitle7",
            "content": "Issue content",
            "author": "000000",
            "createdAt": "2022-08-02",
            "issueStatus": "open",
            "milestoneTitle": " ",
            "comments": [],
            "labels": [
                {
                    "id": 1,
                    "title": "test",
                    "description": "test",
                    "backgroundColor": "#123123",
                    "textColor": "#123123"
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "title": "test",
                    "image": "test"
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
    "milestoneId": 1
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

```json
{
 {
    "id": 1,
    "title": "Update Validation Test",
    "content": "Issue content",
    "author": "000000",
    "commentCount": 2,
    "createdAt": "2022-07-28",
    "issueStatus": "open",
    "milestoneTitle": "마일스톤 타이틀\n",
    "comments": [
        {
            "id": 4,
            "author": "juni8453",
            "image": "Comment image4",
            "content": "Comment content4",
            "createdAt": "2022-08-03"
        },
        {
            "id": 1,
            "author": "juni8453",
            "image": "Comment image",
            "content": "Comment content",
            "createdAt": "2022-08-03"
        }
    ],
    "labels": [
        {
            "id": 2,
            "title": "test2",
            "description": "test2",
            "backgroundColor": "#234234",
            "textColor": "#234234"
        },
        {
            "id": 3,
            "title": "test3",
            "description": "test3",
            "backgroundColor": "#345345",
            "textColor": "#345345"
        },
        {
            "id": 1,
            "title": "test",
            "description": "test",
            "backgroundColor": "#123123",
            "textColor": "#123123"
        }
    ],
    "assignees": [
        {
            "id": 1,
            "title": "test",
            "image": "test"
        },
        {
            "id": 2,
            "title": "test2",
            "image": "test2"
        }
    ]
}

/*
assignees, labels, mileStoneName 빈 값이 Response 될 때도 있다.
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
    "labelCount": 3,
    "labels": [
        {
            "id": 1,
            "title": "test",
            "description": "test",
            "backgroundColor": "#123123",
            "textColor": "#123123"
        },
        {
            "id": 2,
            "title": "test2",
            "description": "test2",
            "backgroundColor": "#234234",
            "textColor": "#234234"
        },
        {
            "id": 3,
            "title": "test3",
            "description": "test3",
            "backgroundColor": "#345345",
            "textColor": "#345345"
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
            "title": "마일스톤 타이틀\n",
            "updatedAt": "2022-07-30",
            "dueDate": "2022-07-31",
            "description": "마일스톤 설명",
            "milestoneStatus": "open"
            "openIssueCount": 1,
            "closedIssueCount": 1,
        },
        {
            "id": 2,
            "title": "마일스톤 제목",
            "startDate": "2022-08-02",
            "endDate": "2022-08-09",
            "description": "마일스톤 설명",
            "milestoneStatus": "open",
            "openIssueCount": 1,
            "closedIssueCount": 1,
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
            "title": "test",
            "image": "test"
        },
        {
            "id": 2,
            "title": "test2",
            "image": "test2"
        }
    ]
}

/*
담당자가 없는 경우 빈 리스트 [] 를 반환한다.
*/
```

</details>