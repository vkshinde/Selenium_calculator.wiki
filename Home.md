Welcome to the Selenium_calculator wiki!
***
In this section, I am going to explain, what is this code and what are the issues you may face while using this code. 

So, before I begin, let me tell you the basics of software testing and why every developer and organization should do this.
## Why software testing is required? 
Today, there are many developers in the world who are designing their applications and the competition to be the best is very strong.
If everyone is offering advanced software, the competition will be so tough. In this scenario, the only thing selling your software is client trust. And this can be achieved by offering bug free and timely software.

To achieve this, you need to do software testing before delivering the application to the client. Testing the software before delivering saves you time and money, which you will invest in re-engineering the software.
There are three types of tests you should do before you distribute the software to the client.
1. Black Box Testing 
2. White Box Testing 
3. Gray Box Testing

Coming back to our discussion.
In this code I have written a sample code to test the calculator which is available on the calculator.net website.
I have created two modules in this code.

## 1. Main_mdoule.py

In this module, I have created two things, one is the function open_chrome and the other is the UItesting class.
Open_crome funtion opens the Chrome browser, collects and returns elements associated with operators and numbers.

UITesting class: This is a python class and takes three inputs. 

1. driver
2. numbers (Elements)
3. operators (elements)

We have collected elements but the order of those elements is not correct. 

By reading this sentence you might be wondering why we need to care about the sequence, if we can remember the index value of the element and act. 

Yes, you are right, we can remember the index number of the element and do the required work but then that task will get a bit complicated.
So to overcome this problem, I used the following method.

before this method the order of elements was. 
`987654321.0`

       `numbers.reverse()                      
        numbers[2:5] = numbers[2:5][::-1]
        numbers[5:8] = numbers[5:8][::-1]
        numbers[8:11] = numbers[8:11][::-1]
        numbers.append(numbers.pop(0))`
after this method the of elements is:
`1234567890.`

It was about the order of the elements. Now there is a function, that negative number function.
This function is used, if the operand is negative then it will add a negative sign and then add the remaining numbers.

## The other function is normal_number() function. 

`def normal_number(self, x):
      if x != '.':
           self.numbers[int(x)].click()
      else:
           self.numbers[10].click()
`
 
The need of creating this function is as follows:
The code I designed last time was working properly for non-decimal numbers, but when I was giving decimal numbers it was giving an error. Therefore, I added this function to overcome this problem.

## add, sub, multiplication, divsion Function:
These are functions that will do addition, substraction,multiplication and divsion.
If you have any doubts about the above functions please mail me. my mail id is shindevk2015@gmail.com

### open_chrome() Function

This function is used for opening the chrome browser. 
If your code is not working, you may need to make some changes to the code and I have listed those changes below.
### Webdriver related issue:

 `driver = webdriver.Chrome(executable_path=r'/usr/bin/chromedriver')`

The above line is in the code and here we have to set the path for the webdriver. If you do not know how to install webdriver on your system, then I request you to check the readme.md section. There I have mentioned step-by-step procedures to install Chrome driver on your system.



## UNIT.py
This module do the unit testing of the function. 
I request you check the following to know more about this fnuction.
[Unittest](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwi7kM7d8tfuAhXNyzgGHX5oA5MQFjAAegQIBhAC&url=https%3A%2F%2Fdocs.python.org%2F3%2Flibrary%2Funittest.html&usg=AOvVaw0o0xZ6QwD1o8VagVwXBzss)