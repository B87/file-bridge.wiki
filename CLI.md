## CLI

### List

`fileb help ls`

|            Example            |           Description            |
| :---------------------------: | :------------------------------: |
|         `fileb ls ~/`         | Lists local filesystem user home |
| `fileb ls gs://bucket/folder` |    Lists folder of GS bucket     |


### Copy
`fileb help cp`


|                   Example                   |                 Description                 |
| :-----------------------------------------: | :-----------------------------------------: |
|      `fileb cp ~/example.txt ~/folder`      | Copy local file example.txt to local folder |
| `fileb cp ~/example.txt gs://bucket/folder` |    Lists "folder" of GS bucket "bucket"     |

### Move
`fileb help mv`

|                   Example                   |                 Description                 |
| :-----------------------------------------: | :-----------------------------------------: |
|      `fileb cp ~/example.txt ~/folder`      | Copy local file example.txt to local folder |
| `fileb cp ~/example.txt gs://bucket/folder` |   Lists "folder" from GS bucket "bucket"    |

### Remove
`fileb help rm`

|             Example              |               Description               |
| :------------------------------: | :-------------------------------------: |
|     `fileb rm ~/example.txt`     |      Remove local file example.txt      |
| `fileb rm -r gs://bucket/folder` | Remove "folder" from GS bucket "bucket" |

### Make Dir
`fileb help mkdir`
|             Example              |          Description           |
| :------------------------------: | :----------------------------: |
|      `fileb mkdir ~/folder`      |   Creates local empty folder   |
| `fileb mkdir gs://bucket/folder` | Creates empty folder GS bucket |
