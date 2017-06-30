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
## Pybossa Importers
  * Tasks can be imported by using CSV file or google spread sheet
      -  Google Spreadsheet
          - The Questions and URLs of tasks can be specified in the Google spreadsheet.Internally it converts into JSON object and stores in the database.
      -  CSV url
          - The Questions and URLs of tasks can be specified in the Comma separated values.Internally it converts into JSON object and stores in the database.

## Local Importer
 
  -  Local Importer is custom importer which can take the files from the local machine.We can upload the files
     in the format of zip and tar.gz only.In this compressed file, we can put files in any hierarchy.

     The **Local Importer** internally classify the files into four categories like images, videos, documents 
     and audios. And it deletes the unnecessary files.And classified files will be stored on the server.It will count 
     the number of files in each category and display it to the user.The user has the choice to select the files 
     which have to upload.User should select at least one of the category.If the user did not choose any one of 
     the file then it will again redirect to page where we can upload the files.

     In the **Local Importer**, we have the graphical user interface for the writing questions for tasks which 
     were uploaded.
     We can add the multiple choice questions or normal questions.We can add as many questions we need for each
     category.

     **Note** : If the questions uploaded already for a particular category then it will not ask for that
     corresponding category.We can edit those questions in **Edit Question** module if the project is in the
     **draft stage**. 
## Adding Tasks to the project By Using Pybossa Importers
   * If you are in the home page then follow the below steps.
       - Click on your name which is in the right corner of the navigation bar.
       - Click on My Projects and select the project which is in the **draft** stage.Click on **MORE INFO**
   * Now you can see navigation menu on the left side
   * Click in the **Tasks** link which is on the left side local navigation menu.
   * You can many cards on this page. Then select the **Import Task** card.Click on **IMPORT** link.
   * Choose the any of the Importer card.And click on *Import Data*.It will navigate into the corresponding 
     Importer page.Select the Google spreadsheet or CSV file.
   * Click on the **Import** button. That's it will import all tasks which you specified in the corresponding file.

## Adding Tasks to the Project By Using Local Importer

   * By default, After creating the project it automatically redirects to the **Local Importer**.other wise if 
     you want to upload the tasks for the second time then follow the below steps.
         *   If you are in the home page then follow the below steps.othewise Click on the "Draft project, complete it!" button
              - Click on your name which is in the right corner of the navigation bar.
              - Click on My Projects and select the project which is in the **draft** stage.Click on **MORE INFO**
              - Now you can see navigation menu on the left side
              - Click in the **Tasks** link which is on the left side local navigation menu.

       - Now you can see the **Import tasks** cart. Click on **Import** link.
       - Choose the Local **Importer** cart.And click on **Import Data** link.
   * Upload the file which is in zip or tar.gz.
   * Choose the files which you want to crowdsource.
   * Write the question for those corresponding files.we can add multiple choice questions also.
  
   