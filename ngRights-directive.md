# Using the ng-rights directive

The ngRights library allows you to easily implement RBAC and ABAC policies, as well as feature-toggling.

## Feature-toggling
Typically, you can use ng-rights to conditionally choose who can view a part of your front-end. This can be used for easily add feature-toggling to your website. Suppose you have a new feature that allows posts to graphically explode on the push of a button. Instead of testing it in a sandboxed environment that could be different from your production environment, you can release the feature and disable it for everyone. Once it's released, you give a different ruleset for the person supposed to test that feature in production. 

That case would work as follows:
```html
<button ng-rights="post.explode" ng-click="explodePost()">KABOOM</button>
```
```javascript
ngRightsProvider.setRulesUrl('/api/rules');

// result of GET /api/rules for every user
{
  post: {
    explode: false // that feature is disabled for everyone
  }
}

// result of GET /api/rules for the person that is supposed to test:
{
  post: {
    explode: true // that feature is enabled for that user
  }
}
```
That way, if your back-end is able to generate such a JSON file, you can toggle features very easily on your front-end. **Warning:** always mind that this library only disables the front-end part of features, and that you should never trust this code as it can easily be manipulated. **Always to back-end verifications.**

One might want to define the policy in the front-end instead of loading it from a URL, to avoid the overhead of making the request. This, while being more efficient, will force you to create a new release every time you want to update your front-end rules.

A smart mix is to define the rules that do not change often on the front-end, and load the rest of rules using an API. This is possible by calling ```setRules``` on the provider while also calling ```setRulesUrl```. In that case, the rules defined in the API will be added to the ngRights ```ruleset```. The rules that are defined by ```setRules``` and that are re-defined by the API will be overridden (API rules have priority).

## Simple RBAC policies
Defining booleans for rules is the simplest way to use ngRights, as it does not use the ```subject``` attribute of rules to choose whether or not the rule passes or fails.

Let's use an example to show how RBAC can be implemented using ngRights. 