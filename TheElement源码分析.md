==目的==
以小项目来分析完整iOS项目的整体架构，深入理解MVC

==项目简介==
TheElements是一个Apple官方出的iOS App Demo示例<br>
它使用TabBar+NavigationBar+TableView的形式来展现“元素周期表"里的元素。<br>
适合iOS开发新手接触完IOS开发基础后，在进行实际的iOS项目开发之前，去了解及研究iOS App的比较通用的一种架构，为自己的iOS项目做准备。
==源码组织结构==
项目结构如下：

[[文件:TheElements01.png]]

项目采用MVC结构。整体来看，其中：
* Data Model即数据模型Model层，本Demo中数据模型较为简单。
* View层表现为TableView Representations和Single Element View，分别是元素列表和单独元素View的呈现。在本Demo中View层逻辑较为复杂，涉及到TableView的使用细节。
* Controller层即应用程序逻辑层，代入Demo表现为TheElementsAppDelegate、MainStoryboard.storyboard。
另外，对于每一个展现页面，下面同样可以细分成一个MVC结构，即View Controllers(C)、UserInterface Elements(V)和Data Sources(M)

==源文件说明==
[https://developer.apple.com/library/ios/samplecode/TheElements/Listings/Readme_txt.html#//apple_ref/doc/uid/DTS40007419-Readme_txt-DontLinkElementID_30 官方文档ReadMe.txt]

==知识点==
#MVC结构的APP
## 数据模型这一块可以完全独立于APP。
## 对于每一个页面，均有一套View Controllers、Data Sources、User Interface Elements的类似于子MVC结构的逻辑去分别处理。条理比较清晰，类复用程度较高。
# Storyboard的运用。
## App的入口
## - (id)instantiateViewControllerWithIdentifier:(NSString *)identifier;  实例化新的view；
## 通过Storyboard控制页面的跳转，包括tableView的Cell点击时触发的跳转。（以前写相同逻辑的时候，通常会通过tableview的didSelectRowAtIndexPath来跳转）
## - (void)prepareForSegue:(UIStoryboardSegue *)segue sender:(id)sender;   在页面跳转前做一些特殊处理，比如更新UI、填入数据等。
