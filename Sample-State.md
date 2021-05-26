```javascript
{
  entities: {
    blocks: {
      1: {
        "id": "5ba7940c-1d9d-42ce-92a8-e640bbbad550",
        "type": "page",
        "properties": {
          "title": [["This is the title of my Notion page"]]
        },
        "format": {
          "page_icon": "✨"
        },
        "content": [
          "d3e6abbf-9eb2-4188-be43-c5772630b6e6",

        ],
        "parent": "00165788-47bd-47fd-891b-d90906c0d6e5"
      },
      2: {
        "id": "d3e6abbf-9eb2-4188-be43-c5772630b6e6",
        "type": "text",
        "properties": {
          "title": [["This is my page content"]]
        },
        "format": {},
        "content": [],
        "parent": "5ba7940c-1d9d-42ce-92a8-e640bbbad550"
      },
      3: {
        "id": "d3e6abbf-9eb2-4188-be43-c5772630b6e6",
        "type": "to_do",
        "properties": {
          "title": [["Finish full stack project"]],
          "checked": [["No"]]
        },
        "format": {},
        "content": [
          "20b2b225-f7f5-4122-8c02-9376b6ed7a98",
          "90db25dc-aec0-4c5b-8de3-d74adaa8cb34"
        ],
        "parent": "5ba7940c-1d9d-42ce-92a8-e640bbbad550"
      },
      4: {
        "id": "20b2b225-f7f5-4122-8c02-9376b6ed7a98",
        "type": "to_do",
        "properties": {
          "title": [["Build Rails backend"]],
          "checked": [["No"]]
        },
        "format": {},
        "content": [],
        "parent": "d3e6abbf-9eb2-4188-be43-c5772630b6e6"
      },
      5: {
        "id": "90db25dc-aec0-4c5b-8de3-d74adaa8cb34",
        "type": "to_do",
        "properties": {
          "title": [["Build React frontend"]],
          "checked": [["No"]]
        },
        "format": {},
        "content": [],
        "parent": "d3e6abbf-9eb2-4188-be43-c5772630b6e6"
      },
    },
    images: {
      1: {
        "id": "a3066a98-4ef5-4dca-ba00-e35a2412475c",
        "type": "image",
        "properties": {
          "source": [ [ "https://upload.wikimedia.org/wikipedia/commons/thumb/7/78/Douglas_Engelbart_in_2008.jpg/220px-Douglas_Engelbart_in_2008.jpg" ] ],
          "caption": [ [ "This is an image of Doug Engelbart" ] ]
        },
        "format": {
          "block_width": 240,
          "block_height": 297,
          "display_source": "https://upload.wikimedia.org/wikipedia/commons/thumb/7/78/Douglas_Engelbart_in_2008.jpg/220px-Douglas_Engelbart_in_2008.jpg",
          "block_full_width": false,
          "block_page_width": false,
          "block_aspect_ratio": 1.2375,
          "block_preserve_scale": true
        }
      }
    },
    comments: {
      1: {
        "id": "dc4ebc24-9ada-4a06-9981-1c4faab8793f",
        "type": "comment",
        "block_id": "d3e6abbf-9eb2-4188-be43-c5772630b6e6",
        "body": "This is comment on a text block.",
        "status": [["Open"]],
        "content": [],
        "parent": "d3e6abbf-9eb2-4188-be43-c5772630b6e6"
      }
    },
  },
  ui: {
    loading: true/false,
    sidebarOpen: true/false,
    styleModalOpen: true/false,
    settingsModalOpen: true/false,
    workspaceModalOpen: true/false,
    searchModalOpen: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 16 }
}
```