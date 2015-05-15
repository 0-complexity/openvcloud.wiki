# test env
- HP blade system (ssd only): CPU nodes
- storage nodes (SATA disks): stor nodes

# bootstrap principle (how to get base to start from)
- @ys for physical install of CPU node
- @ys for attachment of physical disks to CPU node (coming from stor nodes) as required for test
- stor nodes expose ISER or SRP volumes or ataOE (FULL RAW DISKS !!!), best to use IB
    - do not reinstall stor nodes
- goal
    - 1 @YS configures 4 cpu nodes + 8 disks connected per cpu node, this is right configuration to test our first hyperconverged infrastructure, the result is 1 SSH key connection to all 4 cpu nodes
    - management on MS1 through @ys