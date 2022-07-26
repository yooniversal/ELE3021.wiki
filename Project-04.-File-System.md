# Expand the maximum size of a file (milestone1)
In xv6, structure of inode covers 12 direct block number and 1 single indirect pointer originally. Single indirect pointer points a block which consists of pointers pointing a block directly. And double indirect pointer points a block which consists of single indirect pointers. Because of indirect pointer covers many blocks, If we expand inode to have more indirect pointers, it covers more blocks. In milestone1, we modify the structure to have **double and triple indirect pointer**.

## Implementation

### fs.h
```c
#define NDIRECT 10
#define NINDIRECT (BSIZE / sizeof(uint))
#define NNINDIRECT (NINDIRECT * NINDIRECT)
#define NNNINDIRECT (NNINDIRECT * NINDIRECT)
#define MAXFILE (NDIRECT + NINDIRECT + NNINDIRECT + NNNINDIRECT)
```
- Decrease `NDIRECT` by 2 for two indirect pointers
- Double and triple indirect pointer cover `NNINDIRECT`, `NNNINDIRECT` respectively

### inode, dinode
```c
struct inode {
  ...
  uint addrs[NDIRECT+3];
};

struct dinode {
  ...
  uint addrs[NDIRECT+3];
};
```
- Range of `addrs` is expanded for indirect pointers in `inode` and `dinode`

### bmap
```c
static uint
bmap(struct inode *ip, uint bn)
{
  ...
  if(bn < NNINDIRECT){
    // Load double indirect block, allocating if necessary.
    if((addr = ip->addrs[NDIRECT+1]) == 0)
      ip->addrs[NDIRECT+1] = addr = balloc(ip->dev);

    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[bn/NINDIRECT]) == 0){
      a[bn/NINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);

    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[bn%NINDIRECT]) == 0){
      a[bn%NINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);

    return addr;
  }

  if(bn < NNNINDIRECT){
    // Load triple indirect block, allocating if necessary.
    if((addr = ip->addrs[NDIRECT+2]) == 0)
      ip->addrs[NDIRECT+2] = addr = balloc(ip->dev);

    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[bn/NNINDIRECT]) == 0){
      a[bn/NNINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);

    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[(bn%NNINDIRECT)/NINDIRECT]) == 0){
      a[(bn%NNINDIRECT)/NINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);

    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[bn%NINDIRECT]) == 0){
      a[bn%NINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);

    return addr;
  }

  panic("bmap: out of range");
}
```
- Update `bmap()` to cover double and triple indirect pointers
- If `bn` is covered by **double indirect pointer**, its locations of each block are as follows:
  + 1st block number = `bn` / `NNINDIRECT`
  + 2nd block number = `bn` % `NNINDIRECT`
- If `bn` is covered by **triple indirect pointer**, its locations of each block are as follows:
  + 1st block number = `bn` / `NINDIRECT`
  + 2nd block number = (`bn` % `NINDIRECT`) / `NINDIRECT`
  + 3rd block number = `bn` % `NINDIRECT`

### itrunc
```c
static void
itrunc(struct inode *ip)
{
  ...
  if(ip->addrs[NDIRECT+1]){
    bp = bread(ip->dev, ip->addrs[NDIRECT+1]);
    a = (uint*)bp->data;

    for(i = 0; i < NINDIRECT; i++){
    	if(a[i]){
	    bp2 = bread(ip->dev, a[i]);
	    a2 = (uint*)bp2->data;

	    for(j = 0; j < NINDIRECT; j++){
	      if(a2[j])
		bfree(ip->dev, a2[j]);
	    }

	    brelse(bp2);
	    bfree(ip->dev, a[i]);
    	}
    }

    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT+1]);
    ip->addrs[NDIRECT+1] = 0;
  }

  if(ip->addrs[NDIRECT+2]){
    bp = bread(ip->dev, ip->addrs[NDIRECT+2]);
    a = (uint*)bp->data;

    for(i = 0; i < NINDIRECT; i++){
    	if(a[i]){
	    bp2 = bread(ip->dev, a[i]);
	    a2 = (uint*)bp2->data;

	    for(j = 0; j < NINDIRECT; j++){
	      if(a2[j]) {
		bp3 = bread(ip->dev, a2[j]);
		a3 = (uint*)bp3->data;

		for(k = 0; k < NINDIRECT; k++){
		  if(a3[k])
		    bfree(ip->dev, a3[k]);
		}

		brelse(bp3);
		bfree(ip->dev, a2[j]);
	      }
	    }

	    brelse(bp2);
	    bfree(ip->dev, a[i]);
    	}
    }

    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT+2]);
    ip->addrs[NDIRECT+2] = 0;
  }

  ip->size = 0;
  iupdate(ip);
}
```
- Update `itrunc()` to cover double and triple indirect pointers using for loop

