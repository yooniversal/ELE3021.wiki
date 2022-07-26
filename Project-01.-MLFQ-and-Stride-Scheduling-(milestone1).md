# MLFQ and Stride Scheduling (milestone1)
In xv6, Its scheduler works with Round Robin(RR) algorithm which makes running each process fairly with good response time by context switch whenever allocated time is ended. Still, Because of RR algorithm, it works regardless of priority of each process, the scheduler has bad turnaround time.

So we need to consider priority in scheduling policy. That is a reason why we need to use Multi-Level Feedback Queue(MLFQ) which has multiple queues literally. And each queue has different level which means priority of scheduling. In this manner, MLFQ approximates SJF(Shortest Job First). Still, There is a problem that scheduler doesn't work fairly. By using Stride Scheduling, This problem will be solved if we combine MLFQ with stride scheduling it guarantees fairness.

# Abstraction
## Multi-Level Feedback Queue(MLFQ)
- Each queue has a different priority, time quantum and time allotment
- Process can check the level of queue by invoking system call `getlev()`
- Move a process when it uses much CPU time (spend all of time allotment)<br>
  Otherwise, It will be in the same queue
- If processes are in the same queue, apply Round Robin policy
- To prevent starvation, move all process to the highest level queue every 100 ticks (priority boost)
- MLFQ must get **at least 20%** of total CPU time<br>
  The issue which not keeps the policy like few cases of `set_cpu_share()` will be ignored.

## Stride scheduling
- Add stride value of process to pass value when the process use all of time allotment
- Whenever scheduler needs to select a process to run, Choice the process which has minimum pass value
- Stride queue can get total sum of CPU share **up to 80%**<br>
  The issue that process requests amount of CPU share exceeding the limit will be ignored
- Process can gain a certain amount of CPU share by invoking a system call `set_cpu_share()`

## Combine the stride scheduling algorithm with MLFQ
- A new process initially enters the MLFQ<br>
  If `set_cpu_share()` system call is invoked, the process will be managed by stride scheduler 
- When a process in MLFQ wants to get a certain amount of CPU share by calling `set_cpu_share()`,<br>
  The stride value will be changed because the requested share which is parameter will be converted to stride value<br>
  If it makes **exceeding to 80%** of CPU share in stride queue or **falling to 20%** in MLFQ, the system call `set_cpu_share` will be ignored<br>
  (Limit of CPU share is related to MLFQ(at least 20%) and Stride scheduling(up to 80%)) 
- The new process in MLFQ has pass value which is the same as minimum pass value of process in MLFQ and stride queue<br>
  As it has minimum pass value, It can gain the highest priority to run
- After selecting two processes from each queue by each policy, Pick the process which has smaller pass value<br>
  (Although scheduler can determine which process to run by considering pass value of all processes,<br> 
  It doesn't need to check all of them due to the policy)