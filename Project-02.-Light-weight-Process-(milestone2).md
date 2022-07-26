# Implementation : POSIX thread
### proc.h
```c
struct proc {
  ...
  int is_thread;		// Whether current process is thread
  int tid;			// Thread id
  int tcnt;			// Thread count
  int made_thd;			// Whether current process made own thread
  struct proc *master;		// Master thread
  void *ret_val;		// Return value of thread
  uint stack;			// Stack start address
  int stack_id;			// Stack index
  int used_all_time;		// Whether use all of the time allotment
  int searched;			// Index of used thread lastly
};
```
* Add some fields in `proc` struct for LWP
* Each LWP has independent stack which is changed whenever execute next LWP or process and `context`<br>
  If stack area is allocated on the thread, `stack` field represents where it is located<br>
  `stack_id` field references global variable `stack_st` in `proc.c` which means whether certain stack area is used<br>
* `master` field points master process<br>
  If A thread makes B thread, then B thread's `master` **does not** point A thread, but `master` of A thread<br>
  After that, A and B thread have same `master` process

<br>

`thread_create()`, `thread_exit()` and `thread_join()` are implemented in `proc.c`.
### Create - thread_create()
```c
// new thread cannot be allocated
if((np = allocproc()) == 0) {
    return -1;
} 

acquire(&ptable.lock);

// choose stack area to allocate for new thread
for(i=0; i<NPROC*30; i++) {
    if(stack_st[i] == 0)
	    continue;

    stack_st[i] = 1;
    sidx = i;	

    break;
}

if(sidx == -1)
    panic("cannot allocate stack");

...
```
* If new thread cannot be allocated, stop immediately and return -1
* Find empty area of stack by checking `stack_st` and update `sdix` thereafter<br>
  If all of stack is used, do not proceed

```c
// update fields of new thread
np->stack_id = sidx++;
np->stack = curproc->master->sz + (uint)(2*PGSIZE * sidx);

np->tickets = curproc->master->tickets;
np->lev = 0;
np->in_mlfq = curproc->master->in_mlfq;

np->pid = curproc->master->pid;
np->tid = nextthd++;
np->is_thread = 1;
np->master = curproc->master;
np->pgdir = curproc->master->pgdir;
*np->tf = *curproc->master->tf;
np->cwd = curproc->master->cwd;  

*thread = np->tid;

// allocate user stack
if((np->sz = allocuvm(np->pgdir, np->stack, np->stack + 2*PGSIZE)) == 0) {
    panic("cannot allocate ustack");
    np->state = UNUSED;
    return -1;
}

clearpteu(np->pgdir, (char*)(np->master->sz - 2*PGSIZE));

// set argument for start_routine function
sp = np->sz;
sp -= 8;
ustack[0] = 0xffffffff;
ustack[1] = (uint)arg;
  
if(copyout(np->pgdir, sp, ustack, 8) < 0) {
    panic("cannot copy ustack");
    return -1;
}

np->tf->eip = (uint)start_routine;
np->tf->esp = sp;

// initalize file descriptor
for(i=0; i<NOFILE; i++)
    if(np->master->ofile[i])
	np->ofile[i] = filedup(np->master->ofile[i]);

safestrcpy(np->name, np->master->name, sizeof(np->master->name));

np->state = RUNNABLE;
thd_cnt++;
curproc->master->tcnt++;
curproc->master->made_thd = 1;

release(&ptable.lock);
```
* Update fields of new thread<br>
  Share or copy some fields `pgdir`, `tf`, `cwd`, and `name` with master process<br>
* Allocate 2 pages of user stack and use one for user stack and another for guard page
* After finishing `thread_create()`, run `start_routine()` with argument `arg`
* Change state of new thread to `RUNNABLE` so that can run it
* Return 0 if successful, or -1 otherwise

### Exit - thread_exit()
```c
if(thd_cnt <= 0) return;

acquire(&ptable.lock);

struct proc *curproc = myproc();
int fd;

// initialze file descriptor
for(fd=0; fd<NOFILE; fd++)
    if(curproc->ofile[fd])
	    curproc->ofile[fd] = 0;

curproc->cwd = 0;

// wake up sleeping thread in thread_join()
wakeup1(curproc->master);

curproc->state = ZOMBIE;
curproc->ret_val = retval;
curproc->master->tcnt--;
thd_cnt--;

sched();

// after executing sched(), this line must not be executed
panic("exit ZOMBIE thread");
```
* Because `thread_exit()` makes thread's state to `ZOMBIE`,<br>
  the thread is waiting in `thread_join()` which searches thread having `ZOMBIE` state
* Save argument `retval` at `ret_val` of new thread

### Join - thread_join()
```c
struct proc *curproc = myproc();
struct proc *p;

// must executed by master process
if(curproc->master != curproc)
    return -1;

acquire(&ptable.lock);

for(;;) {
  // find expected thread
  for(p=ptable.proc; p<&ptable.proc[NPROC]; p++) {
	if(p->tid != thread || p->is_thread == 0 || curproc->pid != p->pid || p->state != ZOMBIE)
		continue;

	*retval = p->ret_val;
	p->ret_val = 0;

	deallocuvm(p->pgdir, p->stack + 2*PGSIZE, p->stack);
	kfree(p->kstack);
	p->kstack = 0;
	p->sz = 0;
	p->state = UNUSED;
	p->pid = 0;
	p->parent = 0;
	p->killed = 0;
	p->name[0] = 0;

	p->tickets = 0;
	p->lev = 0;
	p->in_mlfq = 0;

	stack_st[p->stack_id] = 0;

	p->is_thread = 0;	
	p->tid = 0;
	p->master = 0;
	p->stack = 0;
	p->stack_id = 0;
	p->used_all_time = 0;

	release(&ptable.lock);		
	return 0;
  }

  // master process is termineted
  if(curproc->killed) {
	release(&ptable.lock);
	return -1;
  }

  // sleep until thread state is ZOMBIE
  sleep(curproc, &ptable.lock);
}

release(&ptable.lock);
return -1;
```
* `pthread_join()` must be executed by **master process**, too
* Find `thread` and clear the fields of it<br>
  If current process is already killed, then stop searching
* Save `ret_val` of `thread` at `retval`
* Return 0 if successful, or -1 otherwise