This article shows and describes the metrics collected from the Document Server that can be visualized using Graphana, for instance.

The metrics include the following sections with corresponding data

![image](https://user-images.githubusercontent.com/51915876/165543252-b5af9c29-4e97-486e-a00a-90f62b7d3d8d.png)


### Connecting

- Number of connections established in editing mode
- Number of connections established in viewing mode
- Total number of connections established (the total number of connections for viewing and editing)
![image](https://user-images.githubusercontent.com/51915876/165540237-681ed195-d952-4eeb-85ba-c7ddfc17a130.png)


### Opening

- Average time it takes to open documents 
- Number of opened documents at the moment
![image](https://user-images.githubusercontent.com/51915876/165540921-ec1ab516-9659-499b-a83c-fd502fa05ceb.png)


### Downloading

- Average download time of documents
- Number of downloaded documents
![image](https://user-images.githubusercontent.com/51915876/170684592-6359fb6e-5127-45e4-b631-8732e4ded594.png)


### Converting Documents

- Average conversion time of documents
- Number of conversions
- Quantile (0.5/0.9/0.99). This means that we exclude 1%, 10%, 50% of the highest values respectively, the rest are within either 1 or 3 seconds which is shown on the corresponding quantile graph. 

![image](https://user-images.githubusercontent.com/51915876/170685880-47a7fc8f-c1e0-4a43-8b7e-56c8c5fba129.png)


### Converting Process

- Average conversion time. This is the average time it takes to perform any conversion task (x2t usage). Can be used to check if there are any delays with conversion.
- Number of conversions. This is the number of such conversions performed. Can be used to have a general clue on how many conversions occur.
- Quantile (0.5/0.9/0.99). This means that we exclude 1%, 10%, 50% of the highest values respectively, the rest are within either 1 or 3 seconds which is shown on the corresponding quantile graph. 
![image](https://user-images.githubusercontent.com/51915876/165540614-4d1995f3-67c0-43aa-b6f9-3dccee7ba2cf.png)


### Authorizations

- Average authorization time
- Number of authorizations
 
By authorization here we mean the actions that are performed during the connection establishment. The most important here is the token checks (from the document management system / integrator) and launch of files conversion. 
Thus, these two metrics provide the average time it takes to perform these authorizations and their number.
![image](https://user-images.githubusercontent.com/51915876/165540778-6c74013d-01e4-41ab-9aa1-adb5ccfac765.png)


### Get lock

- Average time to obtain locking of items in documents when editing
- Number of locked items in documents when editing

By Get Lock we mean an internal editor command which blocks documents contents, it is mainly used when 'strict' co-editing mode is selected in the editor interface.
![image](https://user-images.githubusercontent.com/51915876/170684668-6637b616-5f79-45fb-b41b-ba9d2f440d77.png)


### Saving Changes

- Average time to save changes in documents
- Number of document saves
![image](https://user-images.githubusercontent.com/51915876/170684643-91534977-f460-4ff3-a3af-6fd434834331.png)


### Uploading Images

- Average time to open documents with images
- Number of opening image documents
![image](https://user-images.githubusercontent.com/51915876/170684746-53482fd5-b97e-493c-882e-26329ea87939.png)
