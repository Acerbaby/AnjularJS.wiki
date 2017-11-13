##  AnjularJS常见指令
### ng-app指令，一个HTML文档最好只用一次，如果出现多次也只是第一个起作用，并且可以出现在HTML文档的任何一个元素上，ng-app的作用是告诉子元素下载一个指令是angularJS的，angularJS会自动识别的，ng-app的值可以为空，但是一般项目必须赋值。
### ng-moudel指令把输入域的值绑定到应用程序变量name
### ng-bind指令把应用程序变量name绑定到某个段落的innerHTML
### ng-repeat 指令会重复一个 HTML 元素
## AnjularJS数据绑定
单向绑定（ng-bind）和双向绑定（ng-moudel）
下面实例中的 {{ clock.now  }} 表达式是一个 AngularJS 数据绑定表达式。也可通过ng-moudel绑定数据，例如ng-model="firstName" 


```<!--时钟案例-->```
```<!DOCTYPE html>```
```<html ng-app>```
```<head>```
    ```<meta charset="UTF-8">```
    ```<title>Title</title>```
    ```<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.2.0-rc.2/angular.js"></script>```
```</head>```
```<body>```
```<div ng-controller="MyController">```
    ```<h1>Hello {{ clock.now  }}!</h1>```
```</div>```
```<script type="text/javascript">```
    ```function MyController($scope) {```
        ```$scope.clock = {```
            ```now:new Date()```
        ```};```
        ```var updateClock = function() {```
            ```$scope.clock.now = new Date();```
        ```};```
        ```setInterval(function() {```
            ```$scope.$apply(updateClock);```
        ```}, 1000);```
        ```updateClock();```
    ```};```
```</script>```
```</body>```
```</html>```

## AngularJS模板
静态模板

```
`<!doctype html>`
`<html lang="en" ng-app>`
  `<head>`
    `<meta charset="utf-8">`
    `<title>Google Phone Gallery</title>`
    `<script src="bower_components/angular/angular.js"></script>`
  `</head>`
  `<body>`

    `<ul>`
      `<li>`
        `<span>Nexus S</span>`
        `<p>`
          `Fast just got faster with Nexus S.`
        `</p>`
      `</li>`
      `<li>`
        `<span>Motorola XOOM™ with Wi-Fi</span>`
        `<p>`
          `The Next, Next Generation tablet.`
        `</p>`
      `</li>`
    `</ul>`

  `</body>`
`</html>`

```

动态模板`当应用启动之后， 有一个根作用域被创建出来，而控制器的作用域是根作用域的一个典型后继。这个控制器的作用域对所有<body ng-controller="PhoneListCtrl">标记内部的数据绑定有效。

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Google phone Gallery:{{query}}</title>
    <script src="//code.angularjs.org/snapshot/angular.min.js"></script>
    <script>
        angular.module('ngAppDemo', []).controller('ngAppDemoController', function($scope) {
            $scope.a = 1;
            $scope.b = 2;
            $scope.hello='hello word';
            $scope.phones=[
                {"name": "Nexus S",
                    "snippet": "Fast just got faster with Nexus S.",
                    "age": 0},
                {"name": "Motorola XOOM™ with Wi-Fi",
                    "snippet": "The Next, Next Generation tablet.",
                    "age": 1},
                {"name": "MOTOROLA XOOM™",
                    "snippet": "The Next, Next Generation tablet.",
                    "age": 2}
            ];
            $scope.orderProp = 'age';
        });
    </script>
</head>
<body ng-app="ngAppDemo">
    <div ng-controller="ngAppDemoController">
        I can add: {{a}} + {{b}} =  {{ a+b }}
        {{hello}}
        <ul>
           <li ng-repeat="phone in phones" >
                {{phone.name}}
               <p>{{phone.snippet}}</p>
               <p>{{phone.length}}</p>
           </li>
           </li>
        </ul>
        <!--用ng-repeat创建一个表-->
        <table>
            <tr><th>row number</th></tr>
            <tr ng-repeat="i in [0,1,2,3,4,5,6,7]">
                <td>{{i+1}}</td>
            </tr>
        </table>
    </div>
<p>Nothing here {{ 'yet' +'!'}}</p>
</body>
</html>

```
## AngularJS迭代器
添加搜索框功能(<input>)，并且使用AngularJS的$filter函数来处理ngRepeat指令的输入。
在以下代码中，用户在输入框输入的数据名字成为query，会立刻作为列表迭代器（phone in phones | filter:query）的其过滤器的输入，当数据模型引起迭代器输入变化时，迭代器可以高效的反应DOM数据模型的最新状态。
ng-repeat会根据filter过滤器生成的数据自动更新视图。及时可见。


