# my-radius-recipes

Terraform recipes for Radius resource types.

## Recipes

| Resource type                | Platform | Path                                  |
| ---------------------------- | -------- | ------------------------------------- |
| `Radius.Data/mySqlDatabases` | Azure    | `recipes/mysql/azure/terraform`       |

The MySQL recipe provisions an Azure MySQL Flexible Server, a firewall rule
allowing Azure services, and a database. It is sourced from
[resource-types-contrib PR #186](https://github.com/radius-project/resource-types-contrib/pull/186).

### Reference from a Radius recipe pack

```bicep
resource mysqlPack 'Radius.Core/recipePacks@2025-08-01-preview' = {
  name: 'azure-data-pack'
  location: 'global'
  properties: {
    recipes: {
      'Radius.Data/mySqlDatabases': {
        kind: 'terraform'
        source: 'git::https://github.com/nithyatsu/my-radius-recipes.git//recipes/mysql/azure/terraform?ref=main'
      }
    }
  }
}
```
