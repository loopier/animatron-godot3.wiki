Following is a simple way to create envelopes that modulate visibility of an actor:

## AR (attack, release)
```
def /ar actor atk rel
    /fade $actor 0
    /fade $actor 1 $atk
    /wait $atk
    /fade $actor 0 $rel
```
Usage:
```
/create bla bla-anim
/ar bla 0.3 2
```

## ADSR (attack, decay, sustain, release)
There's an extra argument `sust` that determines how long the actor will be visible befor starting to fade out.
```

def /adsr actor atk dec sus sust rel
    /fade $actor 0
    /fade $actor 1 $atk
    /wait $atk
    /fade $actor $sus $dec
    /wait $dec
    /wait $sust
    /fade $actor 0 $rel
```
Usage:
```
/create bla bla-anim
/adsr bla 0.1 0.3 1 1 3
```