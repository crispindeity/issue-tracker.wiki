## Issue Tracker API 명세 📝 

<details>
<summary>📌 Issue API</summary>
<br>
<details>

<summary> 💡 이슈 저장 </summary>

## 이슈 저장 🔍 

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

## 이슈 삭제 🔍 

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

## 이슈 Title, Content 수정 🔍 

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

## 이슈의 Milestone, Labels, Assignees 수정 🔍 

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

## 체크박스를 통한 단일 또는 다중 이슈 수정 🔍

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

## condition, page 에 따른 이슈목록 조회 🔍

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

## 이슈 단건조회 🔍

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

## 마일스톤 저장 🔍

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

## 마일스톤 삭제 🔍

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

## 마일스톤 수정 🔍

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
<summary> 💡 모든 마일스톤 목록 조회 </summary>

## 모든 마일스톤 목록 조회 🔍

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
<summary> 💡 Open 또는 Closed 된 마일스톤 목록 조회 </summary>

## Open 또는 Closed 된 마일스톤 목록 조회 🔍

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
<summary> 💡 마일스톤 단건 조회 </summary>

## 마일스톤 단건 조회 🔍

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

## 레이블 저장 🔍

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

## 레이블 삭제 🔍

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

## 레이블 수정 🔍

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
<summary> 💡 레이블 목록 조회 </summary>

## 레이블 목록 조회 🔍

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
<br>
<summary>📌 Assignee API</summary>

<details>
<summary> 💡 담당자 목록 조회 </summary>

## 담당자 목록 조회 🔍

### URL
> `GET` /api/assignees

### Method Name
> ResponseAssigneeDto read()

### Response Json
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
            "userId": "juni8453",
            "image": "https://avatars.githubusercontent.com/u/79444040?v=4"
        },
        {
            "id": 3,
            "userId": "jaypedia",
            "image": "https://avatars.githubusercontent.com/u/85419343?v=4"
        }
    ]
}
```
</details>
</details>

<br>

<details>
<summary>📌 Comment API</summary>
<br>

<details>
<summary> 💡 댓글 작성 </summary>

## 댓글 작성 🔍

### URL
> `POST` /api/comments

### Method Name
> Long save()

### Request Parameter to Server
> RequestCommentDto.class

### Request Json
```json
{
    "issueId" : 1,
    "content" : "Comment Content"
}
```

### Response Json
```json
{
  1
}
```

### Exception 
> 존재하지 않는 Member 가 댓글을 작성하는 경우 발생하는 예외
```json
{
    "errorMessage" : "존재하지 않는 회원 입니다."
}
```
</details>

<br>

<details>
<summary> 💡 댓글 삭제 </summary>

## 댓글 삭제 🔍

### URL
> `DELETE` /api/comments/{id}

### Method Name
> void delete()

### Request Parameter to Server
> Long id (삭제할 Comment ID)

### Response Json
```json
{
  1
}
```

### Exception 
> 존재하지 않는 댓글 아이디를 인자로 받는 경우 발생하는 예외
```json
{
    "errorMessage" : "존재하지 않는 댓글 아이디입니다."
}
```
</details>

<br>

<details>
<summary> 💡 댓글 수정 </summary>

## 댓글 수정 🔍

### URL
> `POST` /api/comments/{id}

### Method Name
> Long update()

### Request Parameter to Server
> Long id (삭제할 Comment ID) <br><br>
> RequestCommentDto.class

### Request Json
```json
{
    "issueId" : 1,
    "content" : "Update Comment Contnet"
}
```

### Response Json
```json
{
  1
}
```

### Exception 
> 존재하지 않는 댓글 아이디를 인자로 받는 경우 발생하는 예외
```json
{
    "errorMessage" : "존재하지 않는 댓글 아이디입니다."
}
```

</details>
</details>