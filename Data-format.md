Data is stored on AWS Open Science Program.

The data is stored in the x-array data format on top of Zarr.

In the context of SignalStore, the [Zarr](https://guide.cloudnativegeo.org/zarr/intro.html#:~:text=The%20Zarr%20data%20format%20is,Zarr's%20unit%20of%20data%20storage.) data format is utilized to handle multidimensional labeled arrays effectively, facilitating seamless integration with SignalStore’s storage and retrieval mechanisms.

To work with Zarr data within SignalStore, you can follow these steps:
* Create or Load an xarray Dataset: Use xarray (on top of Zarr) to create a new dataset or load an existing one from a compatible file format.
* Initialize SignalStore’s UnitOfWorkProvider: Set up the UnitOfWorkProvider with the necessary MongoDB client and filesystem configurations.
* Store the Dataset: Within a UnitOfWork, add the xarray dataset to SignalStore’s data repository.
* Commit the Transaction: Commit the UnitOfWork to save the changes to the datastore.
* Retrieve the Dataset: Use SignalStore’s querying capabilities to retrieve the stored Zarr dataset as needed.