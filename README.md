![Dashboard](/Screenshot%202025-10-21%20145249.png)

# Overview

For this project, I got the dataset from Kaggle (Student Exam Scores dataset), which includes 6 columns: 
-	student_id 
-	hours_studied 
-	sleep_hours 
-	attendance_percent 
-	previous_scores 
-	exam_scores

As the exam scores and the previous exam scores were very low, I transformed the data in Excel’s Power Query and curved these scores. I applied a simply square root curve to both but noticed that the curved_exam_scores were still low so I added 20 points as well so the distribution between curved_previous_exam_scores and curved_exam_scores followed approximately the same distribution. 

I imported this transformed data in Power BI and performed some Exploratory Data Analysis (EDA) calculations on it. The main question was what factor had the greatest effect on test scores. The biggest factor seemed to be hours studied but only if the test score was greater than 80. If the score was less than 80, it seemed that hours slept the previous night was more important. 

I also wanted to see if a student’s attendance had an effect on the their exam scores and found that while there was a correlation, it was very weak as I calculated Pearson’s correlation coefficient (r) to be 0.23. A reason for this may be because the concepts covered in lectures weren’t particularly helpful for the exam and instead the textbook was a better study tool. 

Another aspect I evaluated was if a student’s previous test scores could predict their current test scores, i.e. if a student scored high on exam 1, they would also score high on exam 2. Based on Pearson’s correlation coefficient to 0.43 which is moderately strong.



