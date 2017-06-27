### Users
| Name | Type |
| ------ | ------ | 
| id | increments |
| email | string |
| password | string |
| created_at | timestamp |
| updated_at | timestamp |


### Sessions
| Name | Type | Length |
| ------ | ------ | ------ | 
| id | increments |
| uid | unsigned integer | 
| hash | string | 40 |
| expiredate | datetime  |
| ip | string | 39 |
| agent | string | 200 |
| cookie_crc | string | 40
> ************************uid************************ references ************************id************************ on ************************users************************