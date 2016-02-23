**Dynamic Looping (Fork and Join):** Consider a warehousing use case where a big bag of weight W needs to be broken into small bags of weight less than or equal to w.  Each of these bags need to be scheduled to be packaged and shipped.

Any one writing a program would try to execute the following steps

1. Split the Items in the bag into a list of small bags L
2. for every Item in L
    * a.create a new Bag
    * b.pack it
    * c.ship it

3. Publish bags list information.
                            
In the above scenario no of creation,pick and pack constructs that need to be formed are available only during runtime assuming that the W, w and list of items are variables. This is what we support in flux out of the box.

In the above example the 2nd step in itself can be modelled as a different workflow. If it is modelled as a different workflow flux will provide constructs to aggregate the results of all the workflow instances generated as a part of 2nd step for it be available in 3rd step.

The following diagram illustrates the above scenario. Please note that the following diagram does not show case any architectural constructs like a queue or DB.


![](http://howtodoinjava.com/wp-content/uploads/2014/05/fork-join-framework.png)