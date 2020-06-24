The combination of Jupyter, and Papermill can be used to easily create customized math tests or assignments. With Handcalcs, you can also create customized test solutions.

The below example shows how Handcalcs can be used with Jupyter and Papermill to create parameterized math questions and how those same parameters can generate custom results. 

The files used in this example can be found in the [Examples directory](https://github.com/connorferster/handcalcs/tree/master/Examples) in the repo.

1. Create a test question in a Notebook. For the parameters of the question that will be changed, set these in a non-rendered cell with the cell tag "parameters", as required by Papermill. In the below example, the only parameter is the student ID which is used as a random seed to generate determinate random values within an acceptable range.

2. At the bottom of your test question, use render a cell with the # Parameters or # Output tag to display the values.

3. Duplicate your test question notebook and use Handcalcs to render out the solution.

4. Set up a process with Papermill to iterate over your student IDs. The example below uses another Notebook to run papermill.

5. Save your rendered notebooks as PDF with NBConvert.

![Handcalcs in Education Demo](https://github.com/connorferster/handcalcs/raw/master/docs/images/handcalcs_education.gif)
