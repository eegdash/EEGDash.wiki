Data is stored on AWS Open Science Program.

The data is stored in the x-array data format on top of Zarr.

In the context of SignalStore, the [Zarr](https://guide.cloudnativegeo.org/zarr/intro.html#:~:text=The%20Zarr%20data%20format%20is,Zarr's%20unit%20of%20data%20storage.) data format is utilized to handle multidimensional labeled arrays effectively, facilitating seamless integration with SignalStore’s storage and retrieval mechanisms.

To work with Zarr data within SignalStore, you can follow these steps:
* Create or Load an xarray Dataset and store it on S3.
* Initialize SignalStore’s to create the necessary MongoDB record pointing to the S3 file.

This is done in this [script](https://github.com/sccn/EEG-Dash-Data/blob/b741c5a27b4ed48dea06f058948258d2a2bc5818/eegdash/signalstore_data_utils.py#L158) (the attributes contain the location on S3 to store the file). 