## 一些前端知识问题总括
### 1.双向数据绑定
`Vue3.0

      let obj={}
      obj=new Proxy(obj,{
        get(target,prop){
          console.log('a')
          return target[prop]
        },
        set(target,prop,value){
          console.log('b')
          target[prop] = value
          observer()
        }
      })

Vue2.0

      let obj = {
        name: '123',
      }
      let newObj = JSON.parse(JSON.stringify(obj))
      Object.defineProperty(obj, 'name', {
        get() {
          return newObj.name
        },
        set(val) {
          if (val === newObj.name) return;
          newObj.name = val
          observer()
        },
      })

    公共监听部分

      function observer(){
        spanName.innerHtml=obj.name
        inputName.innerHtml=obj.name
      }
      observer()
      setTimeout(()=>{
        obj.name='qcn'
      },1000)
      inpName.onInput=function(){
        obj.name=this.value
      }`
### 2.MVC与MVVC的区别：数据都改变视图，视图改不改变数据的区别
### 3.跨域问题：(浏览器本身特点，基于浏览器本身的ajax.http:80 https:443)
### 3.组建信息的传递
    （父子传递，父子孙等上下文一系列传递provide，reject，任意组建的通信也叫存储vuex）
         [vuex与localStory区别：vuex刷新后消失可视情况使用，多个页面的状态由一个变量控制时候用vuex比较好]