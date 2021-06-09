lilNotion, a [Notion](https://www.notion.so/) clone, is an all-in-one workspace that allows users to create rich-text notes, tasks, and wikis in a flexible format. Users can write seamlessly with different data types, drag and drop blocks to rearrange information, and share documents with others.

### 1. Hosting on Heroku (0.5 days)

### 2. New account creation, user authentication, and demo user (1.5 days)

- Users can sign up, sign in, and sign out
- Users have the option to log in as a demo user
- Users cannot access the editor without logging in
- Splash page

### 3. Workspaces (1 day)

- Workspaces are groups of users
- Resources can be shared in a workspace

### 4. Blocks (2 days)

- Users can create, edit, and delete blocks
- Users can duplicate blocks
- Users can change a block's type (H1, paragraph, bulleted list, etc.)

### 5. Rendering types (2 days)

- Every block has a type property that defines how it is displayed
- The type and the attributes of the block together define how it is rendered
- The appearance of a block will be changed using React and CSS
- The block JSON will be unchanged except for the type property
- Basic blocks to implement: Text, H1, H2, H3, Bulleted List, Numbered Lists, Quote, Divider, Callout, Code

### 6. Drag and drop (2 days)

- Users can freely drag and drop blocks
- Users can nest blocks inside of other blocks
- To nest block A inside of block B, block A is added to block B's `content` array, and block B is set as block A's `parent` property

### 7. Rich text editing (2 days)

- Users can edit text bold, italicize, underline text
- Toolbar to allow the user to update the appearance of text
- Tooltips inform users of the possible text formatting options

### 8: Images and embeds (2 days)

- Users can add images to their documents
- Users can embed rich media from other websites into their document
- Embeds are added with [embed.ly](http://embed.ly)

### 9. Production README (0.5 days)

## Bonus Features

### 1. Collections and Views (3 days)

- Collections allow users to create and see blocks in a structured way
- A collection provides the schema for the blocks
- A view defines how to query and display the blocks
- Types of views include Table, Board, List, and Calendar

### 2. Sharing and Templating (2 days)

- Users can share their document via a public link and choose to allow others to duplicate their document as a template
- Users can duplicate publicly shared documents

### 3. Comments (2 days)

- Users can add comments to blocks
- Users can edit, resolve, and delete comments

### 4. Responsiveness (2 days)

- Make the website responsive on all screen sizes
- Make mobile navbars and menus