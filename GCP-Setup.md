Follow these steps to create and set up your GCP project for this class. 

### Create a GCP project

1. Go to the [GCP Console](https://console.cloud.google.com) and log in using your gmail account (not your utexas account). If you do not have a gmail account, please create one now before proceeding.

2. Once logged in, if you have never used Google Cloud Platform before, you will see the following: Click on **Try for Free**. (GCP gives you $300 initially as a free trial, which is for your personal use. If you have used GCP before, you won't see this free trial option, skip to step 4. 

![](https://github.com/cs327e-spring2019/snippets/blob/master/Screenhots/Google%20Try%20for%20Free.PNG)

3. Please enter all the information in the form. (Note: Though credit/debit/bank account information is being asked for, you will only be charged if you exceed the $300 credit. We will be creating a billing alert to avoid this issue.)

4. Create a new GCP project by clicking on the drop-down at the top of the page and selecting new project. If you signed up for the free trial, a GCP project should have been created for you by the name of **My First Project**. 

5. Change the name of your project to match your code repository name. If you don't know your repository name, talk to your partner and agree on a name before continuing. To rename the GCP project, click on the three dots on the top right on the navigation bar and click on **Project Settings** in the dropdown.

![](https://github.com/cs327e-spring2019/snippets/blob/master/Screenhots/three%20dots.PNG)

6. Under **Settings**, you will be able to rename the project. 

### Grant permissions on your project

7. Click on the navigation menu on the top-left corner, select **IAM & admin**, and navigate to the **IAM** menu.

9. Click on **Add** to add the instructor account as a co-owner of your GCP Project. This will give the instructors access to your GCP Project for grading and debugging purposes.

10. Enter **cs329e.spring2024@gmail.com** in the **New Members** input box. Under **Role**, select **Project** and assign the **Owner** role to this email account.

11. Repeat steps 9 and 10 with your partner's gmail account to grant them ownership access to your joint GCP project. 

### Request a GCP coupon

12. Retrieve your coupon from this [link](https://vector.my.salesforce-sites.com/GCPEDU?cid=Ib0VeHUmQRGBq%2FwshWWbbdKDn0x6eM90AjP140hWOk8fRpaArtqXwbu0zECrnxuJ/).

13. After requesting your coupon, you will receive an email asking you to verify your information; upon verification, you will receive your coupon code by email.

## Activating your coupon

14. BEFORE MOVING AHEAD, CHECK THAT YOU ARE LOGGED IN TO YOUR GMAIL ACCOUNT AND NOT THE UTEXAS.EDU ACCOUNT WHEN ACTIVATING THE COUPON CODE.

THE UTEXAS.EDU ACCOUNT IS TO BE USED ONLY FOR RETRIEVING THE COUPON CODE, BUT THE ACTIVATION OF THE COUPON MUST BE DONE ON THE GMAIL ACCOUNT. IF THERE ARE ANY QUESTIONS REGARDING THIS, PLEASE POST A QUESTION ON PIAZZA OR HAVE A CONVERSATION WITH THE INSTRUCTORS.

15. Once you receive your coupon code, log out of your utexas account and log in to your gmail account before activating your coupon. Click [here](https://console.cloud.google.com/education) to activate your coupon.

16. Copy and paste your coupon code into the form and click Accept and Continue. This will activate the coupon and a billing account named Billing Account for Education will be created.


### Create billing alert

17. Click on the navigation menu on the top-left corner, select **Billing**. 

18. From the Billing overview page, click on the Budgets & alerts link on the left-hand side of the page. 

19. Click on the Create Budget button and fill out the form as follows:
    * Budget name: Free trial budget
    * Time range: monthly
    * Projects: select your project
    * Services: all services
    * Uncheck Discounts
    * Uncheck Promotions and others
    * Budget type: specified amount
    * Target amount: $100
    * Keep the default alert threshold rules of 50%, 90%, and 100%. 
    * Make sure that Email alerts to billing admins and users is checked
    * Click the Finish button

