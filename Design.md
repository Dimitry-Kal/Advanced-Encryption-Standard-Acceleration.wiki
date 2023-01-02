# Fully Pipelined Architecture
In pipelining, registers are inserted between each combinational processing element so that each input data block can be processed simultaneously in each processing element. This allows for an overall higher throughput (since the data is processed simultaneously without overhead), however, a delay that is linearly proportional to the pipeline depth is anticipated.

![aes-pipe](https://user-images.githubusercontent.com/62886215/210190488-e7a76afa-f6ab-4ea7-abfb-2afce836213b.PNG)

# Loop Unrolled Architecture
In contrast to pipelining, loop unrolling involves a single combinational processing element with data fed-back at every clock cycle. Input to output delay of this type of architecture is similar to that of the pipelined architecure. However, area and throughput are orthogonal. 

![non-pipe](https://user-images.githubusercontent.com/62886215/210194395-0b8862a5-102d-4246-8cde-a8f7fa1c69fb.png)
