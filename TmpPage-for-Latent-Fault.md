## Terminology:
  + p_i is the period for task i (assume to be deadline as well)
  + c_i is the worst case execution time for task i
  + p_m is the period of monitoring thread
  + c_m is the WCET of the verification process
  + B_j is the buffer size in a component j for logging
  + B is max{B_j} \forall j
  + t_{evt} is the verification overhead of a single event entry
  + w_{i}^{j} is the WCET of thread i in spd j for all events
  + n_{i}^{j} is the number of events arrives in a period in component j by thread i
  + n_{m} is the number of events can be processed within in \Delta
  + r_{c} is event consumption rate
  + V_{k} is the overhead of verification for type k latent fault
  + r_{cs} is event arrival rate due to context switch
  + N is the total number of threads
  + M is the total number of components
  + \Delta is the time window in which the buffer size is investigated


## execution time

For the given <img src="http://latex.codecogs.com/png.latex?\dpi{120}&space;\fn_jvn&space;\large&space;w_{i}^j" title="\large w_{i}^j" />, we can express execution time in <img src="http://latex.codecogs.com/png.latex?\dpi{120}&space;\fn_jvn&space;\large&space;c_i&space;=&space;\sum\limits_{j=1}^M&space;n_{i}^jp_{i}" title="\large c_i = \sum\limits_{j=1}^M n_{i}^jp_{i}" />

Each thread ,say i, can execute through several components. The monitor would track the event (which can be thought as the task state changed due to its execution across different components, say by invocation/return/context switch, etc.) Thread i is supposed to be a periodic task (p_i, c_i). During its execution time c_i, it can walk through different components (and kernel), including invocation/return/preempted etc. So c_i consists of the different execution time in different component and therefore produces the event record in each component's buffer it visits. 

In each period, the max number of events that arrives in component j is given by n_{i}^j and the WCET of the thread i in component j is given by w_{i}^j. So above equation defines the total execution time of thread i in n_{i}^j for all components it can visit. In practice, this rate can be obtained from the measurement (e.g. scheduler has function sched_block, and we can track how many times it is invoked by a thread and how long it takes to execute. Then we can have the worst r_{i}^j and w_{i}^j). However, for the analysis we need some bound. Therefore we assume that the WCET of thread i in component j (w_{i}^{j} is known).

Keep this in mind: the worst case number of events not necessary implies the worst case execution time.  It is possible that a task only has a few event occurs, but each has the worst case execution time.

## buffer size
<img src="http://latex.codecogs.com/png.latex?\dpi{120}&space;\fn_jvn&space;\large&space;B^{j}&space;=&space;\sum_{i}^N&space;n_{i}^j\lceil{\frac{\Delta}{p_i}\rceil}" title="\large B^{j} = \sum_{i}^N n_{i}^j\lceil{\frac{\Delta}{p_i}\rceil}" />

<img src="http://latex.codecogs.com/png.latex?\dpi{120}&space;\fn_jvn&space;\large&space;B_{cs}^{j}&space;=&space;n_{cs}^{j}&space;=&space;2\left&space;|&space;T&space;\right&space;|" title="\large B_{cs}^{j} = n_{cs}^{j} = 2\left | T \right |" /> where T is the total number of threads within the time window <img src="http://latex.codecogs.com/png.latex?\dpi{120}&space;\fn_jvn&space;\large&space;\Delta" title="\large \Delta" />

<img src="http://latex.codecogs.com/png.latex?\dpi{120}&space;\fn_jvn&space;\large&space;B_{int}^{j}&space;=&space;n_{int}^{j}" title="\large B_{int}^{j} = n_{int}^{j}" /> which is defined as the sum of the time interrupts and some source of device interrupts over <img src="http://latex.codecogs.com/png.latex?\dpi{120}&space;\fn_jvn&space;\large&space;\Delta" title="\large \Delta" />

<img src="http://latex.codecogs.com/png.latex?\dpi{120}&space;\fn_jvn&space;\large&space;B&space;=&space;\sum_{j}(B^{j}&plus;B_{cs}^{j}&plus;B_{int}^{j})&space;=&space;n_{m}\Delta" title="\large B = \sum_{j}(B^{j}+B_{cs}^{j}+B_{int}^{j}) = n_{m}\Delta" /> where n_m is the number of events can be processed within the time window <img src="http://latex.codecogs.com/png.latex?\dpi{120}&space;\fn_jvn&space;\large&space;\Delta" title="\large \Delta" />

Assume the monitor thread is running at period p_{m} and the task i has p_{i}. So the max number the thread i can get the chance to run is \lceil{\frac{p_m}{p_i}\rceil}. Since n_{i}^j defines the number of arrival event in component j in a period p_{i}, above equation defines the following:
+ total number of arrival events by all threads in component j over \Delta. 
+ total number of events caused by all context in component j over \Delta ?
+ total number of events due to the interrupt when the current execution is in component j over \Delta
+ total number of events in the buffer over \Delta

## processing time
<img src="http://latex.codecogs.com/png.latex?\fn_jvn&space;\large&space;c_m&space;\propto&space;B" title="\large c_m \propto B" />

