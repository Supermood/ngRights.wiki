# Rules and rulesets

## Rule definition

A rule is a function that takes a subject and an object, and returns a boolean. The boolean returned is ```true``` if the rule is satisfied, ```false``` otherwise. The signature is:
```javascript
function rule(subject, object) : boolean
```
A boolean can replace the function and will act like a function that returns that boolean, as syntactic sugar. 

## Ruleset definition

A ruleset is a nested object which keys define the rule names.
```javascript
var ruleset = { 
  post: {
     list: true,
     show: true,
     create: function (subject) { return subject.isAdmin; },
     delete: function (subject, object) { return subject.isAdmin && object.ownerId == subject.id; },
     comment: {
       list: true,
       create: true,
       edit: function(subject, object) { return subject.isAdmin && object.ownerId == subject.id; },
       like: function(subject, object) { return subject.commentLikes.indexOf(object.id) === -1; },
       unlike: function(subject, object) { return subject.commentLikes.indexOf(object.id) !== -1; }
     }
  }
}
```
The created rules are the keys of the nested object, concatenated with the dot (.) character.
Using the above example, ```post.delete``` is the name that can be used to refer to the rule defined by 
```javascript 
function (subject, object) { return subject.isAdmin && object.ownerId == subject.id; }
```
In this case, the [directive](ngRights directive) should be used as follows:
```html
<button ng-rights="post.delete(myPost)">Delete post</button>
```
Then, the button will appear only if the user is an admin and if the post ownerId attribute is the same as the user ID.
For a complete example, check out the example directory.

## Rule usage

### Interpretation & requirements for rules
If a rule is a boolean, then the rule will act like a function that always returns that boolean. 

You are not obliged to define the subject and object parameters for rules, more so if your rules do not depend on object attributes. For example, if you use Role-Based Attribute Control policies, you can use this library using only the subject in your rule definition.

The subject is always generated automatically using the ```subjectGenerator``` function defined during the [configuration](Installation & Configuration).

When you make use of the object to define a rule, it is expected that you give the object as a parameter like this:
```html
<button ng-rights="post.delete(myPost)">Delete post</button>
```
Here, ```myPost``` will be the object given to your ```post.delete``` rule.
```javascript
if (ngRights.ruleset.post.delete(myPost)) { /* do something */ }
if (ngRights.hasRight("post.delete", myPost)) { /* do something */ }
```
The same can be done in JavaScript, and the two above calls are equivalent. They execute your rule, giving ```myPost``` as the object parameter of your ```post.delete``` rule. 

### Why define rules that always return true ?
Suppose that different companies use your product and want to have different rules for who can delete a post. You can have the exact same html/JS code and just configure your ruleset differently. Maybe company A will allow everyone to delete a post, while company B will allow only specific people to delete it. The "post.delete" rule for company A will always return true.

### 
