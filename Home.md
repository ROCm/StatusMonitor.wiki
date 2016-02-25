The tool will allocate most of the GPU memory to stress the memory units, but also run enough work to stress all the compute parts of the GPU in a single iteration.

The computation done on GPU is based on random data and it controls the result at the end of each iteration.
This simple tool can be used to check if the hardware and software components are working correctly.

If a problem is detected on a specific GPU, the tool will tell you on which PCIE slot the faulting GPU is plugged in. 
You can then perform specific test on this GPU. For example putting it on another system, checking the GPU is correctly cooled down or contact your AMD resellers for more information.