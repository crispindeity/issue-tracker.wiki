## 🔍 Issue Tracker API 명세

<details>
<summary>📌 Issue API</summary>
<br>
<details>
<summary> 💡 이슈 저장 </summary>

### URL
> `POST` /api/issues

### Method Name
> Long save()

### Request Parameter to Server
> RequestSaveIssueDto.class

### Request Json
```json
{
    "title" : "Save Issue Title",
    "content" : "Save Issue Content",
    "assigneeIds" : [],
    "labelIds" : [],
    "milestoneIds" : []
}
```

### Response Json
```json
1
```

### Exception 
> Title 이 공백인 경우에 발생하는 예외
```json
{
  "validationErrors": {
      "title": "Issue 의 제목은 공백일 수 없습니다."
  }
}
```

> Title 이 50자를 넘었을 경우에 발생하는 예외
```json
{
  "validationErrors": {
      "title": "Issue 의 제목은 50글자를 넘을 수 없습니다."
  }
}
```

> Content 이 800글자를 넘었을 경우에 발생하는 예외
```json
{
  "validationErrors" : {
    "title": "Issue 의 본문은 800글자를 넘을 수 없습니다."
  }
}
```

> 존재하지 않는 Member 가 Issue 를 저장하려하는 경우에 발생하는 예외 
```json
  "errorMessage" : "해당 Member 는 존재하지 않습니다."
```

</details>

<br>
<details>
<summary> 💡 이슈 삭제 </summary>

### URL
> `DELETE` /api/issues/{id}

### Method Name
> void delete()

### Request Parameter to Server
> Long id (삭제할 Issue ID)

### Response Json
```json
1
```

### Exception 
> 존재하지 않은 Issue ID 가 인자로 왔을 때 발생하는 예외
```json
  "errorMessage" : "해당 Issue 는 존재하지 않습니다."
```

</details>

<br>
<details>
<summary> 💡 이슈 Title, Content 수정 </summary>

### URL
> `POST` /api/issues/{id}

### Method Name
> Long updateTitleWithContent()

### Request Parameter to Server
> Long id (수정할 Issue ID) <br><br>
> RequestUpdateIssueTitleWithContentDto.class

### Request Json
```json
{
    "title" : "Upate Issue Title",
    "content" : "Update Issue Content",
}
```

### Response Json
```json
1
```

### Exception 
> Title 이 공백인 경우에 발생하는 예외
```json
{
  "validationErrors": {
      "title": "Issue 의 제목은 공백일 수 없습니다."
  }
}
```

> Title 이 50자를 넘었을 경우에 발생하는 예외
```json
{
  "validationErrors": {
      "title": "Issue 의 제목은 50글자를 넘을 수 없습니다."
  }
}
```

> Content 이 800글자를 넘었을 경우에 발생하는 예외
```json
{
  "validationErrors" : {
    "title": "Issue 의 본문은 800글자를 넘을 수 없습니다."
  }
}
```

> 존재하지 않은 Issue ID 가 인자로 왔을 때 발생하는 예외
```json
  "errorMessage" : "해당 Issue 는 존재하지 않습니다."
```
</details>

<br>
<details>
<summary> 💡 이슈의 Milestone, Labels, Assignees 수정 </summary>

### URL
> `POST` /api/issues/{id}/{updateType}

### Method Name
> Long updateIssueRelated()

### Request Parameter to Server
> Long id (수정할 Issue ID) <br><br>
> String updateType (Milestone, Labels, assignees 중 하나의 타입) <br><br>
> RequestUpdateIssueRelatedDto.class 


### Request Json
> 여기서 ID 는 Issue ID 가 아닌 `UpdateType 의 ID` 이다.
```json
  "id" : 1
```

### Response Json
```json
1
```

### Exception 
> 존재하지 않은 Issue ID 가 인자로 왔을 때 발생하는 예외
```json
  "errorMessage" : "해당 Issue 는 존재하지 않습니다."
```

