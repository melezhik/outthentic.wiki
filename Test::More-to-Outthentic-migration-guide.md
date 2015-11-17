Migration guide for users came from classical Test::More framework.

# run tests

## test more 

`prove t/ ===> strun`

## outthentic

`strun`

# ok(), pass(), fail()

## test more

* `ok(10>1,'10 is bigger than 1')`
* `pass('good')`
* `fail('bad')`


## outthentic

* story.check: `validator: [ 10>1,'10 is bigger than 1']`
* story.check: `validator: [ 1, 'good']`
* story.check: `validator: [ 0, 'bad' ]`


# isa_ok()

## test more 

`isa_ok([1,2,3],'ARRAY')`

## outthentic
* story.pl : `print ref [1,2,3]`
* story.check : `ARRAY`

# like()

## test more 

`like  ('hello world!!!', qr/hello/, 'match hello')`

## outthentic

* story.pl : `print "hello world\n"`
* story.check : `regexp: hello`


