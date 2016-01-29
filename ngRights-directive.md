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
That way, if your back-end is able to generate such a JSON file, you can toggle features very easily on your front-end. **Warning:** always mind that this library only disables the front-end part of features, and that you should never trust this code as it can easily be manipulated. 

One might want to define the policy in the front-end instead of loading it from a URL, to avoid the overhead of making the request. This, while being more efficient, will force you to create a new release every time you want to update your front-end rules.

A smart mix is to define the rules that do not change often on the front-end, and load the rest of rules using an API. This is possible by calling ```setRules``` on the provider while also calling ```setRulesUrl```. In that case, the rules defined in the API will be added to the ngRights ```ruleset```. The rules that are defined by ```setRules``` and that are re-defined by the API will be overridden (API rules have priority).

## Simple RBAC policies
Defining booleans for rules is the simplest way to use ngRights, as it does not use the ```subject``` attribute of rules to choose whether or not the rule passes or fails.

Let's use an example to show how RBAC can be implemented using ngRights. Suppose your website defines three levels of permissions: user, manager, and admin. Say your website is an internal communication tool. Admins run the whole site, and managers have pages to display information to users. A complete rights definition could be:
```javascript
function hasAdminRights(subject) { return subject.role === 'admin'; }
function hasManagerRights(subject) { return hasAdminRights(subject) || subject.role === 'manager'; }
function hasUserRights(subject) { return hasManagerRights(subject) || subject.role === 'user'; }
var ruleset = {
  pages: {
    create: hasAdminRights,      // only admins can create pages
    list: hasUserRights,         // users can list pages
    show: hasUserRights,         // users can view pages individually
    posts: {
      create: hasManagerRights,  // only managers / admins can create posts
      list: hasUserRights,       // users can list the posts of a page
      show: hasUserRights        // users can show posts individually
    },
    setTheme: hasManagerRights   // only managers / admins can change the theme of a page
  },
  users: {
    list: hasUserRights,         // users can view the list of all users
    show: hasUserRights,         // users can view the details of users
    create: hasAdminRights       // only admins can create new users
  }
}
```
And then, in the html
```html
// /pages
<div ng-controller="PagesController">
  <button ng-rights="pages.create" ng-click="createPage()">Create new page</button>
  <div ng-rights="pages.list" ng-repeat="page in pages">
    <span ng-rights="!pages.show">{{ page.name }}</span>
    <a ng-rights="pages.show" href="/page/{{ page.id }}">{{ page.name }}</a>
  </div>
</div>

// /page/:pageId
<div ng-controller="PageController">
  <h1>{{ page.title }}</h1>
  <button ng-rights="pages.setTheme" ng-click="changeTheme()">Change page theme</button>
  <button ng-rights="pages.posts.create" ng-click="createPost()">Create new post</button>
  <div ng-rights="pages.posts.list" ng-repeat="post in posts">
    <a ng-rights="pages.posts.show" href="/page/{{ page.id }}/posts/{{ post.id }}">{{ post.title }}</a>
    <span ng-rights="!pages.posts.show">{{ post.title }}</span>
    <div>
      {{ post.intro }}
    </div>
  </div>
</div>
```

## ABAC policies
The example used in RBAC shows how you can simply define rules depending on the subject. Sadly, you might want finer control over hat is happening in your interface. 

In the above example (RBAC), any manager will be able to create a post in any page. We do not want that, as every manager has his own page and can create posts only on his page. Of course the back-end does not allow managers to create posts on a page that they on't own. So why is the "Create new post" button displayed on pages that do not belong to the logged in manager ?

You could write your logic in the usual way, using the ```ngIf``` directive and writing something like ```ng-if="user.role === 'manager' && page.ownerId === user.id"```, but this forces you to put logic in your html, and your code becomes harder to maintain & ebug.

This is why ABAC policies are defined, and that is a typical example of when they should be used. So, to fix the above example, we an write:
```javascript
function hasAdminRights(subject) { return subject.role === 'admin'; }
function hasManagerRights(subject) { return hasAdminRights(subject) || subject.role === 'manager'; }
function hasUserRights(subject) { return hasManagerRights(subject) || subject.role === 'user'; }
function hasPageRights(subject, page) { return hasManagerRights(subject) && page.ownerId === page.id; }
var ruleset = {
  pages: {
    create: hasAdminRights,
    list: hasUserRights,
    show: hasUserRights,
    posts: {
      create: hasPageRights,
      list: hasUserRights,
      show: hasUserRights
    },
    setTheme: hasPageRights
  },
  users: {
    list: hasUserRights,
    show: hasUserRights,
    create: hasAdminRights
  }
}
```
And we now need to pass the page object in the html:
```html
// /page/:pageId
<div ng-controller="PageController">
  <h1>{{ page.title }}</h1>
  <button ng-rights="pages.setTheme(page.createObject())" ng-click="changeTheme()">Change page theme</button>
  <button ng-rights="pages.posts.create(page.createObject())" ng-click="createPost()">Create new post</button>
  <div ng-rights="pages.posts.list" ng-repeat="post in posts">
    <a ng-rights="pages.posts.show" href="/page/{{ page.id }}/posts/{{ post.id }}">{{ post.title }}</a>
    <span ng-rights="!pages.posts.show">{{ post.title }}</span>
    <div>
      {{ post.intro }}
    </div>
  </div>
</div>
```

That way we can specify that if a manager is on a page that does not belong to him, he won't be able to see the "Create new post" and "Change page theme" buttons. **Once again, be sure that you don't rely on this and double-check in your back-end.** This creates a nicer interface by ensuring you don't have buttons that, when triggered, will be rejected by your back-end.

And we just made our HTML simpler by removing logic from it, while creating generic rules that can be easily reused.