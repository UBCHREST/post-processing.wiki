This step-by-step procedure outlines the steps needed to view the twoColorPyrometry results in Visit/Paraview.

1. Generate hdf5 files.
  This step in the process converts from the MatLab data files (*.mat) to an open hdf5 file standard that can be read by Visit/ParaView.  Export the hdf5 files from MatLab using the following code snippet.  The following code sniper load the mat file and exports an hdf5 file expected by the matlabToXdmGenerator.py.
    ```matlab
    Please place code snipet here.
    ```

2. Generate XDMF files.
  The xdmf files are a txt/xml file that tells Visit/ParaView how to interpret the data in the hdf5 file.  It does **not** replace the hdf5.  