```<!DOCTYPE html>```
```<html lang="en">```
```<head>```
    ```<meta charset="UTF-8">```
    ```<title>Google phone Gallery:{{query}}</title>```
    ```<script src="//code.angularjs.org/snapshot/angular.min.js"></script>```
    ```<script>```
        ```angular.module('ngAppDemo', []).controller('ngAppDemoController', function($scope) {```
            ```$scope.a = 1;```
            ```$scope.b = 2;```
            ```$scope.hello='hello word';```
            ```$scope.phones=[```
                ```{"name": "Nexus S",```
                    ```"snippet": "Fast just got faster with Nexus S.",```
                    ```"age": 0},```
                ```{"name": "Motorola XOOM™ with Wi-Fi",```
                    ```"snippet": "The Next, Next Generation tablet.",```
                    ```"age": 1},```
                ```{"name": "MOTOROLA XOOM™",```
                    ```"snippet": "The Next, Next Generation tablet.",```
                    ```"age": 2}```
            ```];```
            ```$scope.orderProp = 'age';```
        ```});```
    ```</script>```
```</head>```
```<body ng-app="ngAppDemo">```
```<div class="container-fluid">```
    ```<div class="row-fluid">```
        ```<div class="span2">```
            ```<!--Sidebar content-->```

            ```Search: <input ng-model="query">```
        ```</div>```
        ```<div class="span10">```
            ```<!--Body content-->```

            ```<ul class="phones">```
                ```<li ng-repeat="phone in phones | filter:query">```
                    ```{{phone.name}}```
                    ```<p>{{phone.snippet}}</p>```
                ```</li>```
            ```</ul>```

        ```</div>```
    ```</div>```
```</div>```
```</body>```
```</html>```

## 双向绑定---实现排序和搜索
单向绑定和双向绑定的区别，
单向绑定页面没有加载完毕{{deta}}会直接显示到页面上，知道Angular渲染该绑定数据，而ng-bind则是在angular渲染完成之后显示数据。
双向数据绑定（bi-directional）意味着如果视图改变了某个值，数据模型会通过脏检查观察到这个变化，而如果数据模型改变了某个值，视图也会依据变化重新渲染。用于绑定值会变化的表单元素.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Google phone Gallery:{{query}}</title>
    <script src="//code.angularjs.org/snapshot/angular.min.js"></script>
    <script>
        angular.module('ngAppDemo', []).controller('ngAppDemoController', function($scope) {
            $scope.a = 1;
            $scope.b = 2;
            $scope.hello='hello word';
            $scope.phones=[
                {"name": "Nexus S",
                    "snippet": "Fast just got faster with Nexus S.",
                    "age": 0},
                {"name": "Motorola XOOM™ with Wi-Fi",
                    "snippet": "The Next, Next Generation tablet.",
                    "age": 1},
                {"name": "MOTOROLA XOOM™",
                    "snippet": "The Next, Next Generation tablet.",
                    "age": 2}
            ];
            $scope.orderProp = 'age';
        });
    </script>
</head>
<body ng-app="ngAppDemo">
<div ng-controller="ngAppDemoController">

    <!--根据所需内容进行排序-->
    Search: <input ng-model="query">
    Sort by:
    <select ng-model="orderProp">
        <option value="name">Alphabetical</option>
        <option value="age">Newest</option>
    </select>
    <ul class="phones">
        <li ng-repeat="phone in phones | filter:query | orderBy:orderProp">
            {{phone.name}}
            <p>{{phone.snippet}}</p>
        </li>
    </ul>

</div>
<p>Nothing here {{ 'yet' +'!'}}</p>
</body>
</html>
```