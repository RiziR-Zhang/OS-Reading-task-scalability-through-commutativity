# The Scalable Commutativity Rule Designing Scalable Software for Multicore Processors
## 核心思想
本论文（下称 commutativity）提出：操作系统的可扩展性源于可交换性。
如果两个操作指令可交换，则可运行于不同的核心上，获得可并行性（即意味着可随着多核性能线性扩展）。
反之，则需要通信（或者上锁）。
本文提出和证明了相关论述、辅以案例讲解、设计并实现了可扩展性极强的 xv6 操作系统（99%+ 的 POSIX 指令可交换）、与 Linux 系统（该值在 60%-70%）做了对比、开发了可交换性检测工具。

## introduction
本工作形式化（建模）了长期依靠直觉、实验和人工工作完成的多核可扩展性和性能
嚯嚯还有打字包看的：炮打 POSIX open: it's now a burden
接口设计者也要负责：接口的定义对可扩展性有指向性的影响：即接口的定义能够提示有扩展性的设计；定义者在有能力的情况下应当选择有扩展性倾向的接口定义
可交换的设计就一定对应存在可交换即可扩展的实现。有时可交换在数学意义下的定义已不能满足我们（操作系统）的需求，为此提出了更强的交换定义：SIM commutativity
> The scalable commutativity rule leads to a new way to design scalable software: analyze
the interface’s commutativity; if possible, refine or redesign the interface to improve
its commutativity; and then design an implementation that scales when operations
commute.