> 존재하지 않는 Milestone ID 가 인자로 왔을 때 발생하는 예외
```json
  "errorMessage" : "해당 Milestone 은 존재하지 않습니다."
```

> 존재하지 않는 Label ID 가 인자로 왔을 때 발생하는 예외
```json
  "errorMessage" : "해당 Label 은 존재하지 않습니다."
```

> 존재하지 않는 Assignee ID 가 인자로 왔을 때 발생하는 예외
```json
  "errorMessage" : "해당 Assignee 는 존재하지 않습니다."
```

> 존재하지 않는 UpdateType 이 인자로 왔을 때 발생하는 예외 (안 터짐 -> 로직 수정 예정)
```json
  "errorMessage" : "해당 UpdateType 은 존재하지 않습니다."
```

</details>

<br>
<details>
<summary> 💡 체크박스를 통한 단일 또는 다중 이슈 수정 </summary>

### URL
> `POST` /api/issues/action

### Method Name
> void updateManyIssueStatus()

### Request Parameter to Server
> RequestUpdateManyIssueStatus.class


### Request Json
```json
  "ids" : [1, 2],
  "issueStatus" : open 또는 closed
```
</details>

<br>
<details>
<summary> 💡 condition, page 에 따른 이슈목록 조회 </summary>

### URL
> `GET` /api/issues?q= ~ ... ?page= ~ <br><br>
> `간단한 필터링 예시`
  > 아래와 같이 인코딩해서 요청해야한다. <br><br>
  > /api/issues?q=is%3Aopen%7C%5E%26milestone%3A%5BBE%5D+New+Week+1

### Method Name
> ResponseReadAllIssueDto readIssueByCondition()

### Request Parameter to Server
> 해당 API 는 아래 두 개의 Query Parameter 를 받는다. <br><br>
> Default URL 로 /api/issues?q=is%3Aopen 을 사용한다.

1. String condition
> condition 내 인코딩 된 문자열을 담아 서버로 요청한다. <br><br>
> 이슈 상태, 마일스톤 제목, 레이블 제목, 어떤 담당자, 누가 썼는지, 나의 코멘트가 담겨있는지 를 필터링할 수 있다. <br><br>
2. String page 
> Default Page 는 1이다. <br><br>

### Response Json
```json
{
    "openIssueCount": 252,
    "closedIssueCount": 248,
    "issues": [
        {
            "id": 499,
            "title": "The Dark Matter of Love",
            "author": "geombong",
            "image": "https://avatars.githubusercontent.com/u/78953393?v=4",
            "commentCount": 0,
            "content": "Aliquam non mauris. Morbi non lectus. Aliquam sit amet diam in magna bibendum imperdiet. Nullam orci pede, venenatis non, sodales sed, tincidunt eu, felis.",
            "createdAt": "2021-12-13",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-11-13",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 125,
                    "closeIssueCount": 127
                }
            ],
            "comments": [],
            "labels": [
                {
                    "id": 6,
                    "title": "⚙ Setting",
                    "description": "Development environment settings",
                    "backgroundColor": "#e3dede",
                    "textColor": "#0A071B"
                }
            ],
            "assignees": []
        },
        {
            "id": 498,
            "title": "Headfirst",
            "author": "geombong",
            "image": "https://avatars.githubusercontent.com/u/78953393?v=4",
            "commentCount": 0,
            "content": "Duis aliquam convallis nunc. Proin at turpis a pede posuere nonummy.",
            "createdAt": "2021-10-04",
            "issueStatus": "open",
            "milestones": [
                {
                    "id": 1,
                    "title": "[BE] New Week 1",
                    "dueDate": "2022-11-13",
                    "description": "Make API",
                    "milestoneStatus": "open",
                    "openIssueCount": 125,
                    "closeIssueCount": 127
                }
            ],
            "comments": [],
            "labels": [
                {
                    "id": 3,
                    "title": "🧊 EPIC",
                    "description": "The largest unit of work",
                    "backgroundColor": "#23026B",
                    "textColor": "#FEFEFE"
                }
            ],
            "assignees": []
        },
        
... 중략 ...

    ],
    "pageable": {
        "first": true,
        "last": false,
        "hasNext": true,
        "totalPages": 26,
        "totalElements": 252,
        "page": 1,
        "size": 10
    }
}
```

