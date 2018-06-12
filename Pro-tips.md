### ngf: Type less, create more

In case you're tired of typing `yo ng-fullstack:component people_cmp --feature person` all the time, give [ngf](https://github.com/ericmdantas/ngf) a try! It was created to help you type less and get stuff done even faster.

It'll allow you to do the simple things faster, like in:

```shell
$ yo ng-fullstack:component people_cmp --feature person
```

```shell
$ ngf g cmp people_cmp --ft person
```

But it'll also allow you to do some more complicated things, like creating multiple types and its files:

```shell
$ ngf g [mde,cmp,dct] [people_model,people_cmp,people_dir] --ft person
```

Is the same as: 

```shell
$ yo ng-fullstack:model people_model --feature person
$ yo ng-fullstack:component people_cmp --feature person
$ yo ng-fullstack:directive people_dir --feature person
```
