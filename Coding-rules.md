### Architectura
**Services**
* _uses_: only models.

**Library**
* _uses_: only static classes or methods

**Models**
* _functions_: provide only logic for the model
* _uses_: only laravel eloquent 

**Controllers**
* _avoid_: code repeat in other controllers (use library as example)
* _desc_: kind of bridge between user and everything else.
* _uses_: Services, Library , Models

***
