### Architectura
**Services**
* uses: only models.

**Library**
* uses: only static classes or methods

**Models**
* functions: provide only logic for the model
* uses: only laravel eloquent 

**Controllers**
* avoid: code repeat in other controllers (use library as example)
* desc: kind of bridge between user and everything else.
* uses: Services, Library , Models

***
