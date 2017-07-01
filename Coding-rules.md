### Architectura
**Services**
* _uses_: only models.

**Library**
* _uses_: only static classes or methods

**Models**
* _functions_: provide only logic for the model
* _uses_: only laravel eloquent 

**Controllers**
* avoid: code repeat in other controllers (use library as example)
* desc: kind of bridge between user and everything else.
* uses: Services, Library , Models

***
