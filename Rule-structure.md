# Rules and rulesets

## Rule

A rule is a function that takes a subject and an object, and returns a boolean.
The boolean returned is ```true``` if the rule is satisfied, ```false``` otherwise. 
    
    function rule(subject, object)

## Ruleset

A ruleset is a nested object which keys define the rule names.

    var ruleset = { 
      teams: {
         add: function (subject, object) { return false; }
         show: function (subject, object) { return true; }
         show: function (subject, object) { return true; }
         default: function (subject, object) { return true; }
      }
    }