# Implement pread, pwrite, thread-safe read and write user library (milestone2)
## pread, pwrite system call
### pread
```c
int
filepread(struct file *f, char *addr, int n, int off)
{
  ...
  if(f->type == FD_INODE){
    ilock(f->ip);
    r = readi(f->ip, addr, f->off, n); // modified
    iunlock(f->ip);
    return r;
  }
  ...
}
```
- Overall mechanism is same with `fileread()`, but offset `off` is **not modified**
- Read up to `n` bytes from `off`
- `pread()` system call uses `filepread()`

### pwrite
```c
int
filepwrite(struct file *f, char *addr, int n, int off)
{
    ...
    while(i < n){
      int n1 = n - i;
      if(n1 > max)
        n1 = max;

      begin_op();
      ilock(f->ip);
      if ((r = writei(f->ip, addr + i, off, n1)) > 0) // modified
        off += r;                                     // modified
      iunlock(f->ip);
      end_op();

      if(r < 0)
        break;
      if(r != n1)
        panic("short filepwrite");
      i += r;
    }
    ...
}
```
- Overall mechanism is same with `filewrite()`, but offset `off` is **not modified**
- Write up to `n` bytes from `off` and update `off` to `off` + return value of `writei()`
- `pwrite()` system call uses `filepwrite()`

## A thread-safe read and write user library
When we read and write the same file by using `pread()` and `pwrite()` concurrently, it cannot block race condition. Therefore, we implement a thread-safe read and write functions which can be used as user library. For covering the race condition, the thread-safe read and write functions are implemented with **reader-writer lock**.

### thread_safe guard & thread_safe_guard_init
```c
typedef struct _thread_safe_guard {
  int fd;
  rwlock_t rwlock;
} thread_safe_guard;

thread_safe_guard*
thread_safe_guard_init(int fd)
{
  thread_safe_guard *guard = (thread_safe_guard*)malloc(sizeof(thread_safe_guard));
  guard->fd = fd;
  rwlock_init(&guard->rwlock);
  
  return guard;
}
```
- Allocate `thread_safe_guard` structure and initialize
- `fd` : file descriptor
- return value : address of the allocated structure

### thread_safe_guard_pread
```c
int
thread_safe_pread(thread_safe_guard *file_guard, void *addr, int n, int off)
{
  rwlock_acquire_readlock(&file_guard->rwlock);
  int ret = pread(file_guard->fd, addr, n, off);
  rwlock_release_readlock(&file_guard->rwlock);

  return ret;
}
```
- `file_guard` : address of the guard allocated by the `thread_safe_guard_init()`
- `addr` : file address to read
- `n` : amount to read
- `off` : a location to read in the file
- return value : amount of read data

### thread_safe_guard_pwrite
```c
int
thread_safe_pwrite(thread_safe_guard *file_guard, void *addr, int n, int off)
{
  rwlock_acquire_writelock(&file_guard->rwlock);
  int ret = pwrite(file_guard->fd, addr, n, off);
  rwlock_release_writelock(&file_guard->rwlock);

  return ret;
}
```
- `file_guard` : address of the guard allocated by the `thread_safe_guard_init()`
- `addr` : file address to write
- `n` : amount to write
- `off` : a location to write in the file

### thread_safe_guard_destory
```c
void
thread_safe_guard_destroy(thread_safe_guard *file_guard)
{
  free(file_guard);
}
```
- Deallocate the `file_guard`
- `file_guard` : address of the guard allocated by the `thread_safe_guard_init()`
