# Final Report

## Acceleration
> nand2teris
### Hack CPU Speed Problem

#### 1. Memory is composed of _Register_ and _Control Unit_
> * Using Register -> **Expensive**
> * Replace with DRAM -> **Speed Reduction**

#### 2. Lack of _Multiplication_ & _Division_ & _Floating point_
> * Using Assembly Language -> **Speed Reduction**

#### 3. Ripple Carry Adder ; RCA in ALU
> * N-bit processor -> N full adders must be connected in series
> * Goo through N layers to complete (one by one) -> **Speed Too Slow**

### Solution
#### 1. Add _Multiplication _& _Division_ circuit
#### 2. Add _Floating point_ circuit
#### 3. Ripple Carry Adder (RCA) replace with Carry-Lookahead Adder (CLA)
> RCA

![RCA](https://github.com/Akoko95/co110a/blob/master/photo/Report/RCA.png)

> CLA

![CLA](https://github.com/Akoko95/co110a/blob/master/photo/Report/CLA.jpg)

#### 4. Inclusive Multilevel Cache
> * Chances of reducing access to slow components through _CACHE_
```
Cache（L1-L3：SRAM、L4：DRAM）
(L1) – Usually accesses only take a few cycles, usually tens of KB.
(L2) – About 2 to 10 times higher latency than L1, usually a few hundred KB or more.
(L3) – Higher latency than L2, usually on the order of MB.
(L4) (not necessarily) – DRAM external to the CPU, but faster than main memory.
```

#### 5. Add Register

#### 6. Parallel Computing
> A type of computation in which many calculations or processes are carried out simultaneously.

* Pipeline
1.  A technique for implementing instruction-level parallelism within a single processor. 
2.  Pipelining attempts to keep every part of the processor busy with some instruction by dividing incoming instructions into a series of sequential steps (the eponymous "pipeline") performed by different processor units with different parts of instructions processed in parallel.

> Basic five-stage pipeline

![RISC](https://github.com/Akoko95/co110a/blob/master/photo/Report/RISC.png)

* Simultaneous multithreading ; SMT
>  A technique for improving the overall efficiency of superscalar CPUs with hardware multithreading. SMT permits multiple independent threads of execution to better use the resources provided by modern processor architectures.

* Hyper-Threading ; HT
>  Intel's proprietary simultaneous multithreading (SMT) implementation used to improve parallelization of computations (doing multiple tasks at once) performed on x86 microprocessors.

* Screen Drawing to GPU
> GPU -> A core has many ALUs  vs.  SMT -> Each core has only one ALU

### References
* Teacher's course content
* [Teacher's PPT](https://www.slideshare.net/ccckmit/ss-85466673)
* [RCA & CLA](https://zh.wikipedia.org/wiki/%E5%8A%A0%E6%B3%95%E5%99%A8)
* [RCA](http://nfudee.nfu.edu.tw/ezfiles/43/1043/img/326/dc7.pdf)
* [CLA](https://www.tspweb.com/key/verilog%E5%8A%A0%E6%B3%95%E5%99%A8%E8%AE%BE%E8%AE%A1.html)
* Cache, Parallel Computing, Pipeline, SMT, Hyper-Threading from Wiki
***

## RISC-V
> An open standard _instruction set architecture_ (ISA) that began in 2010 and is based on established _reduced instruction set computer_ (RISC) principles.

###  _RISC_ ; Reduced Instruction Set Computer
### Pros and Cons

#### Pros

##### 1. _Open Source_ instruction set

##### 2. _Open architecture_
> Enables developers to use it **Flexibly** for product design.

##### 3. _Low power_ consumption
> Apply in **Low-power** application: IoT, 5G...

##### 4. _Simple_ architecture, Command _length is fixed_

#### Cons

##### 1. Complex instructions require more small instructions -> program becomes _larger_

##### 2. Memory takes up _more space_

##### 3. _Longer_ lengths

##### 4. = 2.+ 3. -> _Take more time to load_ from memory to the processor


###  _ISA_ ; Instruction Set Architecture
> An abstract model of a computer. 
> A device that executes instructions described by that ISA, such as a central processing unit (CPU), is called an implementation.

In general, an ISA defines the supported **instructions, data types, registers, the hardware support for managing main memory, fundamental features** (such as the _memory consistency, addressing modes, virtual memory_), and the input/output model of a family of implementations of the ISA.



### References

* [RISC-V](https://zh.wikipedia.org/wiki/RISC-V)
* [RISC](https://en.wikipedia.org/wiki/Reduced_instruction_set_computer)
* [ISA](https://en.wikipedia.org/wiki/Instruction_set_architecture)

***

## x86
### CISC
* Complex instruction set computer
* The number of instructions is large and complex
* The word length of each instruction is not equal, and the computer must interpret it
* Higher power consumption

### RISC vs. CISC
![RISC-CISC](https://github.com/Akoko95/co110a/blob/master/photo/Report/RISC-CISC.jpg)

### References
[x86](https://en.wikipedia.org/wiki/X86)
[CISC](https://zh.wikipedia.org/wiki/%E8%A4%87%E9%9B%9C%E6%8C%87%E4%BB%A4%E9%9B%86%E9%9B%BB%E8%85%A6)
[CISC/RISC](https://www.microcontrollertips.com/risc-vs-cisc-architectures-one-better/)