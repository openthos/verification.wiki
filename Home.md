Welcome to the verification wiki!
2016.5.16

###Domain specific languages based OS kernel modelling and verification environment in k-framework

###plan (2016.5.16-8.15)
* stage 1 project
 - implement SCPL in k, with language extension that the running of SCPL rules to filter input sequence of system calls can be simulated
 - implement BPF in k
 - implement SCPL to BPF compiler in k
 - transfer the verification implemented by the [Jitk paper](http://css.csail.mit.edu/jitk/) into k
* stage 2 project
 - modeling and verifying a given critical OS kernel module in k
 
###resources
* [k-frameworks](http://www.kframework.org/index.php/Main_Page)
* [Jitk: A Trustworthy In-Kernel Interpreter Infrastructure](http://css.csail.mit.edu/jitk/)
* [The BSD Packet Filter: A New Architecture for User-level Packet Capture](http://www.tcpdump.org/papers/bpf-usenix93.pdf)
* [K Semantics for Assembly Languages: A Case Study](https://github.com/openthos/verification/blob/master/K%20Semantics%20for%20Assembly%20Languages-A%20Case%20Study-20151123.pdf)
