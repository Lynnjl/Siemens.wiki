# TASK 1: Binary Classification
You are requested to solve a binary classification problem, for which both a dataset is provided. The dataset （ Refer to file under code) is split into two tables, which should be combined first. The “id” column is present in both tables and should be used for matching. The “class” column is the target variable.

We expect to receive:

Your code (commented, so that we can easily read and understand it);
A short text including your observations about the problem, any interesting findings you have and a description of the results.
# TASK 2: Identifying alternative materials
The csv file attached (refer to file Fuse under code) consists of material description and technical attributes for several fuses. Your job is to find an algorithm that shows for every material 5 alternatives by means of similar materials. To achieve this goal, please conduct the following steps:

Load the data an make a descriptive analysis of the various attributes. Which difficulties do you see with the data. Name at least 2 findings and show potential solutions to circumvent them
Build a model that can identify similar materials based on the attribute Part Description. Explain your approach.
Outline the steps you would undertake to expand the model under 2. to also account for all the other attributes within the dataset.
# TASK 3: Functions for Categorical attributes (refer to file under code)
The first rows of the dataset are given only as an example. Ticket ID Country Delayed (y/n) T3656 DE Y T1598 EN Y T2105 CH N .. .. ..

Write a function with 2 input arguments a) the values of a categorical attribute like the values of Country in the above dataset b) a percentage between 0%-100%. The output should be as the first input with the values that occur less frequent than the input percentage replaced by a generic categorical value
Why could this function be useful in building a logistic regression model predicting a binary target like the Delayed (y/n) in the above dataset?
Describe shortly another approach, which could be useful to treat a categorical attribute with too many different values. Alternatively, describe briefly an algorithm that addresses internally this issue and does not require such a treatment of the categorical attributes.
# TASK 4: Date Functions
Write a function that takes as input two timestamps of the form 2017/05/13 12:00 and calculates their differences in hours.
Expand the above function to only count working hours (09:00-18:00 on weekdays). You can neglect public holidays.
Examples: 2017/10/13 19:00 minus 2017/10/13 17:10 = 0 minutes / 0 hours 2017/10/13 17:00 minus 2017/10/13 16:10 = 50 minutes / with rounding 1 hour Note: Only the difference in hours needs to be returned

# TASK 5: SQL
Table name: Customer Customer_ID Country Industry C1 DE Automotive C2 EN Healthcare C3 CH F&B .. .. .. Table name: Sales Sale_ID Invoice_Total Customer_ID Date S1 10 C22 2016/04/20 S2 56 C100 2016/04/22 S3 15 C1 2016/04/23 .. .. ..

Write a SQL query that displays the number of customers per industry.
Write a SQL query that displays the average invoice total per industry.
Write a SQL query that displays what each customer spent per month, if that value is bigger than 100. NOTE: Solve these tasks using SQL (or MySQL) code.
# Task 6: Bash
You have the following API endpoint: https://reqres.in/api/users (Description can be found here: https://reqres.in/) Create a Bash script that calls the API. From the result, extract the user object of George Edwards (yes, the user exists). In the user object, change the mail (locally, no need to call any API from here) to [edwards.george@reqres.in](mailto:edwards.george@reqres.in) and store the single user object to a file. Do not use temporary files, all needs to happen in memory. You can assume that you can use the typically installed Linux command line tools in your bash script (including tee, grep, sed, jq). Please provide your Bash-only script.
# Task 7: 
 Given an image, you need to write a Python function that uses computer vision techniques to detect the target object（a cat or a dog) in the image and draw a bounding box around it. The specific requirements are as follows:
1. Write a function def detect_object(image_path, object_name), where image_path is the path of the input image and object_name is the name of the target object.
2. The function should use a computer vision library in Python, such as OpenCV, PyTorch, TensorFlow, etc., to load and process the image.
3. Use a pre-trained object detection model, such as SSD, YOLO, Faster R-CNN, etc., to detect the target object in the image.
4. Draw a bounding box around the target object and save the image with the bounding box locally.
5. If the target object exists in the image, the function should return True; if not, it should return False.
Bonus task: store all the users within this API including the particular change as mentioned above in a file.