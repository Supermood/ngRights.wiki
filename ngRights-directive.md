# Using the ng-rights directive

The ngRights library allows you to easily implement [feature-toggling](#feature-toggling), as well as [RBAC](#simple-rbac-policies) and [ABAC](#abac-policies) policies.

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
That way, if your back-end is able to generate such a JSON file, you can toggle features very easily on your front-end. **Warning:** always mind that this library only disables the front-end part of features, and that you should never trust this code as it can easily be manipulated. **