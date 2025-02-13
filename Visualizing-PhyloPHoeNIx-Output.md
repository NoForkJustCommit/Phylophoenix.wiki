PhyloPHoeNIx output seamlessly integrates into [Microreact](https://microreact.org/) through their [upload portal](https://microreact.org/upload). There are up to 3 files you can upload directly from PhyloPHoeNIx output folder to Microreact:
1. \<ST\>_clean_metadata.tsv 
2. \<ST\>_phylogeneticTree.newick
3. \<ST\>_snvMatrix.tsv

Drag and drop these files into the [upload portal](https://microreact.org/upload). Make sure you set the file kind of \<ST\>_snvMatrix.tsv to matrix so MicroReact knows how to handle it.  

![image](https://github.com/user-attachments/assets/75b74b60-9f54-4a1f-a142-d82cdaeba1f4)

Click "Continue" on the pop-up window(s) to confirm that `WGS_ID` is the ID column for \<ST\>_clean_metadata.tsv and \<ST\>_phylogeneticTree.newick files. PhyloPHoeNIx will change the first column of your input metadata file to `WGS_ID` to make sure this is consistent.  

![image](https://github.com/user-attachments/assets/580198d5-a8c6-42c4-9740-59b10184a1a6)

To see the isolate names on the tree, click the "Nodes & Labels" drop-down menu in the "Tree" window and turn on the "Leaf Labels" option.  

![image](https://github.com/user-attachments/assets/1b79aa45-342d-4845-8744-6c9b293fb323)

To make the matrix easier to assess, click the "Labels" drop-down menu in the "Matrix" window and turn on the "Show Values" option.  

![image](https://github.com/user-attachments/assets/0ae73681-5141-4b06-b239-38d6b20176b3)

If you provided dates and want to add a timeline to the Microreact window, start by clicking the white pencil icon on top right corner of the website. A square window outline will appear, drag and drop the window wherever you want to have the timeline displayed in the Microreact window. Next, in the drop-down menu click on "Create new Timeline". 

![image](https://github.com/user-attachments/assets/feb06e4b-1476-43a4-9b54-be701caf3b7f)

A new pop-up window will appear and you need to select "One Column: Formatted Values" as all the date information is in one column. Next, in the "Temporal Data Column" click "date" so that we tell Microreact that our timeline information is in the "date" column. 

![image](https://github.com/user-attachments/assets/21cd2033-45ab-4714-aa22-38a82b464259)

By default, Microreact colors the isolates in all windows by the first column in the metadata file which should be "FastANI_Organism" or "" as this is information added by PhyloPHoeNIx. To change this, start by clicking the white "eye" icon on the top right of the Microreact window. A drop-down menu will appear and once you click on "Colour Column" you will see the choice of all columns in your metadata column to pick from that will color your isolates by.  

![image](https://github.com/user-attachments/assets/e930c6b4-798d-4b38-b9fe-0c66847e7527)