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

How do we push to an area?

    wanderRandom(){
        with rate 0.99 - randVal, driveLeftMotor()
        with rate 0.99 - randVal, driveRightMotor()
    }

    pushToAreaA(){
        with rate 0.99, if not headingTowardsA, changeHeading()
        with rate 0.99, if headingTowardsA, driveForward()
    }

    program{
        with rate 0.90, if not blockFound, wanderRandom()
        with rate 0.90, if blockFound, pushToAreaA()
    }

Alright, now we're getting somewhere. 
driveForward is easy, it's wanderRandom without randomness. Changing heading is, in the stupidest case, just rotating. The conditional "while not pointed at area A" takes care of the heading eventually pointing towards area A. 

    wanderRandom(){
        with rate 0.99 - randVal, driveLeftMotor()
        with rate 0.99 - randVal, driveRightMotor()
    }

    driveForward(){
        with rate 0.99, driveLeftMotor()
        with rate 0.99, driveRightMotor()
    }

    changeHeading(){
        with rate 0.99, driveLeftMotor()
        with rate 0.99, reverseRightMotor()
    }

    pushToAreaA(){
        with rate 0.99, if not headingTowardsA, changeHeading()
        with rate 0.99, if headingTowardsA, driveForward()
    }

    program{
        with rate 0.90, if not blockFound, wanderRandom()
        with rate 0.90, if blockFound, pushToAreaA()
    }

Ok, that's all well and good but we need some way to determine heading. The only thing we care about for heading is heading towards a thing, in this case area A, but towards the box would also be good. We only care about getting closer, hot/cold marco/polo kind of control. 

Area A can be marked or not. If area A is marked, then robots can find it by wandering randomly until they detect that they are in area A, and then doing a broadcast to neighbours with hop distance, neighbours broadcast, incrementing distance. Then when a robot wants to get heading towards a thing, the robot queries its neighbours and orients towards the neighbour with the lowest distance to the thing (this does run into problems if no one has seen the thing yet, or if the swarm is disconnected, such that the ones who can see the thing can't relay that information to the ones who have not heard of it yet). 

If Area A is not marked, but its location is known in a coordinate space that the robots agree on, then the robot knows its own location and the location of area A, and just rotates until it faces area A. Problem of building the coordinate space is handled by electing beacons and trilaterating off the beacons. Beacons are elected by long random backoff, followed by spreading inhibition out to N hops, so that no beacons end up near each other. 

    announceCanidacy(){
        amBeacon = maybe
        with rate 1.0; if not amSuppressed; broadcastMessage(suppress, ttl=N)
        with rate 1.0; if amBeacon == maybe; confirmDelay--
        with rate 1.0; if confirmDelay == 0; amBeacon = true
    }
    
    receiveMessage(){
        /* Get suppressed by arriving suppression messages */
        with rate 1.0, if message == suppress, amSuppressed = true, amBeacon = false, broadcastMessage(suppress, ttl = ttl-1)
    }

    electBeacon(){
        confirmDelay = N
        amBeacon = false
        amSuppressed = false
        with rate 0.001, if not amBeacon and not amSuppressed, announceCanidacy()
        with rate 1.0, receiveMessage()
    }

This is a really rough cut. I think I'm operating on the assumption here that the system is sort of adding and removing the GCPR rules to some global rule store that gets evaluated, where it might make more sense to have a global rule store that does sequencing with guards, rather than calls, so there's a guard like

    with rate 0.001; if not amBeacon and not amSuppressed; announcingCanidacy = true, count = N
    with rate 1.0; if not amBeacon and not amSuppressed and announcingCanidacy; broadcast(suppress, ttl = N) 
    with rate 1.0; if haveMessage and message == suppress; amSuppressed = true
    with rate 1.0; if not amSuppressed and announcingCanidacy; count--
    with rate 1.0; if not amSuppressed and announcingCanidacy and count == 0; amBeacon = true

This ends up describing a state machine, where each state is defined by a set of guards, and so if the program can be defined as a state machine by some intermediate process, it can be translated into a big pile of (rate;guard;action) tuples. The problem is it's not just one state machine, it's got several things going on "at once" (really kind of sequentially but stochastically (in theory...)), more like a declarative program that is a while(1) loop with a huge selection of if/elses in it. 

One thing that would be really brutal would be defining a huge state space that is essentially all logical combinations of all the variables, and only assigning actions to the ones that matter, and then mapping the current state into the action list to figure out what to do. The space should be shrunk by determining what actions need to happen and in what order, which is more a reasonable transition diagram than a N^2 array that's mostly empty. 

That actually does a really good job of linking the real system to the abstract GCPR execution machine. Asynchronous ROS calls show up at the robot and update elements of the state of the machine. The GCPR rule engine executes on its timestep, and at each timestep it gets the current state of the "world" as from the latest ROS messages, uses that to create a filter to assess which rules apply, collects all the actions that need to happen into a list and then just runs them. Maybe in random order. Once they're done, it's time for the next execution of the GCPR rule engine loop.

This also allows some degree of initialization, by having guards like

    with rate 1.0; if not isInit; isInit = true
    with rate 1.0; if not isInit; myVar = "myVar's initial value"
    with rate 1.0; if not isInit; myOtherVar = 7

So on the first execution of the GCPR loop, it gathers everything that has a guard that evaluates to true. Then it runs all of them. One of them sets isInit to true, so that on the _next_ loop, when it gathers, the initial values don't get set again. As long as nothing sets isInit to false again, nothing gets reinitialized. This is possibly asking for trouble with global variables, but since this is going to be generated code, it can be rooted out at the source. It does kind of raise the question of how isInit got set itself, though. At some level, uncaused causes are more a matter of theological concern than syntactical, and I can just design with the assumption that everything not set defaults to false. 

This also permits singleton actions, that occur only once, like so:

   with rate 1.0; if not iRanBefore_UUID_20938474492; do_stuff(), iRanBefore_UUID_20938474492 = true

So do_stuff only gets called if the unique guard hasn't been set, and sets the unique guard

Further, the actions part of the (rate;guard;action) tuple is actually an UNordered list (rate;guard;actions[]), and if there are a set of things that do need an ordering, a guard chain can set that up

   with rate 1.0; if not isInit; firstguard = secondguard = thirdguard = false; isInit = true
   with rate 1.0; if not firstguard and not secondguard and not thirdguard; first_A(), first_B(), first_C(), firstguard=true
   with rate 1.0; if firstguard and not secondguard and not thirdguard; second_A(), second_B(), secondguard=true
   with rate 1.0; if firstguard and secondguard and not thirdguard; third_A(), third_B(), third_C(), thirdguard=true