</details>

<br>
<details>
<summary> 💡 이슈 단건조회 </summary>

### URL
> `GET` /api/issues/{id}

### Method Name
> ResponseIssueDto detail()

### Request Parameter to Server
> Long id (조회할 Issue ID)

### Response Json
```json
{
    "id": 1,
    "title": "Flowers of Shanghai (Hai shang hua)",
    "author": "geombong",
    "image": "https://avatars.githubusercontent.com/u/78953393?v=4",
    "commentCount": 0,
    "content": "Praesent blandit lacinia erat. Vestibulum sed magna at nunc commodo placerat. Praesent blandit. Nam nulla. Integer pede justo, lacinia eget, tincidunt eget, tempus vel, pede.",
    "createdAt": "2022-05-27",
    "issueStatus": "open",
    "milestones": [
        {
            "id": 2,
            "title": "[FE] Week 1",
            "dueDate": "2022-11-13",
            "description": "Common Components",
            "milestoneStatus": "open",
            "openIssueCount": 127,
            "closeIssueCount": 121
        }
    ],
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
            "userId": "geombong",
            "image": "https://avatars.githubusercontent.com/u/78953393?v=4"
        }
    ]
}
```

### Exception 
> 존재하지 않은 Issue ID 가 인자로 왔을 때 발생하는 예외
```json
  "errorMessage" : "해당 Issue 는 존재하지 않습니다."
```

</details>
</details>

<br>


<details>
<summary>📌 Milestone API</summary>
<br>
<details>
<summary> 💡 마일스톤 저장 </summary>

### URL
> `POST` /api/milestones

### Method Name
> Long save()

### Request Parameter to Server
> RequestSaveMilestoneDto.class

### Request Json
```json
{
    "title" : "Milestone Title",
    "description" : "Milestone Description",
    "dueDate" : "2022-12-12"
}
```

### Response Json
```json
{
  1
}
```

### Exception 
> 마일스톤 제목이 50글자를 넘는 경우 발생하는 예외
```json
  {
  "validationErrors" : {
    "title": "Milestone 의 제목은 50글자를 넘을 수 없습니다."
  }
}
```

> 마일스톤 본문이 800글자를 넘는 경우 발생하는 예외
```json
  {
  "validationErrors" : {
    "description": "Milestone 의 본문은 800글자를 넘을 수 없습니다."
  }
}
```

> 마일스톤 제목이 공백인 경우 발생하는 예외
```json
  {
  "validationErrors" : {
    "title": "Milestone 의 제목은 공백일 수 없습니다."
  }
}
```
</details>

<br>

<details>
<summary> 💡 마일스톤 삭제 </summary>

### URL
> `DELETE` /api/milestones/{id}

### Method Name
> void delete()

### Request Parameter to Server
> Long id (삭제할 Milestone ID)

### Response Json
```json
{
  1
}
```

### Exception 
> 존재하지 않는 Milestone ID 가 인자로 왔을 때 발생하는 예외
```json
{
  "errorMessage": "해당 Milestone 은 존재하지 않습니다." 
}
```
</details>

<br>

<details>
<summary> 💡 마일스톤 수정 </summary>

### URL
> `POST` /api/milestones/{id}

### Method Name
> Long update()

### Request Parameter to Server
> Long id (수정할 Milestone ID) <br><br>
> RequestUpdateMilestoneDto.class

### Request Json
```json
{
    "title" : "Update Milestone Title",
    "description" : "Update Milestone Description",
    "dueDate" : "2022-12-12",
    "milestoneStatus" : "closed"
}
```

### Response Json
```json
{
  1
}
```

### Exception 
> 마일스톤 제목이 50글자를 넘는 경우 발생하는 예외
```json
  {
  "validationErrors" : {
    "title": "Milestone 의 제목은 50글자를 넘을 수 없습니다."
  }
}
```

