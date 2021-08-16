```C++  
#include <iostream>
using namespace std;
int main(){
  cout<< "Hello World!" << endl;
  return 0;
}
```  
上面的代码便实现了在C++中打印出“Hello World!”的功能，是不是看着比Java的代码要简洁多了。让我们来分析一下上面的代码：  
> #include为预编译指令，其后面紧跟要引用的头文件，引用的文件用<>括起来。预编译指令的作用就是在源代码还未编译执行前，将引用文件的代码与源文件中代码一起合并后在执行。  
> using namespace表示使用std的命名空间，这样就可以在程序中省略掉std::,因为cout是std中的属性，不使用命名空间时，完整的输出语句因该是这样的：  
> **std::cout<< "Hello World!" << endl;**     
>main()是程序的主入口，相当与Java中的main方法。且一个C++程序只允许有一个main方法。  
## C++中输入与输出：   
### 输出: std::cout <<   
std::cout为c++中的输出语句，其后面紧跟类似于Java中的左移位运算符号“<<”，但该符号在c++中代表数据的指向。因为std::cout表示的是输出流，向左的指向符号表示将该符号右侧的要输出的值推入到输出流中进行输出。
### 输入：std::cin >>  
std::cin为c++中的输如语句，其后面紧跟类似于Java中的右移位运算符号“>>”，因为std::cin表示的是输入流，向右的指向符号表示将用户在键盘上输入的值赋给符号右侧的变量。  
### 换行符：std::endl  
注意：如果要使用输入输出语句，则要引入iostream头文件。  
### 使用例子：  
```c++  
#include <iostream>  
int main(){
  std::cout << "first Line" << std::endl;
  std::cout << "second Line" << std::endl;
  std::cout << "third Line" << std::endl;
  return 0;
}
```  
输出结果：  
> first Line  
> second Line  
> third Line  
```c++ 
#include <iostream> 
int main(){
  //字符串拼接，c++中以分号表示为一句代码的结束。
  std::cout << "I'm a 18"
            << "years boy"
            << std::endl;
  return 0;
}
```  
输出结果：  
> I'm a 18 years boy  
```c++  
#include <iostream> 
int main(){
  int firstNumber;
  int secondNumber;
  std::cout << "请输入第一个数：" << std::endl;
  std::cin  >> fiestNumber;
  std::cout << "请输入第二个数：" << std::endl;
  std::cin >> secondNumber;
  std::cout << "两数之和为：" << (firstNumber+secondNUmber) <<std::endl;
  return 0;
}
```  
输出结果：  
> 请输入第一个数：  
> 12  
> 请输入第二个数：  
> 3  
> 两数之和为：15


