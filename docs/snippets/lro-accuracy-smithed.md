??? note "LRO Positional Accuracy and Smithed Kernel Availability"

    In 2018, the LRO's Miniature Inertial Measurement Unit (MIMU) 
    was turned off.  Therefore, post-2018 LRO images have 
    increased positional uncertanties. For more info, see 
    [Where Is That Crater? Best Practices for Obtaining Accurate Coordinates from LROC NAC Data](https://iopscience.iop.org/article/10.3847/PSJ/ad54c6).
    
    Using smithed kernels helps improve accuracy for any image. 
    Smithed kernels are produced by the LOLA team, and 
    [synced manually to the ISIS kernel tree by Intuitive Machines](https://github.com/DOI-USGS/ISIS3/issues/5944#issuecomment-5198810015).
    
    Smithed kernels may not be available for the most recent images. 
    Reconstructed kernels can be used as a fallback:

    ```sh
    # If using Smithed Kernels only fails:
    spiceinit from=<lro-recent-image.cub> SPKSMITHED=TRUE SPKRECON=FALSE 

    # Use Reconstructed Kernels as a fallback:
    spiceinit from=<lro-recent-image.cub> SPKSMITHED=TRUE SPKRECON=TRUE
    ```
