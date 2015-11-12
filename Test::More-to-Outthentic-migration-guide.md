Migration guide for users came from classical Test::More framework.

# run prove

      
   prove t/ ===> strun

# ok()

   ok(10>1,'10 is bigger than 1') ===> validator: [ 10>1,'10 is bigger than 1']

# isa_ok()

   isa_ok([1,2,3],'ARRAY') ===> 

   story.pl.                              story.check

   print ref [1,2,3]                      ARRAY


