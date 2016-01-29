# ngRights service

The ```ngRights``` service allows you to interact directly with ngRights inside your JavaScript code, especially if you need some JS to execute only depending on the rights that the user has. It makes code clearer by replacing complex if statements by simple ngRights calls.

The API follows:
#### ngRights.hasRights(right : string, object) : boolean

#### ngRights.ruleset : ruleset

#### ngRights.if(right: string, object) : $promise

#### ngRights.setRights(ruleset) : void

