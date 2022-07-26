# MLFQ and Stride Scheduling (milestone2)
For achieving good turnaround time and response time(i.e. fairness), Use both MLFQ and Stride queue in scheduling. But because of different scheduling policies, Scheduler has to do more actions(e.g. moving new process to MLFQ). In the following section, there are detail contents of implementation related to policies written in milestone1, modified or new information and how they work.

# Implementation
## Flow Chart
![os_p1_flowchart.png](https://drive.google.com/uc?id=1ZzLs9yySNU7sXNtNF2WywmnoFF1n8ie_)

## System call
- `int yield(void)` :  give up using CPU for next process
- `int getlev(void)` : get the level of current process in MLFQ
- `int set_cpu_share(int)` : request to get amount of CPU share and move current process from MLFQ to Stride queue<br>

## MLFQ and Stride queue
```c
// proc.h

struct proc {
  ...
  int tickets;		       // Amount of CPU time to use
  int lev;		       // Queue level of MLFQ
  int used_time;      	       // Current used time
  int in_mlfq;		       // Check the process is in MLFQ
  double pass;		       // Priority value to run
  double stride;	       // The value added to pass	        
};

struct queue {
  struct proc *ps[NPROC+1];    // Process list (HEAP)
  int tickets;		       // Number of tickets
  int used_time;	       // Sum of used_time
  int cnt;		       // Process count
};
```
- In struct `proc`, I add fields to work properly in MLFQ and Stride queue. And I make new struct `queue` for MLFQ and Stride queue.
- Both of two struct have fields used by MLFQ or Stride queue. Not all of fields are used in each queue.<br>
  (e.g. `used_time` field of `queue` is used only in MLFQ)
- Because MLFQ scheduling and Stride scheduling each use `lev` and `pass` by policy, Processes are managed by **min heap**.<br>

```c
// newfunc.c

int
enqueue_to_mlfq(struct proc* p)
{
  if(mlfq.cnt >= NPROC)
	return -1;

  int idx;
  idx = ++mlfq.cnt;

  while((idx != 1) && (p->lev < mlfq.ps[idx/2]->lev)) {
  	mlfq.ps[idx] = mlfq.ps[idx/2];
	idx /= 2;
  }

  mlfq.ps[idx] = p;

  return 1;
}

struct proc*
dequeue_from_mlfq(void)
{
  if(mlfq.cnt <= 0)
	return 0;

  struct proc *p;
  struct proc *tmp;
  int parent;
  int child;

  p = mlfq.ps[1];
  mlfq.ps[1] = mlfq.ps[mlfq.cnt--];
  tmp = mlfq.ps[1];

  parent = 1;
  child = parent*2;

  while(child <= mlfq.cnt) {
	if((child < mlfq.cnt) && (mlfq.ps[child]->lev > mlfq.ps[child+1]->lev))
		child++;

	if(tmp->lev <= mlfq.ps[child]->lev)
		break;

	mlfq.ps[parent] = mlfq.ps[child];
	parent = child;
	child *= 2;
  }

  mlfq.ps[parent] = tmp;

  return p;
}

int
enqueue_to_sq(struct proc* p)
{ ... }

struct proc*
dequeue_from_sq(void)
{ ... }
```
- In MLFQ, it sorts processes based on `lev` in increasing order value so that scheduler gain what has minimum `lev`<br>
  In stride queue, sorts them based on `pass` value in increasing order
- Because they use **min heap**, process index in `queue` will be changed whenever you call enqueue or dequeue<br>
- I skip below code because MLFQ and stride queue work by same mechanism excepting criteria

## How they work
```c
// newfunc.c

void
init_process(struct proc* p)
{
	p->tickets = mlfq.tickets; 
	p->lev = 0;
	p->used_time = 0;
	p->in_mlfq = 1;
	p->pass = get_min_pass();
	p->stride = TOTAL_TICKETS / mlfq.tickets;

	enqueue_to_mlfq(p);
}

void
scheduler(void)
{
  struct cpu *c = mycpu();
  c->proc = 0;
 
  for(;;){
    // Enable interrupts on this processor.
    sti();

    acquire(&ptable.lock);
    
    select_and_run(c);

    release(&ptable.lock);
  }
}
```
- Every process is made by calling `allocproc()` in `proc.c`<br>
  Thus, just before terminating the function, make scheduler register new process to MLFQ by calling `init_process()`<br>
  After that, it can be managed by MLFQ before until calling `set_cpu_share()`
- When scheduler needs to pick processes to run, It works by calling `select_and_run()` in `newfunc.c`

```c
// newfunc.c

void
select_and_run(struct cpu *c)
{
  struct proc *mp;
  struct proc *sp;

  mp = dequeue_from_mlfq();
  sp = dequeue_from_sq();

  if(mp)
	mp->stride = TOTAL_TICKETS / mlfq.tickets;

  if((mp && mp->state == RUNNABLE) && (sp && sp->state == RUNNABLE)) {
	if(mp->pass <= sp->pass) {
  	// run mp
		c->proc = mp;
		switchuvm(mp);
		mp->state = RUNNING;
		
		swtch(&(c->scheduler), mp->context);
		switchkvm();
		
		c->proc = 0;
	} else {
	// run sp
		c->proc = sp;
		switchuvm(sp);
		sp->state = RUNNING;
		
		swtch(&(c->scheduler), sp->context);
		switchkvm();

		c->proc = 0;
	}

	enqueue_to_mlfq(mp);
	enqueue_to_sq(sp);

  } else if((mp && mp->state == RUNNABLE) && (!sp || sp->state != RUNNABLE)) {
	// run mp and enqueue them
  } else if((!mp || mp->state != RUNNABLE) && (sp && sp->state == RUNNABLE)) {
	// run sp and enqueue them
  } else {
	// run nothing and enqueue them
  }
}
```
- Scheduler picks new process to run based on following criteria by calling `select_and_run()`<br>
  First of all, Get each process in MLFQ and stride queue follwing the policies<br>
  Second, Compare `pass` value of each process and run what has less `pass` value<br>
- If queue cannot get a process by `dequeue()`, chance to run is passed to another queue becuase the process is *NULL*
- If two processes are *NULL*, No processes run
- Dequeued processes **must be enqueued** in each queue because `cnt` field must be restored by calling `enqueue()`<br>
  except when a process is *NULL* or its state is not *SLEEPING*

```c
// trap.c

...
myproc()->used_time++;
myproc()->pass += myproc()->stride;

// MLFQ
if(myproc()->in_mlfq) {
	mlfq.used_time++;
	
	int lev;
	lev = myproc()->lev;
	
	if(lev == 0) {
		if(myproc()->used_time >= TA_0) {
			myproc()->lev++;
			myproc()->used_time = 0;
			yield();
		} else if(myproc()->used_time % TQ_0 == 0) {
			yield();
		}
	} else if(lev == 1) {
		if(myproc()->used_time >= TA_1) {
			myproc()->lev++;
			myproc()->used_time = 0;
			yield();
		} else if(myproc()->used_time % TQ_1 == 0) {
			yield();
		}
	} else if(lev == 2) {
		if(myproc()->used_time % TQ_2 == 0) {
			yield();
		}
	}

	if(mlfq.used_time >= BOOST_LIMIT) {
		mlfq.used_time = 0;
		priority_boost();
	}

// Stride queue
} else {
	yield();		
}
```
- In `trap.c`, check and count `used_time` of the process in MLFQ<br>
  If it's same with time quantum corresponding to level, add 1 to the `lev` of process and call `yield()`<br>
  If it's same with time allotment corresponding to level, just call `yield()` **to block** *Gaming the scheduler*
- **To block** *starvation*, If `used_time` is same with `BOOST_LIMIT`, call `priority_boost()`
- When scheduler pick a process of stride queue, just call `yield()`

```c
// newfunc.c

int
set_cpu_share(int share)
{
  if(sq.cnt >= NPROC || share <= 0)
	return -1;
  
  struct proc *p;
  int cur_t;

  int mlfq_sum;
  int sq_sum;
  
  p = myproc();
  cur_t = TOTAL_TICKETS * share / 100;

  mlfq_sum = mlfq.tickets - cur_t;
  sq_sum = sq.tickets + cur_t;

  if((mlfq_sum * 100.0 / TOTAL_TICKETS < 20.0) || (sq_sum * 100.0 / TOTAL_TICKETS > 80.0))
	return -1;

  // Initialize process
  p->tickets = cur_t;
  p->lev = 3;
  p->used_time = 0;
  p->in_mlfq = 0;
  p->pass = get_min_pass();
  p->stride = TOTAL_TICKETS / cur_t;
  enqueue_to_sq(p);

  mlfq.tickets = mlfq_sum;
  sq.tickets = sq_sum;

  mlfq.cnt--;

  return 0;
}
```
- Calling `set_cpu_share()` means moving current process to stride queue and set `share`(i.e. `tickets`)<br>
- If this action makes MLFQ share **less than 20%** or stride queue share **more than 80%**, return -1 and not work
- After caculating `share` to `tickets`, translate to stride and get minimum `pass` value from all processes<br>
  Because current process will be placed in stride queue, `p->lev` is set by `3` related to *min heap* mechanism in MLFQ<br>
  (As we don't put it out from MLFQ, just reset `p->lev` more than what MLFQ has so that it cannot run by MLFQ)

# Senario
![s1020.jpg](https://drive.google.com/uc?id=10nSYZ1ZTgnz1EvFJkGN5TQZ3AXj0ipH2)
- test_stride(10%) cnt : 50636
- test_stride(20%) cnt : 102179
- test_mlfq(MLFQ_LEVCNT) cnt : 264907, lev[0] : 1472, lev[1] : 6311, lev[2] : 257124
- test_mlfq(MLFQ_NONE) cnt : 512008

![s202040.jpg](https://drive.google.com/uc?id=11IxtSginzpvgjtmiAv67jQy8OUPOJuEV) 
- test_stride(20%) cnt : 164495
- test_stride(20%) cnt : 166495
- test_stride(40%) cnt : 421357
- test_mlfq(MLFQ_LEVCNT) cnt : 87552, lev[0] : 2837, lev[1] : 6023, lev[2] : 78692
- test_mlfq(MLFQ_NONE) cnt : 170683

![s203040.jpg](https://drive.google.com/uc?id=1UAU4K25XHv2buIS29xQZTceaR9JNMoFe) 
- test_stride(20%) cnt : 143932
- test_stride(30%) cnt : 241766
- test_stride(40%) **ignored**
- test_mlfq(MLFQ_LEVCNT) cnt : 191430, lev[0] : 2160, lev[1] : 5876, lev[2] : 183394
- test_mlfq(MLFQ_NONE) cnt : 363940

![s510yield.jpg](https://drive.google.com/uc?id=1ohBDc7yeIZgMF_XYHOEmAoGM3rGSyh47) 
- test_stride(5%) cnt : 51121
- test_stride(10%) cnt : 100931
- test_mlfq(MLFQ_LEVCNT_YIELD) cnt : 4168, lev[0] : 836, lev[1] : 2997, lev[2] : 335
- test_mlfq(MLFQ_NONE) cnt : 1019872

![s510yieldyield.jpg](https://drive.google.com/uc?id=1ohBDc7yeIZgMF_XYHOEmAoGM3rGSyh47) 
- test_stride(5%) cnt : 21137
- test_stride(10%) cnt : 42645
- test_mlfq(MLFQ_LEVCNT_YIELD) cnt : 90161, lev[0] : 522, lev[1] : 1718, lev[2] : 87921
- test_mlfq(MLFQ_LEVCNT_YIELD) cnt : 92822, lev[0] : 1371, lev[1] : 3582, lev[2] : 87869

## Result
- `portion` ratio between stride queues is maintained, but sometimes the ratio with MLFQ does not match precisely
- In MLFQ, The higher the level, The more cnt is maintained
- It works well when stride queue has 80% `portion` (i.e. edge case)
- If MLFQ works with `yield()`, It has lower `cnt` than without `yield()`<br>
  In my opinion, Because of `yield()` making MLFQ has small opportunity to run, `cnt` is not increased to expected point