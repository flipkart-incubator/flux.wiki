Consider the example of a Resource allocator below that needs to allocate N resources with a batch size of B.
If each batch can be executed independently, it makes sense to do it in parallel using Flux tasks


num_batches := N/B
for batch_num in num_batches
  new Task() {
     execute() {
       allocate(batch_num)
     }
  }
end

In Flux, each task unit can be executed independently on any of the available worker node. 

