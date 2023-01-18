This step-by-step procedure outlines the steps needed to view the twoColorPyrometry results in Visit/Paraview.

1. Generate hdf5 files
  This step in the process converts from the MatLab data files (*.mat) to an open hdf5 file standard that can be read by Visit/ParaView.  Export the hdf5 files from MatLab using the following `twoColoPyrometry/conv2hdf5.m` MatlabFile.  The working directory for this code must be set to the folder containing all of the temperature*.mat files.  This will iterate over each temperature*.mat file and produce a temperature*.h5 for each file. 
  
2. Generate XDMF files
  The xdmf files are a txt/xml file that tells Visit/ParaView how to interpret the data in the hdf5 file.  It does **not** replace the h5 file, both are needed.  Pass each h5 file or files (using a wild card) to the converter.
    ```bash
    python matlabToXdmfGenerator.py --file=/Users/mcgurn/scratch/results/temp/temperature*.h5
    ```

3. Open the XDMF files
  Open the XDMF files using Visit or ParaView.