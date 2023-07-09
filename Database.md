After you have done `dotnet ef database update` on `EmployeeService`, `Locatie-service`, and `pakketservice`. 

# All tables 

it will display `buildings`, `cities`, `Package`, `Person`, `rooms`, and `Ticket` tables.

<img src="https://i.imgur.com/pHPD2Tp.png"></img>
<img src="https://i.imgur.com/Zwff85o.png"></img>

>Rider IDE in build database and SQL server management studio 19 (same result)

These are the tables you need for this app, after that down below is the data you need to actually make the app functional.

## 1. `Person` table
`0 = Admin` and `1 = Employee` role for different access.

Need minimal of 2 rows for (to make sense) for register and receiver. Best would be to make accounts for each Fontys developers.

Also not manually add `Id` it will do that automatically. Else error!

![](https://i.imgur.com/Dmq1Wlf.png)
>You can user your own info

## 2. `cities` table
You can generate the [UUID](https://www.mparticle.com/blog/what-is-a-uuid/) by using the [GUID generator](https://www.uuidgenerator.net/guid)

| Id                                    | Name      | IsActive |
| :-----------------------------------: |:---------:|:--------:|
| 9d581d1b-1a6e-4890-a331-758507035250  | Tilburg   | 1        |
| b04b6030-8133-42b1-b192-e138f4a9abe7  | Eindhoven | 1        |
| 75e668e5-07ed-4473-baf8-eb49a512cae3  | Venlo     | 1        |

## 3. `buildings` table
| Id                                    | Name | Address_CityId                       | Address_PostalCode | Address_Number | IsActive |
| :-----------------------------------: |:----:|:------------------------------------:| :----------------: | :------------- |:--------:|
| f530bce2-fc32-4cc7-a721-376e9ca722db  | P8   | 9d581d1b-1a6e-4890-a331-758507035250 | 5022DM             | 1              | 1        |
| cbce7afd-40dc-4414-afc8-4a4232e4e80b  | R10  | b04b6030-8133-42b1-b192-e138f4a9abe7 | 5612MA             | 1              | 1        |
| 3e63db63-e369-40b7-a220-2a3abaab996e  | 12   | 75e668e5-07ed-4473-baf8-eb49a512cae3 | 5912BG             | 255            | 1        |
| 6da3ccf8-395f-42c3-b34b-d439505589ad  | P1   | 9d581d1b-1a6e-4890-a331-758507035250 | 5022DM             | 1              | 1        |