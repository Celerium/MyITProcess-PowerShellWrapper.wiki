# What are filters and parameters?

When you run a command like `Get-MyITProcessUsers`, you might want to see every user in your MyITProcess account, or you might just want to get details about a specific user. In order to do that, you need to either filter your search or add parameters that tells the MyITProcess's reporting API what data to give you.

Sticking with `Get-MyITProcessUsers`, the following parameters are supported:
> *Formatted to help with reading*
```posh
    Get-MyITProcessUsers  [-queryFilters]
                            [-filter_field_name <String>] [-filter_field_predicate <String>] [-filter_field_value <String>] [-filter_field_operator <String>]

                          [-sortingRules]
                            [-sort_field_name <String>]  [-sort_direction <String>]

                          [-paginationRule]
                            [-page_number <Int64>] [-page_size <Int32>] [<CommonParameters>]
```
<details>
<summary>Example Response Body:</summary>

```json
      {
          "page": 1,
          "pageSize": 100,
          "totalCount": 1,
          "items": [
              {
                  "id": "011a1111-11a1-aa11-a1aa-0010111a1100",
                  "firstName": "John",
                  "lastName": "Doe",
                  "roleName": "vCIO",
                  "lastLoginDate": "2019-01-01T00:00:00",
              },
              {
                  "id": "022a2222-22a2-aa22-a2aa-0020222a2200",
                  "firstName": "Jane",
                  "lastName": "Smith",
                  "roleName": "Engineer",
                  "lastLoginDate": "2019-01-01T00:00:00",
                }
          ]
      }
```

</details>
<br>

<details>
<summary>:warning: IMPORTANT note about the following parameters:</summary>

 - `-queryFilters`  |  `-sortingRules`  |  `-paginationRule`
   - These parameters are switch statements that tell the function what to include in the body of the API request.
   - You **NEED** to include the parent switch if you use any of its sub-parameters or the request body will **NOT** include your parameters
     - Example using `-queryFilters`
       - Filters correctly:
          ```posh
          Get-MyITProcessUsers -queryFilters -filter_field_name firstName -filter_field_value John
          ```
       - Does **NOT** filter at all:
          ```posh
          Get-MyITProcessUsers -filter_field_name firstName -filter_field_value John
          ```
        - You **need** to include the `-queryFilters` switch if you use any of the "filter_*" parameters.
        - You **need** to include the `-sortingRules` switch if you use any of the "sort_*" parameters.
        - You **need** to include the `-paginationRule` switch if you use any of the "page_*" parameters.

</details>
<br>

As an example let's say we would like to find certain MyITProcess users with the following requirements:
  1. The users first name must be John
  2. Any returned data should be sorted by their assigned role in MyITProcess

To accomplish this request you would run the following command:

> See the *Example Response Body* above for example fields.
```posh
Get-MyITProcessUsers -queryFilters -filter_field_name firstName -filter_field_predicate equal -filter_filed_value john -sortingRules -sort_field_name roleName
```

This command will return the first 100 users whose first name equals John and they are organized by their currently assigned role in the MyITProcess



---
## Parameter Breakdown

Now let's break down each parameter from the command above in detail:
> See the *Example Response Body* above for example fields.
  - `-queryFilters`
    - Switch statement that allows the body of the JSON request to include an array of filter objects.
  - `-filter_field_name firstName`
    - This parameter lets you define what field you would like to filter by.
    - There are multiple options to select what to filter by.
      - id
      - firstName
      - lastName
      - roleName
      - lastLoginDate
    - If you do not define this parameter than `firstName` is used

  - `-filter_field_predicate equal`
    - This parameter lets you filter by a specific predicate operator.
    - There are multiple options to select what the filter value should match.
      - equal
      - notEqual
      - greaterThan
      - lessThan
      - contains
    - If you do not define this parameter than `contains` is used

  - `-filter_field_value John`
    - This parameter lets you filter by a specific value that is contained in the field defined above.
    - You **cannot** leave this parameter blank
  - `-sortingRules`
    - Switch statement that allows the body of the JSON request to include an array of sorting objects.
  - `-sort_field_name roleName`
    - This parameter lets you sort by a specific field name.
    - There are multiple options to select what to sort by.
      - id
      - firstName
      - lastName
      - roleName
      - lastLoginDate
    - If you do not define this parameter than `firstName` is used



# What parameters are supported?

You can find the parameters that any command offers by utilizing PowerShell's built-in `Get-Help <function name>` cmdlet.
  - Each function also includes detailed help comments as well as command & JSON body examples.
  - For a list of commands available with this module, run `Get-Commands -module MyITProcessAPI`.


```posh
Get-Help Get-MyITProcessUsers
Get-Help Get-MyITProcessUsers -Full
```

---

For the most part, all parameters that are listed in MyITProcess's API documentation are respected. There were some modifications to parameter names to help provided a better user experience but for the most part, this PowerShell wrapper and its parameters are as close to a 1:1 match as I could get it.
<br><br>
 For more info on what these parameters are, check out https://reporting.live.myitprocess.com/