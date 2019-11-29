# Next Generation

## Easy
* Easy to **Read**
* Easy to Reuse
* Easy to Reproduced  
  more egs  
  all paper cite DELTA

## Less
* **Less code**

## More
* **More Knowledge**
* More docs
* More unit test
* More domain  
  e.g. LM, BERT, GAN, VAE, unsupervised training
* More **developer**
* More company or students or new staff
* More open


## DELTA
* Embedding Layer
* Vocabulary
* Tokenizer
* Unified Text Process by csv
* upper solver to delta/
* upper ops to delta/
* remove data/feat
* refactor data/preprocesses as frontend
* code cover
* code quality

### **DELTA2**
* unified  
  code style  
  input data format  
  delta and deltann docker image  
  ci test  
* keras style  
  one solver, e.g keras solver
* online data pipeline
* model optimization
* multi-task
* horovod
* pretrain and/or fintune
* all unit test under `delta/test` dir?
* Easy to Release
  changelog generation tools
* Easy to Installation


## DELTA-NN
* all deployed by DELTA-NN  
* dpl  
  gpu, tflite, tftrt, tvm
* AB-test
* go server  
  support float input
* deployment with k8s
* core  
  tflite, tfserving, tftrt, tvm
* decoder  
  wfst, greedy, beam search
* profiler

## Optimization
* grappler
```
def GetOptimizedGraph():
  mg = meta_graph.create_meta_graph_def(graph=ops.get_default_graph())
  config = config_pb2.ConfigProto()
  config.graph_options.rewrite_options.CopyFrom(
      rewriter_config_pb2.RewriterConfig(
          constant_folding=rewriter_config_pb2.RewriterConfig.OFF,
          memory_optimization=rewriter_config_pb2.RewriterConfig.MANUAL))
  return tf_optimizer.OptimizeGraph(config, mg)
 ```
* mlir or TVM