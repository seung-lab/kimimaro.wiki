# Skeletons for the People! 

Kimimaro is designed to mass produce skeletons at low compute cost. Here's an example calculation for the cost of running Kimimaro on a petavoxel of connectomics data at mip 3 on Google Compute Engine + Google Cloud Storage. Prices for AWS would be similar but are less predictable because of spot pricing.  

```
1 Petavoxel = 200,000 x 200,000 x 25,000 voxels at 4x4x40 nm resolution  
MIP 3 (typically 32x32x40 nm) =  25,000 x 25,000 x 25,000 voxels = 15.6 TVx  
Using 512x512x512 voxel tasks = 116,416 tasks  
  
Cloud computing using preemptible instances = $0.01 to $0.02 per vCPU/hr  
Typical task time = 30 min (data dependent, can range from seconds to hours, make sure you test!)  

Compute Time Cost = (116,416 tasks) * (30 min / 60 min/hr) * (0.01 to 0.02 $/hr)   
                  = $582 to $1164

Assuming image chunks stored as 128x128x64:

15.6 TVx / (128x128x64 voxels/file) = 14.9 million files
14.9e6 files * ($4 per ten million files) = $5.95

Assume 500M segmentation labels are fractured into 2 billion fragments via chunking:
2B PUT requests * 5 $/million PUTs = $10000

First pass approximate cost $10000 to $12000.

Post-processing follows and is also dominated by file creation. Since you'll make 1 
file per label, the cost is about:

500M files * (5 $/million) = $2500

Total should be < $15k, but job misconfigurations can balloon that. 
```

Of course your milage may vary. Make sure you perform experiments on your own hardware and use prices applicable to them. Obviously, the biggest cost is file creation and we're working on ways to reduce that soon. Stay tuned.

If you think these numbers are too steep "for the people", you should have seen what they used to be: >$80k to >$500k. 

Also of course, these are example calculations and not any kind of guarantee. 

**Process petascale datasets at your own risk!**  

