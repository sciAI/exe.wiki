# How to use exe.sci.ai

1 Open exe.sci.ai page in your browser. You will see the form:

![image](/uploads/38c829cc735c6c477ca09754fc60f4e0/image.png)


2 The app allows you to upload both URLs in text and in a file. Tab with text upload is active by default:

![image](/uploads/2c11028f759f4ea92352be0d7e991f8f/image.png)

But you can upload CSV file meeting the following requirements:
- The first row will be ignored as header
- The first columns should include URLs to papers you want to process

![image](/uploads/972b8b2b94821c9dbd0b08a9088b02cf/image.png)

3 Click Run test when you are ready to go. You will see processing logs to help you better understand the process of analysis notebook executability:

[[https://github.com/sciAI/exe/blob/master/images/how-to-1.png|alt=how-to-1]]

Sometimes logs can freeze but that's okay: some operations in notebook cells may take time (for example downloading data or installing necessary packages).

4 When all papers you upload processed you will see the final line in the log with the link to the report:

![image](/uploads/3182cc0aad6adbfc35b3d90d3d8868fe/image.png)

5 The report includes short information about analysis results, such as paper names and URLs (as well as notebooks), status, success message or message with errors. URL to your report is static so you can copy and share it with your colleagues or community:

![image](/uploads/a5dcdfb932ea77fac5fce06ef1ee8392/image.png)