This basically defines the overhead of the log processing, including the latent fault verification. 
 + priority inversion detection
 + unbounded number of interrupts
 + unbounded WCET
 + (e, p, <n>) checking (e.g.deadline)
 + infinite loop detection
 + etc 

## response time analysis (need some update....)
<img src="http://latex.codecogs.com/png.latex?\fn_jvn&space;\large&space;\large&space;R^{i&plus;1}=c_i&plus;\sum_{j&space;\le&space;i}&space;\lceil&space;\frac{R^i}{p_j}&space;\rceil&space;c_j&plus;&space;\lceil&space;\frac{R^i}{p_m}&space;\rceil&space;c_m&space;&plus;&space;\sum_{j \le i}rexe_{j}(t_{lf},&space;p_m,&space;evt\_s_{i})" title="\large \large R^{i+1}=c_i+\sum_{j \le i} \lceil \frac{R^i}{p_j} \rceil c_j+ \lceil \frac{R^i}{p_m} \rceil c_m + \sum_{j \le i}rexe_{j}(t_{lf}, p_m, evt\_s_{i})" />

RTA should also consider both the monitored task set and the monitor thread. B and p_{m} will be the variable to be decided by RTA and the goal is to not miss task's deadline.

**Important and challenging**
Once the latent fault is detected, some recovery action has to be taken. However, instead of rebooting the entire service or task, it is possible to resume the execution of the task from the most recent "healthy" event entry point. For example, the most recent visit to the component j if the last visit to component j is deemed as anomaly.
We need take this into RTA along with any other recovery overhead (e.g. u-reboot and on-demand recovery if required)

**Example about how recovery fits into RTA**

<a href='http://postimage.org/' target='_blank'><img src='http://s15.postimg.org/yafgjmwy3/drawing2.png' border='0' alt="drawing2" /></a>

+ In above figure, there are 4 tasks. One monitor thread with highest priority of (p_{m}, c_{m}) and three regular tasks 1, 2 and 3 with (p_1, c_1), (p_2, c_2) and (p_3, c_3). The black dotted line is p_{m } and the down arrows represent when the event logged for the thread i in different components (e.g. j) or due to the interrupts and context switches.
+ When the monitor thread starts polling all records, it will check if any latent fault occurred. Let's say a latent fault is detected at time t_{lf} (shown in red dotted line) where an event was generated in component j by task 2 in this case. t_{lf} should be some evt_e in a component. E.g. when leaves/returns from component j, when switch to a task in component j etc.
  + For most events, there should be a pair of entry points in the buffer to indicate the start and end of the event. For example, invoke and return, invoke and leave, switch from and switch to, etc. Let's call these evt_s and evt_e
  + Find the closet evt_s from t_{lf} for different task for the same component j (red down arrow in above figure)
  + All records after t_{lf} should not be trusted anymore since the latent fault could effect them.
  + The question is where the re-execute should start from?
    + the distance between closest evt_s{i}^{j} and t_{lf} is not decided by the priority. Say, a lower priority task can have evt_s{i}^{j} earlier than a high priority task since lower one can visit the component j early and not reach evt_e{i}^{j} yet. See task 3 and its evt_s is earlier than the evt_s of task 1.
    + At first I think the re-execution should follow the running trace. For example, re-execute the task with the earliest closet evt_{i}^{j}. However, I think maybe only the re-execution part of the higher priority tasks need to be considered in RTA.

  + <img src="http://latex.codecogs.com/png.latex?\fn_jvn&space;\large&space;rexe_{j}(t_{lf},&space;p_m,&space;ce_{i})" title="\large rexe_{j}(t_{lf}, p_m, ce_{i})" /> is the re-execution overhead for task j when the latent fault is identified at t_{lf}, the closest event point is evt_s{i}^{j} and the monitor thread period is p_{m}. The re-execution parts are shown as the gray blocks in above figure.
  + Therefore , the last term in RTA equation is sum of re-execution for all higher tasks from its closet evt_s{i}^{j} point to p_{m}. 


## Something else
 + **currently it is single producer single consumer. Need multiple producer and single consumer**
 + share event RB with interrupt RB, CS RB?
 + need take the overhead of tracking/inserting event record into above formula...., really necessary?
 + how long a record can stay in the buffer before processed? (buffering time)
 + how many slots are empty? how many are occupied?
 + what happen if a thread spends much time in a component but very little, if not zero in another component?
 + the WCET of an event in a component is based on the invocation time stamp. How to measure the execution time that has no return or leaving from a component? 
 + the verification process is not round robin, instead it is a trace of execution in time.
 + can be multiple consumer threads? Each is for a buffer? Seems not necessary....
 + some application? pipeline image processing?
 + experiments: need manually introduce some latent fault

## ECRTS 2014 deadline
<a href="http://www.TickerFactory.com/">
<img border="0" src="http://tickers.TickerFactory.com/ezt/d/4;10715;451/st/20140131/e/ECRTS+deadline/k/f9c5/event.png"></a>