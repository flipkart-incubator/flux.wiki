Dynamic Fork and Join use Case: Consider a warehousing use case where a big bag of weight W needs to be broken into small bags of weight less than or equal to w.  Each of these bags need to be scheduled to be packaged and shipped.

Any one writing a program would try to execute the following steps

1. Split the Items in the bag into a list of small bags L
2. for every Item in L 
    **a create a new Bag**
    **b pack it**
    **c ship it**

3. mark as completed for W
                            
In the above scenario no of creation,pick and pack constructs that need to be formed are available only during runtime if the W, w and list of items are variables. This is what we intend to support in flux out of the box.