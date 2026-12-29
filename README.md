[![SpiderLab · 课程学习 · 代码实验室 · 模拟练习](showcase/cover.jpg)](https://delermanboy.github.io/spider-learn/spider-learn.html)

# SpiderLab

交互式网页结构学习平台，包含分章课程、示例代码和浏览器内的模拟练习。

**[↗ 在线体验](https://delermanboy.github.io/spider-learn/spider-learn.html)**　 ·　 [界面预览](#界面预览)　 ·　 [本地运行](#本地运行)

## 从页面结构读起

从课内示例认识 HTML 元素和 CSS 选择器，再到代码实验室观察输入与示例输出的关系。练习结果由浏览器内的模拟逻辑生成，页面没有通用 Python 执行环境。

## 界面预览

| 代码实验室 | 课程目录 |
| :---: | :---: |
| [![代码实验室](showcase/detail.jpg)](showcase/detail.jpg) | [![课程目录](showcase/home.jpg)](showcase/home.jpg) |

## 本地运行

在仓库根目录启动一个静态文件服务器。

~~~sh
python -m http.server 8000
~~~

打开 [本地页面](http://localhost:8000/spider-learn.html)。入口文件为 [`spider-learn.html`](spider-learn.html)。
