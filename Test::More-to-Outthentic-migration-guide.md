Migration guide for users came from classical Test::More framework.

# run tests

## test more 

`prove t/ ===> strun`

## outthentic

`strun`

# ok()

## test more

`ok(10>1,'10 is bigger than 1')`

## outthentic

`validator: [ 10>1,'10 is bigger than 1']`

# isa_ok()

## test more 

`isa_ok([1,2,3],'ARRAY')`

## outthentic

###   story.pl.                              
`print ref [1,2,3]`

### story.check
`ARRAY`

