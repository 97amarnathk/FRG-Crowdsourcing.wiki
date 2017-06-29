## Project
   The project is a collection of tasks. It should have the unique name.
### Steps to create the project
   * Click on the **create** menu on the top of the navigation bar.
     Fill the details of the project.
   * Click on the **create** button.
     It will redirect to the update page where we can change our project details.
     we can set many changes like Allowing  Anonymous Contributors, setting a password for the project.
   * Click on the **save the changes** button.
     That's it. you have successfully created the project.
## Tasks
  *  Each project has the set of tasks that can be distributed among several users.tasks are basically 
    images, documents, videos and audios.Each task should be associated with the question set(it may be more than one).
  *  We can import the tasks by using many importers.There are many pybossa importers are available like
     Google Drive Spreadsheet and CSV.And there is newly added custom importer is available that is 
     **Local Importer**.

### Local Importer
 
     **Note** : You can edit the questions when the project is in the only draft stage.
     Local Importer is custom importer which can take the files from the local machine.We can upload the files
     in the format of zip and tar.gz only.In this compressed file, we can put files in any hierarchy.

     **The Local Importer** internally classify the files into four categories like images, videos, documents 
     and audios. And it deletes the unnecessary files.It will count the number of files in each category and 
     display it to the user.The user has the choice to select the files which have to upload.

     In this importer, we have the graphical user interface for the writing questions for tasks which were uploaded.
     We can add the multiple choice questions or normal questions.We can add as many questions we need for each
     category.
     **Note** : If the questions uploaded already for a particular category then it will not ask for that
     corresponding category.We can edit those questions in **Edit Question** module if the project is in the
     **draft stage**. 

## Adding Tasks to the Project By Using Local Importer

   * By default, After creating the project it automatically redirects to the **Local Importer**.other wise if 
     you want to upload the tasks for the second time then follow the below steps.
       - Click on the **Draft project, complete it!** button.
       - Now you can see the **Import tasks** cart. Click on **Import** link.
       - Choose the Local **Importer** cart.And click on **Import Data** link.
   * Upload the file which is in zip or tar.gz.
   * Choose the files which you want to crowdsource.
   * Write the question for those corresponding files.we can add multiple choice questions also.
## Editing Questions for tasks which were uploaded by using **Local Importer**

   **Note** : You can edit the questions when the project is in the only draft stage.
   * Click on the **Draft project, complete it!** button
   * Choose the **Questions Editor for the Local Importer** cart. And click on the Edit questions.
   * Now you can do CRUD (create, read , update ,delete) operations on those questions.
   * Click on **submit** to save the changes.  
   