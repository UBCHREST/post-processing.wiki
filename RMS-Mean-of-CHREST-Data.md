The RMS/Mean of CHREST data can be calculated by either importing the ChrestData object directly or using the command line.

## As a library
```python
    # this is some example code for chest file post processing
    chrest_data = ChrestData('path/to/file.*.hdf5')

    # compute the rms/mean
    statistics_data = chrest_data.compute_mean_rms('temperature')

    if args.stats_file is not None:
        statistics_data.save('path/to/output.hdf5')

```

### As an exe
```bash
   # print help
   python chrest/chrestData.py --help

   # example input
   python chrest/chrestData.py --file=/Users/mcgurn/scratch/results/Temperature/Image*.h5 --stats=/Users/mcgurn/scratch/results/Temperature/stats.h5 --field=temperature

```