> 마일스톤 본문이 800글자를 넘는 경우 발생하는 예외
```json
  {
  "validationErrors" : {
    "description": "Milestone 의 본문은 800글자를 넘을 수 없습니다."
  }
}
```

> 마일스톤 본문이 800글자를 넘는 경우 발생하는 예외
```json
  {
  "validationErrors" : {
    "description": "Milestone 의 본문은 800글자를 넘을 수 없습니다."
  }
}

> 존재하지 않는 Milestone ID 가 인자로 왔을 때 발생하는 예외
```json
{
  "errorMessage": "해당 Milestone 은 존재하지 않습니다." 
}
```
</details>

<br>

<details>
<summary> 💡 모든 마일스톤목록 조회 </summary>

### URL
> `GET` /api/milestones

### Method Name
> ResponseReadAllMilestonesDto read()

### Response Json
```json
{
    "allMilestoneCount": 3,
    "openMilestoneCount": 2,
    "closedMilestoneCount": 1,
    "milestones": [
        {
            "id": 1,
            "title": "[BE] New Week 1",
            "dueDate": "2022-11-14",
            "description": "Make API",
            "milestoneStatus": "open",
            "openIssueCount": 125,
            "closeIssueCount": 127
        },
        {
            "id": 2,
            "title": "[FE] Week 1",
            "dueDate": "2022-11-14",
            "description": "Common Components",
            "milestoneStatus": "open",
            "openIssueCount": 127,
            "closeIssueCount": 121
        },
        {
            "id": 3,
            "title": "Update Milestone Title",
            "dueDate": "2022-12-12",
            "description": "Update Milestone Description",
            "milestoneStatus": "closed",
            "openIssueCount": 0,
            "closeIssueCount": 0
        }
    ]
}
```
</details>

<br>

<details>
<summary> 💡 Open 또는 Closed 된 마일스톤목록 조회 </summary>

### URL
> `GET` /api/milestones?is=open <br><br>
> `GET` /api/milestones?is=closed

### Method Name
> ResponseReadAllMilestonesDto readOpenAndCloseMilestones()

### Response Json
> 아래는 open 일 때, 조회된 마일스톤 목록을 응답받은 Json 이다. <br><br>
> closed 를 쿼리 파라미터로 받는다면 하나의 마일스톤만이 응답된다.
```json
{
    "allMilestoneCount": 3,
    "openMilestoneCount": 2,
    "closedMilestoneCount": 1,
    "milestones": [
        {
            "id": 1,
            "title": "[BE] New Week 1",
            "dueDate": "2022-11-14",
            "description": "Make API",
            "milestoneStatus": "open",
            "openIssueCount": 125,
            "closeIssueCount": 127
        },
        {
            "id": 2,
            "title": "[FE] Week 1",
            "dueDate": "2022-11-14",
            "description": "Common Components",
            "milestoneStatus": "open",
            "openIssueCount": 127,
            "closeIssueCount": 121
        }
    ]
}
```
</details>

<br>

<details>
<summary> 💡 마일스톤 단건조회 </summary>

### URL
> `GET` /api/milestones/{id}

### Method Name
> ResponseMilestoneDto detail()

### Response Json
```json
{
    "id": 1,
    "title": "[BE] New Week 1",
    "dueDate": "2022-11-14",
    "description": "Make API",
    "milestoneStatus": "open",
    "openIssueCount": 125,
    "closeIssueCount": 127
}
```

##Exception
> 존재하지 않는 Milestone ID 가 인자로 왔을 때 발생하는 예외
```json
{
  "errorMessage": "해당 Milestone 은 존재하지 않습니다." 
}
```
</details>
</details>
<br>

<details>
<summary>📌 Label API</summary>
<br>
<details>
<summary> 💡 레이블 저장 </summary>

### URL
> `POST` /api/labels

### Method Name
> Long save()

### Request Parameter to Server
> RequestLabelDto.class

### Request Json
```json
{
    "title" : "Label Title",
    "description" : "Milestone Description",
    "backgroundColor" : "#333333",
    "testColor" : "111111"
}
```

### Response Json
```json
{
  1
}
```

### Exception 
> 레이블 제목이 20글자를 넘는 경우 발생하는 예외
```json
  {
  "validationErrors" : {
    "title": "Label 의 제목은 20글자를 넘을 수 없습니다."
  }
}
```

> 레이블 본문이 100글자를 넘는 경우 발생하는 예외
```json
  {
  "validationErrors" : {
    "description": "Label의 설명은 100글자를 넘을 수 없습니다."
  }
}
```

> 배경색 코드가 올바르지 않은 경우
```json
  {
  "validationErrors" : {
    "backgroundColor": "올바른 color 코드가 아닙니다."
  }
}
```

> 글자색 코드가 올바르지 않은 경우
```json
  {
  "validationErrors" : {
    "textColor": "올바른 color 코드가 아닙니다."
  }
}
```
</details>

<br>

<details>
<summary> 💡 레이블 삭제 </summary>

### URL
> `DELETE` /api/labels/{id}

### Method Name
> void delete()

### Request Parameter to Server
> Long id (삭제할 Label ID) <br><br>
> RequestLabelDto.class


### Response Json
```json
{
  1
}
```

### Exception 
> 존재하지 않는 Label ID 를 인자로 받았을 경우 발생하는 예외
```json
{
  "errorMessage" : "존재하지 않는 Label 입니다."
}
```
</details>

<br>

<details>
<summary> 💡 레이블 수정</summary>

### URL
> `POST` /api/labels/{id}

### Method Name
> Long update()

### Request Parameter to Server
> Long id (삭제할 Label ID) <br><br>
> RequestLabelDto.class

### Request Json
```json
{
    "title" : "Update Label Title",
    "description" : "Update Label Description",
    "backgroundColor" : "#343434",
    "textColor" : "#222222"
}
```

### Response Json
```json
{
  1
}
```

### Exception 
> 레이블 제목이 20글자를 넘는 경우 발생하는 예외
```json
  {
  "validationErrors" : {
    "title": "Label 의 제목은 20글자를 넘을 수 없습니다."
  }
}
```

> 레이블 본문이 100글자를 넘는 경우 발생하는 예외
```json
  {
  "validationErrors" : {
    "description": "Label의 설명은 100글자를 넘을 수 없습니다."
  }
}
```

> 배경색 코드가 올바르지 않은 경우
```json
  {
  "validationErrors" : {
    "backgroundColor": "올바른 color 코드가 아닙니다."
  }
}
```

> 글자색 코드가 올바르지 않은 경우
```json
  {
  "validationErrors" : {
    "textColor": "올바른 color 코드가 아닙니다."
  }
}
```

> 존재하지 않는 Label ID 를 인자로 받았을 경우 발생하는 예외
```json
{
  "errorMessage" : "존재하지 않는 Label 입니다."
}
```
</details>

<br>

<details>
<summary> 💡 레이블 목록조회 </summary>

### URL
> `GET` /api/labels

### Method Name
> ResponseLabelDto findAllLabels()

### Response Json
```json
{
    "labelCount": 9,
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
        },
        {
            "id": 8,
            "title": "Label Title",
            "description": "Milestone Description",
            "backgroundColor": "#333333",
            "textColor": "#111111"
        },
        {
            "id": 9,
            "title": "Update Label Title",
            "description": "Update Label Description",
            "backgroundColor": "#343434",
            "textColor": "#222222"
        }
    ]
}
```
</details>
</details>

<br>

<details>
<summary>📌 Assignee API</summary>

</details>

<details>
<summary>📌 Comment API</summary>

</details>




<details>
<summary>📌이슈 리스트 API</summary>

## 이슈 리스트 필요 API

- 모든 이슈 리스트 API
- 열린 이슈 리스트 API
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

> GET `/api/issues?is={status}`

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

> GET `api/issues?is={status}`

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