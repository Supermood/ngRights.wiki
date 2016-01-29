# Rules and rulesets

## Rule

A rule is a function that takes a subject and an object, and returns a boolean.
The boolean returned is ```true``` if the rule is satisfied, ```false``` otherwise.
    
    function rule(subject, object)

A boolean can replace the function and will act like a function that returns that boolean, as syntactic sugar. 

## Ruleset

A ruleset is a nested object which keys define the rule names.

    var ruleset = { 
      post: {
         list: true,
         show: true,
         create: function (subject) { return subject.isAdmin; },
         delete: function (subject, object) { return subject.isAdmin && object.ownerId == subject.id },
         comment: {
           list: true,
           create: true,
           edit: function(subject, object) { return subject.isAdmin && object.ownerId == subject.id; },
           like: function(subject, object) { return subject.commentLikes.indexOf(object.id) === -1; },
           unlike: function(subject, object) { return subject.commentLikes.indexOf(object.id) !== -1; }
         }
      }
    }
