## **Topic : Big Data Programming - Cloudera Configuration**
**Problem1**: Append two given Data Sets and store into HDFS
**Inputs**: shakespeare.txt, word_list.txt
**output**: 
![](https://github.com/charantej224/icp1_cloudera_hue_configuration/blob/master/documentation/1.JPG)
![](https://github.com/charantej224/icp1_cloudera_hue_configuration/blob/master/documentation/2_push_append_file.JPG)

**Problem2**: View appended file from HUE
**Inputs**: appended shakespeare.txt
**output**: 
![](https://github.com/charantej224/icp1_cloudera_hue_configuration/blob/master/documentation/3_viewing_hue.JPG)
![](https://github.com/charantej224/icp1_cloudera_hue_configuration/blob/master/documentation/4_appended_File.JPG)
![](https://github.com/charantej224/icp1_cloudera_hue_configuration/blob/master/documentation/5_firstpart_appendedFile.JPG)
![](https://github.com/charantej224/icp1_cloudera_hue_configuration/blob/master/documentation/6_lastPart_appendedFile.JPG)
**Problem3**: extract top 5 and bottom 5 lines and create a new data file
**Inputs**: appended shakespeare.txt
**output**: truncated_file.txt
![](https://github.com/charantej224/icp1_cloudera_hue_configuration/blob/master/documentation/7_three_datasets_truncated.JPG)
**Problem4**: append the three data sets
**Inputs**: shakespeare.txt, word_list.txt,truncated_file.txt
**output**: appended shakespeare.txt in HDFS 
![](https://github.com/charantej224/icp1_cloudera_hue_configuration/blob/master/documentation/8_mergeFile.JPG)
