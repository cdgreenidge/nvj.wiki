Design notes:
- Want a "Connection" class that abstracts away the kernel. Should be created with a kernel id, and should be able to execute text. 
- Want a function that gets id/purpose pair for all living kernels, sorted by start time
- Want a "connect" vim command that connects the current buffer to the most recent kernel
- Want an "execute buffer" vim command that sends the current buffer to the connected kernel
- Want an "execute cell" vim command that sends the current cell to the connected kernel
- Expand connect vim command to pop up a menu of kernel/purpose pairs

# Kernel class notes
Kernel class:
- Represents a (possibly dead) kernel
- Attributes
  - ID
  - Time started
  - Human name (override __str__)
  - connection.json contents
- Methods
  - is_alive()

- Function to construct Kernel class from path to connection file
- Function to get all connection files
- Function to get living kernels, sorted by time started

# Connection class notes
- Has a kernel
- Can send a string of code to the kernel (throws error if failed)