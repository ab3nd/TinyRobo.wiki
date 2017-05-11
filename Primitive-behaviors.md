Assume the robot behavior is composed of primitives that execute at a rate

At a very base level, "turn right" and "turn left" could be prims, same rate is " go forward", different rates are different turn velocities or arc sizes

http://c2.com/cybords/wiki.cgi?BynaseProtocol talks about rate signalling into a capacitive medium, accumulating value of the medium over time signals "strength" of signal in medium. More units, or more frequent signalling into medium yields higher overall value. 

One possible list of primitives is disperse (no other nodes within distance d),general disperse (no more than n nodes within distance d), clump/cluster, attract to location, swarm in a direction, and scan area

The proposed behaviours are the use of gradient sensing for position and direction information, local inhibition and
competition, lateral inhibition for spatial information, local monitoring, quorum sensing for timing and counting, checkpoint and consensus sensing, and random exploration.

Behaviours may need to change their own rates and change the rates of other behaviours
There's a depth problem here. Is it sufficient to have a parameterizable "setOtherBehaviorRate" that controls another behavior?

Or, based on e.g. quorum sensing, can behaviors set their own limits by having a "limitedBy" that they check and other robots (or the robot itself) can set? This gets into very large amounts of message passing, but maybe bynase can let me get away with a very noisy quorum?

Bynase could be made virtual by having channels, but the electrical design of it assumes wires, because there's no content in a message, just presence or absence, and it's the rate of messages that matters. Having a message have a channel ID means it fails if the messages overlap/collide

How are conditionals implemented?
Behavior checks something and then sets its own rate in relation to that thing. 
But then if the behavior sets its own rate to zero, it can't restart itself. Rate 0 means never run, so never update its own rate. 

Universal updater that modifies all rates based on a master list of checks and results? Then the program moves into the configuration of those checks and results. 

This is GCPR again, yes? The program consists of things that are of the form "Do X until Y" or "Do X while Y", and they all execute in parallel. X is some primitive thing that isn't implemented in GCPR style. Y is also some primitive thing that isn't implemented in GCPR style. 

...maybe. 

Simple case, avoiding obstacles with a single robot. 

* With rate 1.0 Rotate right motor forward until right sensor detects something.
* With rate 1.0 Rotate right motor backwards until right sensor detects nothing. 
* With rate 1.0 Rotate left motor forward until left sensor detects something.
* With rate 1.0 Rotate left motor backwards until left sensor detects nothing. 

Yes, this will run into bouncing against an object, going backwards and forwards. Stochasticity in the robot body and in the timing of the execution of the various rules will help. 

Perhaps forbid anything to have a rate of 1.0, so it can always get skipped

* With rate 0.90 if right sensor detects nothing, rotate right motor forward
* With rate 0.90 if right sensor detects something, rotate right motor backwards 
* With rate 0.90 if left sensor detects nothing, rotate left motor forward
* With rate 0.90 if left sensor detects something, rotate left motor backwards

Restated with guards first and the ability to simply do nothing in those time slots.

So we name this "driveNoHit", and it drives the robot more or less straight and lets it avoid stuff. 

Then we can do "driveNoHitArc" by changing the rates

* With rate 0.45 + arcRate if right sensor detects nothing, rotate right motor forward
* With rate 0.90 if right sensor detects something, rotate right motor backwards 
* With rate 0.45 - arcRate if left sensor detects nothing, rotate left motor forward
* With rate 0.90 if left sensor detects something, rotate left motor backwards

Now the arc rate is a parameter, with a range, but doing that summation should probably be ceiling/floored so we don't get rates greater than 1.0 or less than 0.0

Could also do moveMotor(motSpeed, whichMotor)

* with rate motSpeed, rotate whichMotor forward

Parameterize that with the motor and the speed, and you can get driveStraight as

    driveStraight(speed){
        with rate speed, moveMotor(speed, leftMotor)
        with rate speed, moveMotor(speed, rightMotor)
    }

So suppose I want to do "move the block to area A"

    program{
        with rate 1.0, moveBlockToA()
    }

Ha ha, yes, but then what

    program{
        with rate 0.90, if not blockFound, wanderRandom()
        with rate 0.90, if blockFound, pushToAreaA()
    }

OK, so now we need some way to wander randomly

    wanderRandom(){
        with rate 0.99 - randVal, driveLeftMotor()
        with rate 0.99 - randVal, driveRightMotor()
    }

    pushToAreaA(){
        /* LOL FIXME */
    }

    program{
        with rate 0.90, if not blockFound, wanderRandom()
        with rate 0.90, if blockFound, pushToAreaA()
    }

