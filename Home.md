# llama.cpp-SelectiveKV
basic idea: create a flag to allow for setting the KV cache of any layer to an arbitrary value using RegEx in a similar fashion to how --override-tensor is used to selectively offload parts of the model to specific devices. 

the use case for this would be for example to allow for setting the KV cache of all layers bar one to X value, whilst the exception would be set to the maximum trained context of the model. conceptually this would be similar to Memorizing Transformers, except the whole context would be differentiable and thus back propagatable. it is probable that best performance would be found in either A) a model that was pre-trained with this KV cache setup in mind or B) finetuned to operate with its KV cache structured like this.
