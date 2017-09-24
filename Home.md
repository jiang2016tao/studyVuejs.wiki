[sss](https://github.com/jiang2016tao/studyVuejs/blob/master/tpl/vue.html)  学习vuejs官网：https://cn.vuejs.org  
在线引用vuejs：
    
<script src="https://unpkg.com/vue"></script>
     
vuejs入门例子：  
`<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <script src="https://unpkg.com/vue"></script>
</head>
<body>
    <div id="app">
        <p>{{ message }}</p>
    </div>
</body>
<script>
    new Vue({
        el: '#app',
        data: {
            message: 'Hello Vue.js!'
        }
    })
</script>
</html>`
