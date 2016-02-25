**Dynamic Looping (Fork and Join):** Consider a warehousing use case where a big bag of weight W needs to be broken into small bags of weight less than or equal to w.  Each of these bags need to be scheduled to be packaged and shipped.

Any one writing a program would try to execute the following steps

1. Split the Items in the bag into a list of small bags L
2. for every Item in L

   2` -> (
    * a.create a new Bag
    * b.pack it
    * c.ship it)
   

3. Publish bags list information.
                            
In the above scenario number of creation,pick and pack constructs that need to be formed are available only during runtime assuming that the W, w and list of items are variables. Flux supports this out of the box.

In the above example the 2nd step in itself can be modelled as a different workflow. If it is modelled as a different workflow flux will provide constructs to aggregate the results of all the workflow instances generated as a part of 2nd step for it be available in 3rd step.

The following diagram illustrates the above scenario. Please note that the following diagram does not show case any architectural constructs like a queue or DB.

[[fork-join.jpg]]


```
public class WarehouseActivity implements Acitivity {

   private BagInformation bigBagInformation;
   private double weight
   private BagProcessor processor;


   @Execute
   public void splitBags() {

      TaskUnitResult<List<BagInformation>> smallBags = bigBagInformation.split(weight);
      processor = new BagProcessor(smallBags);
      @Wait TaskUnitResult<List<BagInformation>> processedBags = processor.processBags();   //2nd task   
       PublishBagsInformation(processedBags)      
       
   }
}



Public BagProcessor implements Workflow {

  private List<BagInformation> bagInformation;
  @Wait private List<BagInformation> newList;

  @Execute
   public List<BagInformation> processBags(){
      for(BagInformation info: bagInformation){

         // dynamic fork and join  
          TaskUnitResult<BagInformation> result1 =  info.createBag();
          TaskUnitResult<BagInformation> result2 =  info.packBag(); 
          TaskUnitResult<BagInformation> result3 =  info.shipBag();
          newList.add(bagInformation.update(result3));     
      }
      
      return newList;
   }
}

```