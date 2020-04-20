![](https://github.com/SgnvJaber/Blend.Ar/blob/master/Use%20Case-Diagram.png?raw=true)
<table>
<tr>
    <th><h3>Use Case</h3></th>
    <th><h3>Description</h3></th>
  </tr>
  <tr>
    <td><b>Log-in</b></td>
    <td><b>The Users/Admin will be able to sign in to the site,and access members features.</td>
  </tr>

  <tr>
    <td><b>Solve Exam</b></td>
    <td><b>The users will be able to solve posted exams.</b></td>
  </tr>
  <tr>
    <td><b>Record Audio</b></td>
    <td><b>Both Admin and Users will be able to record their voice,post a recording.</b></td>
  </tr>
<tr>
    <td><b>Listen to recording</b></td>
    <td><b>Both Admin and Users will be able to listen to posted recording.</b></td>
</tr>
<tr>
    <td><b>Contact</b></td>
    <td><b>Both Admin and Users will be able to Contact each others.</b></td>
</tr>
<tr>
    <td><b>Post Exam</b></td>
    <td><b>The Admin will be able to post exams on the site.</b></td>
</tr>
<tr>
    <td><b>Verify Password</td>
    <td><b>The Database will check if the password entered is valid. </b></td>
</tr>
<tr>
    <td><b>Display Login Error</b></td>
    <td><b>In case of a login error,an error message will be displayed accordingly.</b></td>
</tr>
<tr>
    <td><b>Registration</b></td>
    <td><b>Sign up for a new account.</b></td>
</tr>
<tr>
    <td><b>View Grade</b></td>
    <td><b>Users will be able to view their exam grade when available.</b></td>
</tr>
<tr>
    <td><b>Modify Exam</b></td>
    <td><b>The Admin will be able to modify the posted exam questions.</b></td>
</tr>
<tr>
    <td><b>Set Grade</b></td>
    <td><b>The Admin will be able to post/update an exam's grade.</b></td>
</tr>
</table>

<table>
<caption>USE CASES TEMPLATE Will be Updated SOON!</caption>
  <tr>
  <th><h3>Name</h3></th>
  <th><h3>Brief Description</h3></th>
  <th><h3>Actors</h3></th>
  <th><h3>Preconditions</h3></th>
  <th><h3>Basic Flow</h3></th>
   <th><h3>Alternate Flows </h3></th>
  <th><h3>Exception Flows</h3></th>
  <th><h3>Post Conditions</h3></th>
  </tr>
<tr>
   <td><b>Log-in</b></td>
   <td><b>The Users/Admin will be able to sign in to the site,and access members features.</b></td>
   <td><b>User,Admin.</b></td>
   <td><b>The log in page is available,an waiting for user and password input.</b></td>
   <td><b><br>(1)The User/Admin fill in user and password</br>
   <br>(2)The database will verify if the password inputed is valid.<br>
   <br>(3)If the password is correct will be navigated to profile page<br></b>
</td>
   <td><b><br>(1)Wrong password inputed</br><br>(2)typing the password again is required.</br></b></td>
   <td><b>Providing an incorrect username and password.</b></td>
   <td><b>The user successfully signed in,will be navigated to profile page.</b></td>
</tr>
<tr>
<td><b>Solve Exam</b></td>
   <td><b>The users will be able to solve posted exams.</b></td>
   <td><b>Users</b></td>
   <td><b>The Users entered the "public exams" or the "special exams" page,the user is about to start answering the questions</b></td>
   <td><b><br>(1)The User chooses his answer from a given options</br>
<br>(2)Submit his answer</br>
<br>(3)Get his result</br>
<br>(4)Move on to the next section and follows the same steps</b></td>
   <td><b><br>(1)The examinee fail the first section</br>
<br>(2)The examinee will have to redo the section</br>
<br>(3)if examinee fail second section or the third section</br>
<br>(4)He won't be able to redo the section</br>
<br>(5)The examinee will have to wait for his grade</br>
</b></td>
   <td><b></b></td>
   <td><b></b></td>
</tr>
<tr>
<td><b>View Grade</b></td>
   <td><b>Users will be able to view their exam grade when available.</b></td>
   <td><b>Users</b></td>
   <td><b>The examinee submitted his answers for a given exam and successfully signed in to his profile</b></td>
   <td><b><br>(1)The examinee click on "view grade"</br><br>(2)The grade will be displayed if available</br></b></td>
   <td><b>(1)The examinee click on "view grade"</br><br>(2)The grade is not available.
   <br>(3)The examinee will have to check again another time for his grade to be updated...</br></b></td>
</tr>
<tr>
 <td><b>Record Audio</b></td>
   <td><b>Both Admin and Users will be able to record their voice,post a recording.</b></td>
   <td><b>Users,Admin</b></td>
   <td><b><br>Examinee-has reached the third section and is required to record his audio/post recording</br>
   <br>Admin-already logged in and identified about to post a recording.</br></b></td>
   <td><b>
<br>(1)The record audio button is clicked</br>
<br>(2)A recording is passed on as an input</br>
<br>(3)If successful the recording will be stored in the database/br>
<br>(4)The Admin will be able to view the recording in the database</br>
  </b></td>
   <td><b>
<br>(1)The record audio button is clicked</br>
<br>(2)A recording is passed on as an input</br>
<br>(3)The database storage is full./br>
<br>(4)An error message will be sent to the admin,to update storage...</br>
</b></td>
   <td><b></b></td>
</tr>
<tr>
 <td><b>Listen to recording</b></td>
   <td><b>Both Admin and Users will be able to listen to posted recording.</b></td>
   <td><b>Users,Admin</b></td>
   <td><b>The recording has been successfully recorded </b></td>
   <td><b>
<br>(1)The examinee will be able to listen to his recording only by clicking the play button</br>
<br>(2)The Admin will be able to listen to his recording by  clicking the play button in the same page</br>
<br>(3)The Admin can view any recoding in the database as well</br>
</b></td>
   <td><b>
<br>(1)The current recording is replaced by a new recording </br>
<br>(2)Clicking the play button will play the new recording</br>
</b></td>
   <td><b></b></td>
   <td><b></b></td>
</tr>
<tr>
<td><b>Contact</b></td>
   <td><b>Both Admin and Users will be able to Contact each others.</b></td>
   <td><b>Users,Admin</b></td>
   <td><b>The Website is online</b></td>
   <td><b>
<br>(1)The Users can contact the organization by clicking on the contact page</br>
<br>(2)The Users will leave his contact information</br>
<br>(3)The Admin receive the contact information and replays to the user</br>
</b></td>
   <td><b>
<br>(1)The Users can contact the organization by clicking on the contact page</br>
<br>(2)The Users will leave his contact information</br>
<br>(3)The Admin provide in auto replay message</br>
</b></td>
   <td><b></b></td>
</tr>
<tr>
  <td><b>Post Exam/Modify Exam</b></td>
   <td><b>The Admin will be able to post exams on the site.</b></td>
   <td><b>Admin</b></td>
   <td><b>The Admin is successfully logged in and identified and is viewing the exam page</b></td>
   <td><b>
<br>(1)Special Buttons will appear for admin only</br>
<br>(2)Clicking on change question will give the admin an option to change it</br>
<br>(3)clicking on add question will give the admin an option to add a new question</br>
<br>(4)clicking on edit answer will give the admin an option to change the answer or the closed section</br>

</b></td>
   <td><b>
<br>(1)Clicking on delete exam will delete all the questions</br>
<br>(2)The admin will add new questions or keep it empty</br>
</b></td>
   <td><b></b></td>
   <td><b></b></td>
</tr>
<tr>
<td><b>Set Grade</b></td>
   <td><b>The Admin will be able to post/update an exam's grade.</b></td>
   <td><b>Admin</b></td>
   <td><b>The Admin is connected to the database/exams location and viewing an exam</b></td>
   <td><b>
<br>(1)The Admin view the exam and check it</br>
<br>(2)The Admin will calculate the grade</br>
<br>(3)The Admin will set the grade to given exam</br>
<br>(4)The User can view his  grade on said exam</br>
</b></td>
   <td><b></b></td>
   <td><b></b></td>
</tr>
 </table>
























<br><b>## USE CASES TEMPLATE Will be Updated SOON!</b></br>
<div><h3>
<br>Name – Log-in</br>
<br>Brief Description – The Users/Admin will be able to sign in to the site,and access members features.</br>
<br>Actors – User,Admin.</br>
<br>Preconditions – The log in page is available,an waiting for user and password input.</br>
<br>Basic Flow – The User/Admin fill in user and password,The database will verify if the password inputed is valid.</br>
<br>Alternate Flows – Wrong password inputed,typing the password again is required.</br>
<br>Exception Flows – Providing an incorrect username and password.</br>
<br>Post Conditions – The user successfully signed in,will be navigated to profile page.</br>
</h3></div>
<div><h3>

</h3></div>
<div><h3>
3
</h3></div>
<div><h3>
4
</h3></div>
<div><h3>
5
</h3></div>
<div><h3>
6
</h3></div>
<div><h3>
7
</h3></div>
<div><h3>
8
</h3></div>
<div><h3>
9
</h3></div>
<div><h3>
10
</h3></div>